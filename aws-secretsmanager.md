# Secrets Manager

서비스와 운영자가 쓰는 비밀을 Secrets Manager에 넣습니다. 카카오나 토스처럼 외부에서 받은 값은 저장소에 커밋한 sops 암호화 파일을 풀어서 넣고, JWT 개인키나 관리자 비밀번호처럼 Terraform이 만들 수 있는 값은 apply할 때 만듭니다. 어느 쪽이든 비밀 값은 이 스택의 state에 남지 않습니다.

코드는 [`terraform/aws/secretsmanager/grandis-nova/ap-northeast-2`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/secretsmanager/grandis-nova/ap-northeast-2)에 있습니다.

| 비밀 이름 | 값의 출처 | 읽는 주체 |
| --- | --- | --- |
| `nova-prod/app/<서비스>` | 서비스 폴더의 `secrets.sops.yml` | 공용 실행 역할 |
| `nova-prod/app/<서비스>/<환경변수>` | `service.yml`의 `generated_secrets` | 공용 실행 역할 |
| `nova-prod/shared/<이름>` | 여러 서비스가 함께 쓰는 생성 비밀 | 공용 실행 역할 |
| `nova-prod/ops/<서비스>/admin-password` | 관리자 비밀번호 원문 | 사람만 |
| `nova-prod/ops/grafana/admin-password` | 무작위 생성 | 관측 스택 |
| `nova-prod/ops/loadtest/header` | 무작위 생성 | edge 스택, 부하 시험 |

모든 비밀은 Secrets Manager 기본 키로 암호화하고, 지운 뒤 7일 동안 복구할 수 있습니다. DB 계정 비밀은 [RDS](aws-rds) 스택이, Grafana OAuth 클라이언트 secret은 [Cognito](aws-cognito) 스택이 관리합니다.

## 설계 결정

### 비밀 값을 state에 남기지 않습니다

state 버킷은 S3 관리형 키로만 암호화되어 있어서, 버킷 읽기 권한만 있으면 state를 읽을 수 있습니다([init](aws-init)). 그래서 이 스택은 ephemeral 리소스로 plan과 apply 도중에만 값을 만들거나 sops 파일을 풀고, 쓰기 전용 속성 `secret_string_wo`로 AWS에 보내기만 합니다. 두 기능 모두 값을 state에 기록하지 않습니다.

그 대가로 Terraform은 값이 바뀌었는지 알 수 없습니다. 그래서 언제 다시 쓸지를 `secret_string_wo_version` 숫자로 따로 알려 주고, 이 숫자가 바뀔 때만 새 값을 씁니다. sops 비밀은 암호화 파일의 해시에서 이 숫자를 만들므로 파일이 바뀌면 자동으로 다시 씁니다. 해시는 앞 13자리만 씁니다. state가 숫자를 float64로 담기 때문에, 2^53을 넘으면 끝자리가 뭉개져 plan할 때마다 값이 달라 보이기 때문입니다.

### 외부에서 받은 비밀은 sops로 암호화해 커밋합니다

외부에서 받은 비밀은 [KMS](aws-kms) 스택의 common 키로 암호화해 `application/<서비스>/secrets.sops.yml`에 커밋합니다. 값은 콘솔에서 고치지 않고 파일을 고쳐 PR을 올립니다. 그래서 비밀이 바뀐 이력이 PR로 남고, 저장소만 있으면 같은 비밀을 다시 만들 수 있습니다.

sops는 값만 암호화하고 키 이름은 평문으로 둡니다. 덕분에 다른 스택은 복호화 권한 없이도 키 이름을 읽을 수 있고, 그 키 이름이 곧 컨테이너 환경변수 이름이 됩니다. [ECS](aws-ecs) 스택은 키마다 환경변수를 하나씩 연결합니다.

### 만들 수 있는 비밀은 Terraform이 만듭니다

외부에서 받을 필요가 없는 비밀은 `service.yml`에 만드는 방식만 적고 Terraform이 만듭니다. 방식은 RSA 개인키(`rsa-2048`), 무작위 48바이트(`random-48`), 관리자 비밀번호 해시(`admin-bcrypt`), 서비스 간 공유 키(`shared/<이름>`)가 있습니다. 사람이 값을 다루지 않으므로 원문이 채팅이나 로컬 파일에 남을 일이 없습니다. 생성 비밀은 키마다 비밀을 따로 두어, 하나를 교체해도 같은 서비스의 다른 키는 바뀌지 않습니다.

관리자 비밀번호 해시는 `bcrypt` 함수로 cost 12를 주어 만듭니다. `random_password`가 제공하는 해시는 cost가 10으로 고정되어 있는데, be의 관리자 로그인은 cost 12에서 14까지만 받기 때문입니다. 원문은 사람이 로그인할 때 쓰는 값이라 `ops/` 아래에 따로 두어, 서비스의 실행 역할이 읽지 못하게 했습니다.

### 생성 비밀은 번호를 올려서 교체합니다

생성 비밀은 처음 한 번만 만들고, `terraform.tfvars`의 `secret_versions`에서 그 키의 번호를 올릴 때만 새 값으로 바꿉니다. 번호를 적지 않은 키는 1입니다. 키 이름에 오타가 있으면 아무 비밀도 바뀌지 않고 조용히 지나가므로, `precondition`이 모르는 키를 찾아 plan을 멈춥니다.

번호는 올리기만 합니다. 번호를 줄이거나 항목을 지우면 기본값 1로 돌아가는데, 이것도 번호가 바뀐 것이어서 새 값이 만들어집니다.

## 다른 스택과의 관계

이 스택은 다른 스택의 상태를 읽지 않고, 서비스 목록은 `locals_services.tf`에서 가져옵니다. 비밀 ARN은 [ECS](aws-ecs), [IAM](aws-iam), [LGTM](monitoring-lgtm), [부하 시험](aws-loadtest) 스택이 읽어 갑니다. [edge](aws-edge) 스택은 부하 시험 헤더를 이름으로 직접 읽어 WAF 규칙에 넣기 때문에, 이 값은 edge의 state에 남습니다.

## 운영할 때 주의할 점

- sops 파일을 풀어야 plan할 수 있으므로, 로컬 읽기 전용 역할로는 plan되지 않습니다. Atlantis나 관리자 세션에서만 plan됩니다.
- 태스크는 시작할 때 읽은 값을 계속 씁니다. 비밀을 바꾼 뒤에는 그 서비스를 다시 배포해야 반영됩니다.
- JWT 키(`member/JWT_PRIVATEKEY`)를 바꾸면 이미 발급한 로그인 토큰이 모두 무효가 됩니다. member 설정의 `jwt.key-id`도 함께 바꿉니다.
- 부하 시험 헤더를 바꾸면 이 스택 다음에 edge 스택을 적용합니다. edge가 적용되기 전까지는 WAF 규칙이 옛 값을 보므로 그 사이에는 시험하지 않습니다.
- Grafana는 처음 뜰 때만 admin 비밀번호를 이 값으로 정합니다. 이미 떠 있는 Grafana는 번호를 올려도 비밀번호가 바뀌지 않습니다.
