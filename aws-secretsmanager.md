# Secrets Manager

서비스가 쓰는 비밀을 Secrets Manager 에 넣는다. 외부에서 받은 값(카카오, 토스 등)은 저장소의 sops 암호화 파일을 풀어 넣고, Terraform 이 만들 수 있는 값(JWT 개인키, 관리자 비밀번호 해시, 대기열 토큰 서명 키)은 apply 때 새로 만든다. 어느 쪽이든 값은 state 파일에 남지 않는다.

경로: [`terraform/aws/secretsmanager/grandis-nova/ap-northeast-2`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/secretsmanager/grandis-nova/ap-northeast-2)

## 한눈에 보기

| 시크릿 이름 | 출처 | 지금 있는 것 | 읽는 주체 |
| --- | --- | --- | --- |
| `nova-prod/app/<서비스>` | `application/<서비스>/secrets.sops.yml` (키 여러 개를 JSON 하나로) | member, payment | 공용 실행 역할 |
| `nova-prod/app/<서비스>/<환경변수>` | `service.yml` 의 `generated_secrets` (`rsa-2048`, `random-48`, `admin-bcrypt`) | `member/JWT_PRIVATEKEY`, `member/ADMIN_PASSWORDHASH` | 공용 실행 역할 |
| `nova-prod/shared/<이름>` | `generated_secrets` 의 `shared/<이름>` | `waiting-token` (preorder, waitingroom) | 공용 실행 역할 |
| `nova-prod/ops/<서비스>/admin-password` | `admin-bcrypt` 해시의 원문 | member | 사람만 |
| `nova-prod/ops/grafana/admin-password` | 무작위 32자 | 1개 | 관측 스택 실행 역할 |
| `nova-prod/ops/loadtest/header` | 무작위 48자 (영문 · 숫자) | 1개 | edge 스택(WAF 규칙), 부하 시험 실행 역할 |

| 항목 | 값 |
| --- | --- |
| 삭제 복구 기간 | 모든 시크릿 7일 |
| 암호화 | Secrets Manager 기본 키 (`kms_key_id` 를 지정하지 않음) |
| state 키 | `prod/secrets/terraform.tfstate` |
| 쓰는 provider | `carlpett/sops ~> 1.4`, `hashicorp/tls ~> 4.1`, `hashicorp/random ~> 3.9` |
| Atlantis | 프로젝트 `secretsmanager`, 층 2. `application/*/*.yml` 이 바뀌면 plan |

DB 계정 비밀(`nova-prod/db/*`)은 이 스택이 아니라 [RDS](aws-rds) 스택이, Grafana OAuth 클라이언트 secret 은 [Cognito](aws-cognito) 스택이 만든다.

## 설계 결정

### 비밀 값을 state 에 남기지 않는다

state 버킷은 SSE-S3 로만 암호화되어 있어 버킷 읽기 권한이 있으면 state 를 읽을 수 있다 ([init](aws-init) 참고). 그래서 이 스택은 값을 state 에 아예 쓰지 않는다. 두 가지 기능을 함께 쓴다.

- **ephemeral 리소스**: `ephemeral "sops_file"`, `ephemeral "tls_private_key"`, `ephemeral "random_bytes"`, `ephemeral "random_password"` 는 plan · apply 중에만 값을 만들고 state 에 저장하지 않는다.
- **write-only 속성**: `aws_secretsmanager_secret_version` 의 `secret_string_wo` 는 AWS 로 보내기만 하고 state 에 기록하지 않는다.

```hcl
resource "aws_secretsmanager_secret_version" "service" {
  secret_string_wo         = jsonencode(ephemeral.sops_file.service[each.key].data)
  secret_string_wo_version = parseint(substr(filesha256(each.value), 0, 13), 16)
}
```

