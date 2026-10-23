# init (state 버킷)

모든 스택의 Terraform state를 담는 S3 버킷을 만듭니다. 다른 스택은 이 버킷이 있어야 init할 수 있으므로, 이 스택은 Atlantis 적용 순서의 0층에 있고 새 계정에서 가장 먼저 적용합니다.

코드는 [`terraform/aws/init/grandis-nova`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/init/grandis-nova)에 있습니다.

| 항목 | 값 |
| --- | --- |
| 버킷 | `grandis-nova-prod-apnortheast2-tfstate` |
| 버전 관리 | 켜 둠, 이전 버전은 90일 뒤 삭제 |
| 암호화 | SSE-S3(`AES256`), 버킷 키 사용 |
| 접근 제한 | 퍼블릭 액세스 차단, HTTPS가 아닌 요청 거부 |
| 삭제 보호 | `prevent_destroy = true` |
| 잠금 | S3 네이티브 잠금(`use_lockfile = true`) |
| 이 스택의 state 키 | `prod/init/terraform.tfstate` |

## 설계 결정

### 잠금은 DynamoDB 없이 S3 네이티브 잠금으로 합니다

모든 스택의 `backend.tf`에 `use_lockfile = true`를 적었습니다. Terraform이 state 옆에 `.tflock` 파일을 만들어 잠금을 잡으므로, 잠금용 DynamoDB 테이블을 따로 만들고 권한을 줄 필요가 없습니다. 처음에 만들어야 하는 리소스가 버킷 하나로 줄고, 로컬 읽기 전용 역할도 `*.tflock` 쓰기 권한만 더 받으면 plan할 수 있습니다. 이 기능은 Terraform 1.11부터 쓸 수 있어서 코드가 요구하는 버전도 `>= 1.11.0`입니다.

### state를 잃지 않도록 버전 관리와 삭제 보호를 겁니다

state를 잃으면 Terraform이 만든 리소스를 더는 관리할 수 없습니다. 그래서 버킷에 `prevent_destroy`를 걸어 버킷을 지우는 plan이 실패하게 했고, 버전 관리를 켜서 잘못 덮어쓴 state를 이전 버전으로 되돌릴 수 있게 했습니다. apply할 때마다 새 버전이 생기므로, 이전 버전은 90일만 남기고 지웁니다.

### 암호화는 KMS 키가 아니라 S3 관리형 키로 합니다

이 버킷은 [KMS](aws-kms) 스택보다 먼저 있어야 하고, KMS 스택의 state도 이 버킷에 들어갑니다. 이 저장소의 KMS 키로 버킷을 암호화하면 만드는 순서가 꼬이기 때문에 S3 관리형 키를 씁니다. 덕분에 state를 읽는 역할들에 KMS 권한을 따로 주지 않아도 됩니다.

대신 버킷 읽기 권한만 있으면 state를 읽을 수 있습니다. 그래서 비밀은 되도록 state에 넣지 않습니다. [Secrets Manager](aws-secretsmanager) 스택은 비밀 값을 state에 남기지 않는 방식으로 넣습니다. 다만 값을 다른 리소스 설정에 직접 넣어야 하는 몇 가지는 예외입니다. [edge](aws-edge)의 WAF 규칙에 들어가는 부하 시험 헤더, [ECS](aws-ecs)가 만드는 CloudFront 비밀 헤더, [Cognito](aws-cognito)의 Grafana OAuth 클라이언트 secret은 각 스택의 state에 남습니다.

## 다른 스택과의 관계

다른 스택은 이 스택의 출력을 원격 상태로 읽지 않습니다. 버킷 이름은 `global.auto.tfvars`의 `tfstate_bucket`으로 모든 스택에 들어가고, 원격 상태 위치도 이 값으로 만듭니다. 저장소 밖에서는 atlantis-deploy의 `terraform.tfvars`에도 같은 버킷 이름이 들어 있어야 합니다.

## 운영할 때 주의할 점

이 스택은 자기 state를 저장할 버킷을 자기가 만들기 때문에, 처음 한 번은 순서를 지켜야 합니다. 새 계정에서는 관리자 세션으로 다음 절차를 따릅니다. 같은 절차가 [`backend.tf`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/init/grandis-nova/backend.tf) 주석에도 있습니다.

1. `backend.tf`를 잠시 다른 이름으로 바꾸고, 로컬 state로 `terraform init`과 `terraform apply`를 실행해 버킷을 만듭니다.
2. `backend.tf`를 되돌린 뒤 `terraform init -migrate-state`에 버킷 이름과 리전을 `-backend-config`로 넘겨 state를 버킷으로 옮깁니다.
3. S3에 `prod/init/terraform.tfstate`가 생겼는지 확인하고 로컬 `terraform.tfstate`를 지웁니다.

`scripts/tf.sh`는 로컬 쓰기를 막으므로, 이 절차를 스크립트로 실행할 때만 `TF_ALLOW_LOCAL_WRITE=1`을 붙입니다.

그 뒤로는 Atlantis 프로젝트로 관리하지만 자동 plan은 꺼 두었습니다. 공용 변수를 고친 PR마다 이 스택까지 plan할 이유가 없기 때문입니다. 바꿀 일이 생기면 PR에 `atlantis plan -p init` 댓글을 달아 직접 plan합니다.

버킷 이름은 바꾸지 않습니다. 바꾸면 모든 스택의 backend 설정과 원격 상태 조회가 한꺼번에 깨집니다.
