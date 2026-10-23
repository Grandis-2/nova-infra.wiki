# 저장소 구조

nova-infra는 Terraform 스택 22개를 한 저장소에 담고, 모든 변경을 PR과 Atlantis로 적용합니다. 이 페이지에서는 스택을 나눈 방식과 스택끼리 값을 주고받는 방식, 공용 파일과 스크립트를 설명합니다. 각 스택이 만드는 리소스는 스택별 페이지에 있습니다.

| 경로 | 내용 |
| --- | --- |
| `terraform/aws/<서비스>/<범위>/` | 스택 하나. Atlantis 프로젝트 하나와 state 파일 하나에 대응합니다 |
| `terraform/aws/<서비스>/_modules/` | 그 서비스의 스택만 쓰는 모듈 |
| `terraform/aws/*.tf`, `terraform/variables/` | 모든 스택이 링크해 쓰는 provider, 변수, 이름 규칙, 원격 상태 위치 |
| `terraform/application/<서비스>/` | 서비스 정의와 운영 설정, 암호화한 비밀([application](application)) |
| `functions/edge-logs/` | [Lambda](aws-lambda) 스택이 올리는 함수 코드 |
| `scripts/` | 로컬 실행을 돕는 스크립트 |
| `atlantis.yaml` | 스택별 Atlantis 프로젝트와 적용 순서 |

## 설계 결정

### 스택은 AWS 서비스와 범위에 따라 두 단계로 나눕니다

스택 폴더의 첫 단계는 vpc나 ecs 같은 AWS 서비스이고, 둘째 단계는 리소스가 속한 범위입니다. `grandis-nova`는 계정 전체에 하나만 있는 리소스, `grandis-nova/ap-northeast-2`는 계정 안의 리전 하나, `nova_apnortheast2`는 VPC 하나에 속하는 리소스입니다. 관측 스택만 `monitoring/<도구>/nova_apnortheast2`로 한 단계를 더 둡니다. 폴더 이름만 보고도 스택의 범위를 알 수 있고, 리전이나 VPC를 늘릴 때는 형제 폴더를 추가하면 됩니다.

스택을 잘게 나눈 것은 plan 범위와 실패 범위를 좁히기 위해서입니다. 보안 그룹 규칙 하나를 고치는 PR이 ECS 서비스 전체를 plan하지 않습니다. 그 대신 스택끼리 값을 넘기는 장치와 적용 순서를 관리해야 합니다. 예외는 부하 시험입니다. 부하 시험용 리소스는 종류별 스택에 흩지 않고 [loadtest](aws-loadtest) 스택 하나에 모아서, 운영 리소스와 섞이지 않게 했습니다.

모듈도 저장소 전체가 함께 쓰는 폴더 없이 각 서비스 아래 `_modules`에 둡니다. 모듈을 고쳤을 때의 영향이 그 서비스의 스택으로 한정되고, Atlantis가 감시할 경로도 하나로 끝납니다.

### 공용 파일은 복사하지 않고 심볼릭 링크로 겁니다