대가는 Terraform 이 값의 변화를 감지하지 못한다는 것이다. 그래서 "언제 다시 쓸지"를 `secret_string_wo_version` 숫자로 따로 알려 준다. 이 숫자가 바뀔 때만 새 값을 쓴다.

### 외부 비밀은 sops 로 암호화해 저장소에 커밋한다

외부에서 받은 비밀은 `application/<서비스>/secrets.sops.yml` 에 [KMS](aws-kms) 의 common 키로 암호화해 커밋한다. 원문 `secret.yml` 은 `.gitignore` 에 있고, `scripts/app-secrets.sh` 로 암호화 · 복호화한다. 콘솔에서 값을 고치지 않고 `sops <파일>` 로 고친 뒤 PR 을 올린다. 비밀의 변경 이력이 PR 로 남고, 저장소만 있으면 같은 비밀을 다시 만들 수 있다.

sops 는 값만 암호화하고 키 이름은 평문으로 둔다. 그래서 다른 스택은 복호화 권한 없이도 `locals_services.tf` 의 `secret_keys` 로 키 이름을 읽는다. 키 이름이 곧 컨테이너 환경변수 이름이고, ecs 스택이 키마다 `<시크릿 ARN>:<키>::` 로 환경변수를 연결한다.

이 스택의 버전 번호는 암호화 파일의 SHA-256 앞 13자리(52비트)다. 파일이 바뀌면 번호가 바뀌어 다시 쓴다. 13자리인 이유는 state 가 숫자를 float64 로 담기 때문이다. 2^53 을 넘으면 끝자리가 뭉개져 plan 마다 번호가 달라 보이고, 매번 다시 쓰게 된다.

sops 는 다시 암호화할 때마다 암호문이 바뀌므로, 값이 같아도 파일을 다시 잠그면 한 번 다시 쓴다. 해롭지는 않다.

### 만들 수 있는 비밀은 사람이 만들지 않는다

JWT 서명 키나 서비스 간 공유 키처럼 외부에서 받을 필요가 없는 비밀은 `service.yml` 에 방식만 적고 Terraform 이 만든다.

| 방식 | 만드는 값 |
| --- | --- |
| `rsa-2048` | RSA 2048 개인키, PKCS#8 PEM |
| `random-48` | 무작위 48바이트, base64 |
| `admin-bcrypt` | 무작위 24자 비밀번호의 bcrypt 해시(cost 12). 원문은 `ops/<서비스>/admin-password` 에 따로 |
| `shared/<이름>` | 무작위 48바이트. 같은 이름을 쓰는 서비스가 같은 시크릿을 읽는다 |

사람 손을 거치지 않으니 원문이 채팅이나 로컬 파일에 남을 일이 없다. 생성 비밀은 키마다 시크릿을 하나씩 둔다. 하나를 교체해도 같은 서비스의 다른 키는 그대로다.

bcrypt 는 `random_password` 의 `bcrypt_hash` 속성을 쓰지 않고 `bcrypt(..., 12)` 함수로 직접 만든다. 그 속성은 cost 가 10 으로 고정인데, be 의 관리자 로그인은 cost 12~14 만 받는다. `terraform.tfvars` 에서 `member/ADMIN_PASSWORDHASH` 가 버전 2 인 것이 이 때문이다. cost 10 해시를 앱이 거절해 cost 12 로 다시 만들었고, 원문도 같은 번호를 쓰므로 함께 바뀌었다.

관리자 비밀번호 원문(`ops/*`)은 사람이 로그인할 때 쓰는 값이라 서비스에는 주지 않는다. [IAM](aws-iam) 의 공용 실행 역할은 `app/*`, `shared/*`, `db/app/*` 만 읽을 수 있다.

### 생성 비밀은 번호를 올려서 교체한다

생성 비밀은 처음 한 번만 만들고, `terraform.tfvars` 의 `secret_versions` 에서 그 키의 번호를 올릴 때만 새 값으로 바꾼다. 번호가 없으면 1이다.

