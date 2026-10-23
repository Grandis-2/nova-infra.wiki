# init (state 버킷)

모든 스택의 Terraform state 를 담는 S3 버킷을 만든다. 다른 스택은 전부 이 버킷이 있어야 init 할 수 있으므로 가장 먼저, 한 번만 적용한다. 잠금은 S3 네이티브 잠금을 쓰기 때문에 DynamoDB 테이블은 만들지 않는다.

경로: [`terraform/aws/init/grandis-nova`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/init/grandis-nova)

## 한눈에 보기

| 항목 | 값 |
| --- | --- |
| 버킷 | `grandis-nova-prod-apnortheast2-tfstate` (`global.auto.tfvars` 의 `tfstate_bucket`) |
| 버전 관리 | 켬. 이전 버전은 90일 뒤 삭제 |
| 미완료 멀티파트 업로드 | 7일 뒤 정리 |
| 암호화 | SSE-S3(`AES256`), 버킷 키 켬 |
| 공개 차단 | 네 항목 모두 켬 |
| 버킷 정책 | `aws:SecureTransport = false` 인 요청은 모두 거부 |
| 삭제 보호 | `prevent_destroy = true` |
| 잠금 | 각 스택 backend 의 `use_lockfile = true` (S3 네이티브) |
| 자기 state 키 | `prod/init/terraform.tfstate` |
| Atlantis | 프로젝트 `init`, 층 0, `autoplan.enabled: false` |

## 설계 결정

### 잠금은 DynamoDB 없이 S3 네이티브 잠금으로 한다

모든 스택의 `backend.tf` 가 `use_lockfile = true` 를 쓴다. Terraform 이 state 옆에 `.tflock` 파일을 만들어 잠금을 잡으므로 잠금용 DynamoDB 테이블을 따로 만들고 권한을 줄 필요가 없다. 부트스트랩할 리소스가 버킷 하나로 줄고, 로컬 읽기 전용 역할에는 이 잠금 파일을 쓰는 권한만 더 주면 plan 을 할 수 있다. 이 방식은 Terraform 1.11 부터 쓸 수 있어서 [`version.tf`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/version.tf) 의 `required_version` 이 `>= 1.11.0` 이다.

### state 는 잃으면 안 되므로 버전 관리와 삭제 보호를 건다

state 를 잃으면 Terraform 이 만든 리소스를 더는 관리할 수 없다. 그래서 버킷에 `prevent_destroy` 를 걸어 이 스택을 destroy 하는 plan 자체가 실패하게 했고, 버전 관리를 켜서 잘못 덮어쓴 state 를 이전 버전으로 되돌릴 수 있게 했다. 이전 버전은 90일 동안만 남긴다. state 는 apply 할 때마다 새 버전이 생기므로 기한 없이 두면 쌓이기만 한다.

### 암호화는 KMS 가 아니라 SSE-S3 로 한다

state 에는 리소스 속성이 그대로 들어가므로 저장 암호화는 켠다. 다만 고객 관리형 KMS 키가 아니라 S3 관리형 키(`AES256`)다. 이 버킷은 [KMS](aws-kms) 스택보다 먼저 있어야 하고 KMS 스택의 state 도 이 버킷에 들어가므로, 이 저장소의 KMS 키로 버킷을 암호화하면 만드는 순서가 꼬인다. state 를 읽는 주체(로컬 읽기 전용 역할, Atlantis)에 KMS 권한을 따로 주지 않아도 된다는 점도 있다. 대가는 버킷 읽기 권한만 있으면 state 를 읽을 수 있다는 것이다. 그래서 비밀은 되도록 state 에 들어가지 않게 만든다. [secretsmanager](aws-secretsmanager) 는 ephemeral 리소스와 write-only 속성으로 비밀을 넣어 자기 state 에 평문을 남기지 않는다. 예외로 [edge](aws-edge) 는 부하 시험 헤더 값을 WAF 규칙에 넣으려고 읽기 때문에 그 값이 edge state 에 남는다.

평문 HTTP 접근은 버킷 정책의 `DenyInsecureTransport` 로 막는다.

## 다른 스택과의 연결

- output: `tfstate_bucket` (버킷 이름)
- 다른 스택은 이 output 을 원격 상태로 읽지 않는다. 버킷 이름은 `global.auto.tfvars` 의 `tfstate_bucket` 으로 모든 스택에 들어가고, [`remote_state_global.tf`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/variables/remote_state_global.tf) 가 이 값으로 원격 상태 위치를 만든다.
- 버킷 이름은 atlantis-deploy 저장소의 `terraform.tfvars` 에도 같은 값으로 들어 있어야 한다.

## 운영 메모

이 스택은 자기 state 를 저장할 버킷을 자기가 만드는 구조라 처음 한 번은 순서가 필요하다. 새 계정에서 처음 만들 때 관리자 세션으로 다음을 한다. 이 절차는 [`backend.tf`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/init/grandis-nova/backend.tf) 주석에도 있다.

1. `backend.tf` 를 잠시 다른 이름으로 바꾸고 `terraform init && terraform apply` 로 로컬 state 로 버킷을 만든다
2. `backend.tf` 를 되돌리고 `terraform init -migrate-state -backend-config=bucket=<버킷> -backend-config=region=ap-northeast-2` 로 state 를 버킷으로 옮긴다
3. S3 에 `prod/init/terraform.tfstate` 가 생겼는지 확인한 뒤 로컬 `terraform.tfstate` 를 지운다

로컬 쓰기는 `scripts/tf.sh` 가 막으므로 이때만 `TF_ALLOW_LOCAL_WRITE=1` 을 쓴다. 그 뒤로는 Atlantis 프로젝트로 관리하지만 autoplan 은 꺼 두었다. 공용 변수를 고친 PR 마다 이 스택까지 plan 할 이유가 없어서다. 바꿀 일이 있으면 PR 에서 `atlantis plan -p init` 으로 직접 부른다.

버킷 이름(`tfstate_bucket`)은 바꾸지 않는다. 바꾸면 모든 스택의 backend 와 원격 상태 조회가 한꺼번에 깨진다.