provider와 변수, 이름 규칙은 모든 스택이 똑같이 써야 합니다. 그래서 원본은 `terraform/aws/`와 `terraform/variables/`에 하나씩 두고, 각 스택 폴더에는 [`scripts/link-global.sh`](https://github.com/Grandis-2/nova-infra/blob/main/scripts/link-global.sh)로 심볼릭 링크를 만듭니다. provider 블록과 변수 선언은 모듈로 넘겨받을 수 없기 때문에 링크를 택했습니다. 스택 입장에서는 같은 폴더에 있는 평범한 `.tf` 파일이라 따로 익힐 문법도 없습니다.

대가는 원본 하나를 고치면 모든 스택이 영향을 받는다는 점입니다. 그래서 Atlantis가 원본 경로를 보고 관련 스택을 모두 plan하게 했고, 리뷰 도구는 링크를 건너뛰고 원본만 읽게 했습니다.

공통 값은 [`global.auto.tfvars`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/variables/global.auto.tfvars)에 커밋합니다. 제품 이름 `nova`, 환경 `prod`, 리전과 AZ, state 버킷 이름이 여기에 있습니다. 이 파일은 환경변수보다 우선하므로 실행하는 사람이 덮어쓸 수 없습니다. 실행 주체에 따라 달라지는 assume할 역할만 환경변수로 받습니다.

### 이름과 태그는 한 곳에서 정합니다

거의 모든 리소스 이름은 `nova-prod`로 시작하고, 이 접두사는 [`locals_global.tf`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/variables/locals_global.tf)에서 만듭니다. 태그는 provider의 `default_tags`로 모든 리소스에 `Product`, `Env`, `ManagedBy`를 붙여, 리소스마다 적지 않아도 비용 보고서에서 nova 리소스를 골라낼 수 있습니다. AWS로 보내는 설명과 태그 값은 ASCII로만 쓰고, 코드 주석은 한국어로 씁니다.

이름 규칙이 고정되어 있으면 순환 의존을 끊는 데도 쓸 수 있습니다. iam 스택은 ecs 스택보다 먼저 적용되므로 ecs의 출력을 읽을 수 없습니다. 그래서 클러스터나 로그 그룹의 ARN을 이름 규칙으로 직접 계산합니다. 자세한 내용은 [IAM](aws-iam)에 있습니다.

### state는 버킷 하나에 두고, 다른 스택의 값은 맵 하나로 찾아 읽습니다

모든 스택이 [init](aws-init) 스택이 만든 버킷 하나에 state를 두고, 키는 `prod/<이름>/terraform.tfstate` 형식입니다. 잠금은 S3 네이티브 잠금을 씁니다. backend 블록에는 변수를 쓸 수 없어서 버킷 이름과 리전은 init할 때 넘깁니다. 로컬에서는 `scripts/tf.sh`가, Atlantis에서는 서버 환경변수가 이 값을 넣습니다.

다른 스택의 출력은 [`remote_state_global.tf`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/variables/remote_state_global.tf)가 만든 맵에서 위치를 찾아 읽습니다. 스택마다 state 키를 손으로 적으면 오타 하나로 엉뚱한 state를 읽게 되는데, 맵을 한 곳에 두면 키 규칙을 한 번만 쓰면 됩니다. lgtm은 이 맵에 없어서, lgtm을 읽는 lambda와 loadtest는 위치를 직접 만듭니다.

state 키의 가운데 이름은 대부분 폴더 이름과 같지만, securitygroup은 `security`, secretsmanager는 `secrets`, kms는 `sops`, monitoring/cloudwatch는 `monitoring`입니다. 키를 바꾸면 Terraform이 기존 state를 찾지 못하고 모든 리소스를 새로 만들려 하므로, 이름이 어색해도 그대로 둡니다.

### 서비스 목록은 YAML 파일에서 만듭니다

[`locals_services.tf`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/variables/locals_services.tf)는 `terraform/application/*/service.yml`을 모두 읽고 검증한 뒤 서비스 맵을 만듭니다. ecr, iam, securitygroup, ecs, scheduler, secretsmanager 스택이 이 파일을 링크해 같은 서비스 목록을 봅니다. 그래서 서비스를 하나 늘릴 때 여섯 스택을 고치지 않고 폴더 하나만 만들면 됩니다. 모르는 필드나 겹치는 ALB 우선순위 같은 오류는 폴더 이름과 함께 plan 단계에서 걸립니다. 필드의 의미는 [application](application)에 있습니다.

### apply는 Atlantis로만 합니다

사람은 로컬에서 plan까지만 하고, 적용은 PR에 `atlantis apply` 댓글을 달아 Atlantis가 합니다. plan 결과가 PR 댓글로 남아 무엇이 바뀌는지 누구나 볼 수 있고, apply가 모두 성공해야 PR이 병합되므로 main 브랜치와 실제 인프라가 어긋나지 않습니다. 비밀을 푸는 KMS 권한을 사람의 평소 자격증명에 주지 않아도 된다는 이점도 있습니다.

로컬 쓰기는 두 겹으로 막습니다. 로컬 자격증명은 읽기 전용 역할이라 apply를 시도해도 도중에 권한 오류로 멈춥니다. 그리고 `scripts/tf.sh`는 apply나 import 같은 쓰기 명령을 아예 시작하지 않아서, 반쯤 적용된 채 멈추는 일을 막습니다. 그 대신 sops 파일을 풀어야 하는 secretsmanager와 cognito 스택은 로컬에서 plan할 수 없습니다.

예외는 최초 구축입니다. state 버킷과 sops 키, VPC는 Atlantis가 뜨기 전에 있어야 하므로, 관리자 세션에서 `TF_ALLOW_LOCAL_WRITE=1`을 붙여 직접 적용합니다. Atlantis 자체는 별도 저장소 [atlantis-deploy](https://github.com/Grandis-2/atlantis-deploy)에서 사람이 직접 적용합니다. Atlantis가 자기 자신을 적용하는 순환을 피하려는 것입니다. Atlantis의 쓰기 역할과 사람이 쓰는 역할도 그 저장소에서 만듭니다.

## 적용 순서

[`atlantis.yaml`](https://github.com/Grandis-2/nova-infra/blob/main/atlantis.yaml)은 스택 하나를 프로젝트 하나로 정의하고, 원격 상태로 엮인 의존 방향에 맞추어 층을 나눕니다. 아래층의 apply가 실패하면 위층은 적용하지 않습니다.

| 층 | 스택 |
| --- | --- |
| 0 | init, kms |
| 1 | vpc |
| 2 | securitygroup, s3, sqs, ecr, acm, cognito, secretsmanager |
| 3 | elasticache, cdn |
| 4 | iam, rds |
| 5 | ecs, bastion |
| 6 | edge, scheduler, monitoring, lgtm |
| 7 | lambda, loadtest |

한 PR이 여러 층을 바꾸면 위층의 plan은 아래층이 적용되기 전의 값으로 만들어집니다. 그때는 아래층을 적용한 뒤 `atlantis plan -p <프로젝트>`로 위층을 다시 plan하고 적용합니다. 순서를 어기면 조용히 잘못 적용되는 곳에는 `precondition`을 두어 plan을 멈추게 했습니다.

자동 plan은 PR에서 바뀐 파일이 속한 스택만 대상으로 합니다. 각 프로젝트는 자기 폴더와 함께 링크한 원본 경로도 감시합니다. git에서는 링크가 아니라 원본만 바뀌기 때문에, 원본 경로를 적지 않으면 공용 변수를 고친 PR이 아무 스택도 plan하지 않습니다. init만 자동 plan을 꺼 두었습니다.

## 보조 설정과 스크립트

[`.sops.yaml`](https://github.com/Grandis-2/nova-infra/blob/main/.sops.yaml)은 서비스 비밀 파일과 Grafana 사용자 목록 파일을 [KMS](aws-kms) 스택의 common 키로 암호화하도록 정합니다. 평문 원본은 `.gitignore`로 커밋을 막습니다.

이 저장소에는 GitHub Actions CI가 없습니다. 정적 검사는 [`.coderabbit.yaml`](https://github.com/Grandis-2/nova-infra/blob/main/.coderabbit.yaml)에 설정한 CodeRabbit 리뷰가 tflint, checkov, gitleaks 같은 도구와 함께 맡습니다. 이 설정에는 의도한 설계라서 지적하지 말아야 할 항목도 적어 두어, 같은 지적이 PR마다 반복되지 않게 했습니다.

| 스크립트 | 용도 |
| --- | --- |
| [`tf.sh`](https://github.com/Grandis-2/nova-infra/blob/main/scripts/tf.sh) | `.env`를 읽어 스택 폴더에서 terraform을 실행하고, 쓰기 명령은 막습니다 |
| [`link-global.sh`](https://github.com/Grandis-2/nova-infra/blob/main/scripts/link-global.sh) | 새 스택 폴더에 공용 파일 링크를 만듭니다 |
| [`validate-all.sh`](https://github.com/Grandis-2/nova-infra/blob/main/scripts/validate-all.sh) | 모든 스택과 모듈에 `fmt -check`와 `validate`를 실행합니다 |
| [`app-secrets.sh`](https://github.com/Grandis-2/nova-infra/blob/main/scripts/app-secrets.sh) | 서비스 비밀 파일을 검사한 뒤 암호화하거나 풉니다 |

## 운영할 때 주의할 점

- 새 스택을 만들 때는 폴더를 만들고 링크를 건 뒤 `backend.tf`에 새 키를 적고, 다른 스택이 읽어야 하면 원격 상태 맵에도 추가합니다. 마지막으로 `atlantis.yaml`에 층 번호와 감시 경로를 넣습니다.
- 아직 저장소에 올리지 않은 스택의 프로젝트는 자동 plan을 꺼 둡니다. 켜 두면 공용 파일이 바뀐 PR에서 Atlantis가 없는 폴더를 plan하다 실패합니다.
- state 키와 원격 상태 맵의 키 경로는 바꾸지 않습니다.
- `global.auto.tfvars`의 state 버킷 이름은 atlantis-deploy 저장소의 `terraform.tfvars`에 적힌 이름과 같아야 합니다.
