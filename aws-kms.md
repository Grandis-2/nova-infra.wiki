# KMS (sops 키)

sops로 비밀 파일을 암호화할 때 쓰는 KMS 키 두 개와, 그 키를 사용하는 IAM 역할 두 개를 만듭니다. 이 저장소에 커밋하는 암호화 파일은 common 키로 잠그고, atlantis-deploy 저장소의 Atlantis 비밀은 secure 키로 잠급니다. Atlantis가 뜨려면 이 키가 먼저 있어야 하므로, 이 스택은 init과 함께 0층에 있고 처음에는 관리자가 직접 적용합니다.

코드는 [`terraform/aws/kms/grandis-nova/ap-northeast-2`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/kms/grandis-nova/ap-northeast-2)와 모듈 [`_modules/sops`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/kms/_modules/sops)에 있습니다.

| 항목 | common | secure |
| --- | --- | --- |
| 용도 | 서비스 비밀, Grafana 사용자 목록 | atlantis-deploy의 인프라 자격증명 |
| 키 별칭 | `alias/sops-grandis-nova` | `alias/secure_sops-grandis-nova` |
| 역할 | `nova-sops-common` | `nova-sops-secure` |
| 키 자동 교체 | 켜 둠 | 켜 둠 |
| 삭제 대기 기간 | 30일 | 30일 |

state 키는 `prod/sops/terraform.tfstate`이고, Atlantis 프로젝트 이름도 `sops`입니다.

## 설계 결정

### 키를 직접 쓰지 않고 역할을 거쳐서 씁니다

키 정책은 계정 루트에 관리 권한을 주고, 암호화와 복호화 권한은 sops 역할에만 줍니다. [`.sops.yaml`](https://github.com/Grandis-2/nova-infra/blob/main/.sops.yaml)의 규칙에는 키 ARN과 역할 ARN을 `+`로 이어 적어 두었고, sops는 이 역할을 assume한 자격증명으로 KMS를 호출합니다. 결국 비밀을 풀 수 있는 주체는 이 역할을 assume할 수 있는 주체입니다. 지금은 Atlantis 태스크 역할과 관리자 역할만 assume할 수 있고, 로컬 읽기 전용 역할은 assume할 수 없습니다.

평소 자격증명으로는 비밀 원문을 볼 수 없다는 것이 이 구조로 얻는 이점입니다. 대신 sops 파일을 풀어야 plan할 수 있는 [Secrets Manager](aws-secretsmanager)와 [Cognito](aws-cognito) 스택은 로컬에서 plan할 수 없고, Atlantis나 관리자 세션에서만 plan됩니다.

키 정책에 사용할 주체를 하나씩 나열하는 방법도 있습니다. 하지만 그렇게 하면 주체가 바뀔 때마다 키 정책을 고쳐야 하고, Atlantis 역할은 atlantis-deploy 저장소에 있으므로 두 저장소가 서로를 참조하게 됩니다. 역할 하나를 사이에 두면 키 정책은 고정되고, 누가 쓸지는 각 저장소의 IAM 정책에서 정할 수 있습니다.

### 키를 용도에 따라 둘로 나눕니다

앱 비밀과 인프라 자격증명은 볼 수 있어야 하는 사람도 다르고, 유출되었을 때의 피해도 다릅니다. 키와 역할을 따로 두면 필요한 쪽 역할의 권한만 줄 수 있습니다. 이 저장소의 파일은 모두 common 키를 쓰고, secure 키는 atlantis-deploy의 비밀 파일만 씁니다.

### 키를 잘못 지우지 않도록 삭제 대기 기간을 최대로 둡니다

KMS가 키 재료를 해마다 자동으로 교체하지만, 이전 재료도 남아 있으므로 예전에 암호화한 sops 파일은 그대로 풀립니다. 반면 키를 지우면 그 키로 잠근 파일은 다시는 풀 수 없습니다. 그래서 삭제 대기 기간을 최대인 30일로 정했습니다.

## 다른 스택과의 관계

이 스택은 다른 스택의 상태를 읽지 않습니다. 출력 `sops_kms`는 `.sops.yaml`에 적을 `<키 ARN>+<역할 ARN>` 값이고, `sops_role_arns`는 atlantis-deploy가 읽어 Atlantis 태스크 역할에 assume 권한을 줍니다. 이 저장소에서 sops 파일을 푸는 스택은 이 스택의 상태를 읽지 않습니다. sops provider가 파일 안에 적힌 키와 역할 정보로 직접 풉니다.

## 운영할 때 주의할 점

- 역할 이름은 `nova-`로 시작해야 합니다. Atlantis는 `nova-`로 시작하는 IAM 리소스만 만들고 고칠 수 있습니다.
- 키나 역할을 바꾸는 변경은 이미 커밋한 모든 sops 파일에 영향을 줍니다. sops 파일에는 암호화할 때 쓴 키와 역할 ARN이 적혀 있으므로, 옛 키를 지우기 전에 모든 파일을 새 키로 다시 암호화해야 합니다.
- `.sops.yaml`에 넣을 값은 `./scripts/tf.sh aws/kms/grandis-nova/ap-northeast-2 output sops_kms`로 확인합니다.
- 서비스 비밀을 고치는 일상 작업은 관리자 세션에서 `scripts/app-secrets.sh`로 합니다. 스크립트 안에서 sops가 `nova-sops-common` 역할을 assume합니다.