```hcl
secret_versions = {
  "member/ADMIN_PASSWORDHASH" = 2
}
```

키 형식은 `<서비스>/<환경변수>`, `shared/<이름>`, `ops/grafana`, `ops/loadtest-header` 다. 오타 키를 넣으면 아무 비밀도 바뀌지 않고 조용히 지나가므로, `terraform_data.secret_versions_check` 의 `precondition` 이 모르는 키를 찾아 plan 을 멈춘다. 변수 `validation` 은 값이 1 이상의 정수인지만 본다. 키 검사를 `validation` 에 넣으면 `local.version_of` 를 참조해 순환 의존이 생기기 때문이다.

번호는 올리기만 한다. 줄이거나 키를 지우면 기본값 1로 돌아가는데, 이것도 "번호가 바뀐 것"이라 새 값이 만들어진다.

## 다른 스택과의 연결

이 스택은 다른 스택의 원격 상태를 읽지 않는다. 서비스 목록과 비밀 파일 목록은 `locals_services.tf` 로 읽는다.

| output | 내용 | 읽는 스택 |
| --- | --- | --- |
| `app_secret_arns` | 서비스 → sops 비밀 시크릿 ARN | [ecs](aws-ecs) |
| `app_secret_keys` | 서비스 → 시크릿 안의 키 이름 | 참고용 |
| `generated_secret_arns` | `<서비스>/<환경변수>` → ARN | ecs, [loadtest](aws-loadtest) (`member/JWT_PRIVATEKEY` 로 시험용 토큰 발급) |
| `shared_secret_arns` | 공유 비밀 이름 → ARN | ecs |
| `grafana_admin_secret_arn` | Grafana admin 비밀번호 ARN | [iam](aws-iam), [lgtm](monitoring-lgtm) |
| `loadtest_header_secret` | 부하 시험 헤더 이름 · ARN | loadtest |
| `ops_secret_names` | 사람이 조회하는 운영 비밀 이름 | 관리자 세션의 `aws secretsmanager get-secret-value` |

[edge](aws-edge) 는 원격 상태가 아니라 시크릿 이름 `nova-prod/ops/loadtest/header` 로 값을 직접 읽어 WAF 규칙에 넣는다. 그래서 이 값만은 edge 의 state 에 남는다.

## 운영 메모

- 이 스택은 sops 파일을 풀어야 plan 이 된다. 로컬 읽기 전용 역할에는 KMS 복호화 권한이 없으므로 Atlantis 나 관리자 세션에서만 plan 된다.
- 이미 떠 있는 태스크는 시작할 때 읽은 값을 쓴다. 비밀을 바꾼 뒤에는 그 서비스를 다시 배포해야 반영된다.
- JWT 키(`member/JWT_PRIVATEKEY`)를 바꾸면 이미 발급한 로그인 토큰이 모두 무효가 된다. member 설정의 `jwt.key-id` 도 함께 바꾼다.
- 부하 시험 헤더를 바꾸면 secretsmanager → edge 순서로 적용한다. edge 가 적용되기 전까지 WAF 규칙이 옛 값을 보므로 그 사이에는 시험하지 않는다.
- Grafana 는 처음 뜰 때만 admin 비밀번호를 이 값으로 정한다. 이미 떠 있는 Grafana 는 `ops/grafana` 번호를 올려도 비밀번호가 바뀌지 않는다.
- 새 서비스 비밀은 `scripts/app-secrets.sh encrypt <서비스>` 로 만든다. 키는 대문자 · 숫자 · `_` 만 쓸 수 있고, `SPRING_DATASOURCE_PASSWORD` 처럼 인프라가 넣는 이름이나 `generated_secrets` 와 겹치는 이름은 plan 에서 거절된다.
- 시크릿을 지우면 7일 동안 복구할 수 있다. 그 사이에는 같은 이름으로 새로 만들 수 없다.
