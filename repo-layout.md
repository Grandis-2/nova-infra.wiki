# 저장소 구조

nova-infra 는 Terraform 스택 22개를 한 저장소에 담고, 모든 변경을 PR 과 Atlantis 로 적용한다. 이 페이지는 스택을 어떻게 나눴는지, 스택끼리 값을 어떻게 주고받는지, 공용 파일과 스크립트가 어떻게 엮이는지를 다룬다. 각 스택의 내용은 스택별 페이지에 있다.

## 한눈에 보기

| 경로 | 내용 |
| --- | --- |
| `terraform/aws/<서비스>/<계정·리전·VPC>/` | 스택(리프) 하나. Atlantis 프로젝트 하나와 state 파일 하나에 대응한다 |
| `terraform/aws/<서비스>/_modules/` | 그 서비스 안에서만 쓰는 모듈 (`sops`, `task_role`, `service`, `queue`, `flow_log`, `function`) |
| `terraform/aws/*.tf` | 모든 스택이 링크해 쓰는 `version.tf`, `provider.tf`, `provider_us_east_1.tf` |
| `terraform/variables/` | 모든 스택이 링크해 쓰는 변수 · 이름 규칙 · 서비스 목록 · 원격 상태 위치 |
| `terraform/application/<서비스>/` | 서비스 정의(`service.yml`), Spring 운영 설정, 암호화한 비밀. [application](application) 참고 |
| `functions/edge-logs/` | Lambda 코드와 단위 시험. [lambda](aws-lambda) 스택이 묶어 올린다 |
| `scripts/` | 로컬 실행 보조 스크립트 4개 |
| `docs/architecture/img/` | 루트 README 에 쓰는 구성도와 Grafana 화면 |
| `atlantis.yaml` | 스택별 Atlantis 프로젝트, 자동 plan 범위, 적용 순서 |
| `.sops.yaml` | sops 암호화 규칙 (어떤 파일을 어떤 KMS 키로) |
| `.coderabbit.yaml` | PR 자동 리뷰 설정 |
| state | S3 버킷 `grandis-nova-prod-apnortheast2-tfstate`, 키 `prod/<이름>/terraform.tfstate`, S3 네이티브 잠금 |
| Terraform | Atlantis 는 v1.16.0 고정, 코드 요구는 `>= 1.11.0`. AWS provider `~> 6.0` |

## 설계 결정

### 스택은 `<서비스>/<범위>/` 로 나눈다

스택 폴더는 두 단계다. 첫 단계는 AWS 서비스(vpc, ecs, iam …)이고, 둘째 단계는 그 리소스가 어느 범위에 속하는지를 나타낸다.

| 둘째 단계 | 뜻 | 스택 |
| --- | --- | --- |
| `grandis-nova` | 계정 전체에 하나 (리전 없는 리소스, CloudFront 등) | init, iam, s3, cdn, edge |
| `grandis-nova/ap-northeast-2` | 계정 안의 리전 하나 | kms, ecr, sqs, acm, cognito, secretsmanager |
| `nova_apnortheast2` | VPC 하나 | vpc, securitygroup, elasticache, rds, ecs, bastion, scheduler, lambda, loadtest |
| `monitoring/<도구>/nova_apnortheast2` | 관측은 도구별로 한 단계 더 나눈다 | monitoring/cloudwatch, monitoring/lgtm |

이렇게 나누면 폴더 이름만 보고 이 스택이 계정 단위인지 VPC 단위인지 알 수 있고, 리전이나 VPC 를 하나 더 만들 때 형제 폴더를 추가하면 된다. 스택을 잘게 쪼갠 것은 plan 범위와 실패 범위를 좁히기 위해서다. 보안 그룹 규칙 하나를 고치는 PR 이 ECS 서비스 전체를 plan 하지 않는다. 대신 스택끼리 값을 넘기는 장치(아래 원격 상태)와 적용 순서 관리가 필요해진다.

예외는 loadtest 다. 부하 시험용 ECR, 버킷, 보안 그룹, IAM, 클러스터를 종류별 스택에 흩지 않고 한 스택에 모았다. 운영 리소스와 섞이지 않고, 시험이 끝나면 스택 하나만 걷어내면 된다. 자세한 내용은 [loadtest](aws-loadtest) 에 있다.

### 모듈은 그 서비스 폴더의 `_modules` 에만 둔다

저장소 전체가 같이 쓰는 모듈 폴더는 없다. `terraform/aws/iam/_modules/task_role` 처럼 그 서비스 아래 `_modules` 에 두고, 그 서비스의 스택만 `../_modules/...` 로 부른다. 모듈을 고치면 영향이 그 서비스 스택으로 한정되고, Atlantis 의 `when_modified` 에도 그 모듈 경로 하나만 적으면 된다.

| 모듈 | 쓰는 스택 |
| --- | --- |
| `kms/_modules/sops` | kms |
| `iam/_modules/task_role` | iam |
| `securitygroup/_modules/service` | securitygroup |
| `ecs/_modules/service` | ecs |
| `sqs/_modules/queue` | sqs |
| `vpc/_modules/flow_log` | vpc |
| `lambda/_modules/function` | lambda |

### 공용 파일은 복사하지 않고 심볼릭 링크로 건다

provider, 변수, 이름 규칙은 모든 스택이 똑같이 써야 한다. 그래서 원본을 `terraform/aws/` 와 `terraform/variables/` 에 하나씩 두고, 각 스택 폴더에는 [`scripts/link-global.sh`](https://github.com/Grandis-2/nova-infra/blob/main/scripts/link-global.sh) 로 상대 경로 심볼릭 링크를 만든다.

```bash
scripts/link-global.sh terraform/aws/iam/grandis-nova locals_services remote_state_global
```

| 링크 | 언제 |
| --- | --- |
| `version.tf`, `provider.tf`, `var_global.tf`, `locals_global.tf`, `global.auto.tfvars` | 항상 |
| `locals_services.tf` | 서비스 목록(`terraform/application`)을 쓰는 스택 |
| `remote_state_global.tf` | 다른 스택의 output 을 읽는 스택 |
| `provider_us_east_1.tf` | CloudFront 인증서나 CLOUDFRONT 범위 WAF 를 다루는 스택 |

Terraform 모듈로 공용 값을 넘기는 방법도 있지만, provider 블록과 backend 변수까지 모듈로 감쌀 수는 없다. 링크는 스택 입장에서 그냥 같은 폴더의 `.tf` 파일이라 별도 문법이 없다. 대가는 원본 하나를 고치면 영향이 수십 개 스택에 퍼진다는 점이다. 그래서 Atlantis 가 원본 경로를 보고 관련 스택을 모두 plan 하게 했고(아래 `when_modified`), 리뷰 도구가 같은 내용을 스택 수만큼 읽지 않도록 `.coderabbit.yaml` 의 `path_filters` 에서 스택 폴더의 링크 파일을 빼고 원본만 리뷰하게 했다.

공통 값은 [`global.auto.tfvars`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/variables/global.auto.tfvars) 에 커밋한다. `product = "nova"`, `env = "prod"`, 리전 `ap-northeast-2`, AZ `2a`·`2c`, 그리고 state 버킷 이름이다. `*.auto.tfvars` 는 `TF_VAR_*` 보다 우선하므로 이 값은 환경변수로 덮어쓸 수 없다. 실행 주체에 따라 달라지는 `assume_role_arn` 과 `terraform_actor` 만 이 파일에 두지 않고 `TF_VAR_*` 로 받는다.

### 이름과 태그는 한 곳에서 정한다

[`locals_global.tf`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/variables/locals_global.tf) 는 세 값만 만든다.

- `name_prefix = "nova-prod"` — 거의 모든 리소스 이름의 앞부분 (`nova-prod-ecs-task-execution`, 시크릿 `nova-prod/app/<서비스>` 등)
- `region_slug = "apnortheast2"` — 하이픈을 뺀 리전. S3 버킷 이름처럼 붙여 쓰는 곳에 쓴다
- `az_suffix = ["a", "c"]` — AZ 별 리소스 이름 끝자리

태그는 [`provider.tf`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/provider.tf) 의 `default_tags` 로 모든 리소스에 `Product`, `Env`, `ManagedBy = "terraform"` 을 붙인다. 리소스마다 태그를 적지 않아도 비용 보고서에서 nova 리소스를 걸러낼 수 있다. AWS 로 보내는 description 과 태그 값은 ASCII 로만 쓴다. 코드 주석은 한국어다.

이름 규칙이 고정되어 있다는 점은 순환 의존을 끊는 데도 쓰인다. iam 스택은 ecs 스택보다 먼저 적용되므로 ecs 의 output 을 읽을 수 없다. 그래서 클러스터 ARN, 로그 그룹 ARN, 경보 토픽 ARN 을 `nova-prod` 규칙으로 직접 계산한다. 자세한 내용은 [IAM](aws-iam) 에 있다.

### state 는 S3 하나, 키는 `prod/<이름>/terraform.tfstate`

모든 스택이 버킷 `grandis-nova-prod-apnortheast2-tfstate` 하나에 state 를 둔다. backend 블록에는 변수를 쓸 수 없어서 각 스택의 `backend.tf` 에는 `key`, `encrypt`, `use_lockfile` 만 적고, bucket 과 region 은 init 때 `-backend-config` 로 넣는다. 로컬에서는 `scripts/tf.sh` 가 `.env` 의 `TF_BACKEND_BUCKET` 으로, Atlantis 에서는 서버의 `TF_CLI_ARGS_init` 으로 넣는다.

```hcl
terraform {
  backend "s3" {
    key          = "prod/iam/terraform.tfstate"
    encrypt      = true
    use_lockfile = true
  }
}
```

잠금은 S3 네이티브 잠금(`use_lockfile`)이라 DynamoDB 테이블이 없다. 버킷 자체는 [init](aws-init) 스택이 만든다.

키의 가운데 이름은 대부분 폴더 이름과 같지만 세 개가 다르다. securitygroup 은 `security`, secretsmanager 는 `secrets`, kms 는 `sops` 다. 키를 바꾸면 Terraform 이 기존 state 를 못 찾고 모든 리소스를 새로 만들려 하므로 이름이 어색해도 그대로 둔다.

### 다른 스택의 값은 `local.remote_state.<스택>` 으로 읽는다

[`remote_state_global.tf`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/variables/remote_state_global.tf) 가 스택 이름과 state 위치를 짝지은 맵을 만든다. 읽는 쪽 스택은 `remote_state.tf` 에 이렇게만 쓴다.

```hcl
data "terraform_remote_state" "sqs" {
  backend = "s3"
  config  = local.remote_state.sqs
}
```

state 키를 스택마다 손으로 적으면 오타 하나로 엉뚱한 state 를 읽는다. 맵을 한 곳에 두면 키 규칙이 한 번만 쓰이고, `assume_role_arn` 이 있을 때 state 도 같은 역할로 읽게 하는 처리도 한 곳에서 끝난다.

맵에 들어 있는 스택은 sops, vpc, securitygroup, s3, sqs, ecr, acm, secretsmanager, rds, elasticache, iam, ecs, cdn, edge 다. lgtm 은 맵에 없어서 lambda 와 loadtest 가 `merge(local.remote_state_defaults, { key = "${var.env}/lgtm/terraform.tfstate" })` 로 직접 만든다.

원격 상태를 쓰면 의존이 한 방향이어야 한다. 아래층 스택은 위층의 output 을 읽지 못한다. 그래서 아래 적용 순서가 생긴다.

### 서비스 목록은 `locals_services.tf` 가 YAML 에서 만든다

[`locals_services.tf`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/variables/locals_services.tf) 는 `terraform/application/*/service.yml` 을 모두 읽어 검증한 뒤 `local.services` 맵을 만든다. ecr, iam, securitygroup, ecs, scheduler, secretsmanager 스택이 이 파일을 링크해 같은 서비스 목록을 본다. 서비스를 하나 늘릴 때 스택 여섯 곳을 고치지 않고 폴더 하나만 만들면 된다.

- 모르는 필드, 숫자가 아닌 `cpu`, 따옴표 없는 커밋 해시 `image_tag`, 겹치는 ALB 우선순위 같은 오류는 폴더 이름과 함께 plan 단계에서 멈춘다
- 여기서 파생 맵도 만든다. `deployed_services`(`deploy: true` 인 것), `scheduled_services`(`schedule` 이 있는 단발 배치), `alb_services`, `service_calls`(보안 그룹 규칙의 바탕) 등
- `secrets.sops.yml` 은 sops 가 값만 암호화하고 키는 평문으로 두므로, 복호화 없이 키 이름(= 환경변수 이름)을 읽어 `secret_keys` 로 만든다

필드별 의미와 검증 규칙은 [application](application) 에 있다.

### apply 는 Atlantis 로만 한다

사람은 로컬에서 plan 까지만 한다. 쓰기는 PR 에 `atlantis apply` 댓글을 달아 Atlantis 가 한다. 이를 두 겹으로 막는다.

1. **IAM** — 로컬 자격증명은 읽기 전용 역할이다. apply 를 해도 도중에 AccessDenied 로 멈춘다. Atlantis 만 `TF_VAR_assume_role_arn` 으로 쓰기 역할을 받는다 (`provider.tf` 의 `assume_role` 이 빈 값이면 건너뛴다).
2. **스크립트** — `scripts/tf.sh` 는 `apply`, `destroy`, `import`, `state rm` 같은 쓰기 명령을 시작조차 하지 않는다. 반쯤 적용되다 멈추는 일을 막기 위해서다.

이렇게 한 이유는 세 가지다. plan 결과가 PR 댓글로 남아 무엇이 바뀌는지 누구나 본다. 적용한 코드와 main 브랜치가 어긋나지 않는다 (`automerge: true` 라 apply 가 모두 성공해야 PR 이 병합된다). 그리고 비밀을 푸는 KMS 권한을 사람의 평소 자격증명에 주지 않아도 된다. secretsmanager 와 cognito 스택은 sops 파일을 풀어야 plan 이 되는데, 읽기 전용 역할에는 그 권한이 없으므로 이 두 스택은 Atlantis 나 관리자 세션에서만 plan 된다.

예외는 최초 구축이다. state 버킷(init), sops 키(kms), VPC 는 Atlantis 가 뜨기 전에 있어야 하므로 관리자 세션에서 `TF_ALLOW_LOCAL_WRITE=1` 로 직접 적용했다. Atlantis 자체는 별도 저장소 [atlantis-deploy](https://github.com/Grandis-2/atlantis-deploy) 에서 사람이 직접 apply 한다. Atlantis 가 자기 자신을 apply 하는 순환을 피하려는 것이다. Atlantis 의 쓰기 역할, 사람이 쓰는 읽기 전용 역할과 비상 관리자 역할은 이 저장소에서 만들지 않는다.

## atlantis.yaml

[`atlantis.yaml`](https://github.com/Grandis-2/nova-infra/blob/main/atlantis.yaml) 은 스택 하나를 프로젝트 하나로 정의한다. 프로젝트는 22개이고 모두 `workspace: default`, `terraform_version: v1.16.0` 이다. 저장소에는 사용자 정의 워크플로가 없다. plan 과 apply 는 Atlantis 기본 단계 그대로이고, 실행 역할과 backend 설정은 서버 환경변수로 들어온다.

### 전역 설정

| 설정 | 값 | 이유 |
| --- | --- | --- |
| `automerge` | `true` | 모든 프로젝트의 apply 가 성공하면 PR 을 병합한다. main 이 곧 적용된 상태다 |
| `parallel_plan`, `parallel_apply` | `false` | Atlantis 태스크 메모리가 작아 plan 을 하나씩 돌린다 |
| `abort_on_execution_order_fail` | `true` | 아래층 apply 가 실패하면 위층은 적용하지 않는다 |
| `apply_requirements` | `[mergeable]` | 지금은 혼자 운영해서 승인(`approved`)을 빼 두었다. 팀원이 승인할 수 있게 되면 되돌린다는 TODO 가 각 프로젝트에 있다 |

### 자동 plan 범위 (`when_modified`)

PR 에서 바뀐 파일이 속한 스택만 plan 한다. 각 프로젝트는 자기 폴더의 `*.tf`, `*.tfvars`, `.terraform.lock.hcl` 에 더해 링크한 원본도 본다. 링크 파일은 git 에서 바뀌지 않고 원본만 바뀌므로, 원본 경로를 적지 않으면 공용 변수를 고친 PR 이 아무 스택도 plan 하지 않는다.

- 모든 스택: `terraform/variables/*.tf`, `*.tfvars`, `terraform/aws/*.tf`
- 모듈을 쓰는 스택: 그 `_modules/<이름>/*.tf`
- 서비스 목록을 쓰는 스택(securitygroup, ecr, iam, ecs, scheduler, secretsmanager): `terraform/application/*/*.yml`
- monitoring(cloudwatch): `application/*/service.yml` 만. 서비스 목록은 ecs output 에서 읽으므로 ecs 를 apply 한 뒤 `atlantis plan -p monitoring` 으로 다시 plan 해야 새 서비스의 경보가 들어간다
- lgtm: `config/**`, `gateway/**`, `rum/**` 설정 파일
- lambda: `functions/**`. 코드만 바뀌어도 zip 해시가 바뀌어 함수가 다시 올라간다
- loadtest: `application/member/application.yml`. 토큰 발급기가 member 의 JWT 설정을 읽는다
- cognito: `*.yml` (사용자 목록 `users.sops.yml`)

init 만 `autoplan.enabled: false` 다. 필요하면 `atlantis plan -p init` 으로 직접 부른다.

### 적용 순서 (`execution_order_group`)

| 층 | 스택 |
| --- | --- |
| 0 | init, sops(kms) |
| 1 | vpc |
| 2 | securitygroup, s3, sqs, ecr, acm, cognito, secretsmanager |
| 3 | elasticache, cdn |
| 4 | iam, rds |
| 5 | ecs, bastion |
| 6 | edge, scheduler, monitoring, lgtm |
| 7 | lambda, loadtest |

```mermaid
flowchart LR
  L0[0 init · sops] --> L1[1 vpc] --> L2[2 sg · s3 · sqs · ecr<br/>acm · cognito · secrets] --> L3[3 elasticache · cdn] --> L4[4 iam · rds] --> L5[5 ecs · bastion] --> L6[6 edge · scheduler<br/>monitoring · lgtm] --> L7[7 lambda · loadtest]
```

한 PR 이 여러 층을 바꾸면 위층 plan 은 아래층이 apply 되기 전의 값으로 만들어진다. 아래층을 apply 한 뒤 `atlantis plan -p <위층>` 으로 다시 plan 하고 apply 한다. iam 의 배포 역할처럼 이 순서를 어기면 조용히 잘못 적용되는 곳은 `precondition` 으로 plan 을 멈추게 해 두었다.

## .sops.yaml

[`.sops.yaml`](https://github.com/Grandis-2/nova-infra/blob/main/.sops.yaml) 은 두 종류의 파일을 암호화한다. 둘 다 [KMS](aws-kms) 스택의 common 키와 `nova-sops-common` 역할을 쓴다. 규칙에 적는 값은 `<키 ARN>+<역할 ARN>` 형식이고, kms 스택의 `sops_kms` output 과 같다.

| 파일 | 내용 | 푸는 스택 |
| --- | --- | --- |
| `terraform/application/<서비스>/secrets.sops.yml` | 외부에서 받은 서비스 비밀 (지금은 member, payment) | [secretsmanager](aws-secretsmanager) |
| `terraform/aws/cognito/<계정>/<리전>/users.sops.yml` | Grafana 사용자 이메일과 역할 | [cognito](aws-cognito) |

평문 원본(`secret.yml`, `secrets.yaml`, `*.dec.yaml`)은 `.gitignore` 로 커밋을 막는다.

## .coderabbit.yaml

[`.coderabbit.yaml`](https://github.com/Grandis-2/nova-infra/blob/main/.coderabbit.yaml) 은 PR 자동 리뷰 설정이다. 이 저장소에는 GitHub Actions CI 가 없어서, 정적 검사는 CodeRabbit 이 함께 돌리는 도구(tflint, checkov, trivy, gitleaks, shellcheck, yamllint, markdownlint)가 맡는다.

- 리뷰 언어는 한국어, `profile: assertive`. 지적마다 무엇이 깨지는지와 근거를 적게 한다
- 리뷰하지 않는 파일: 구성도 이미지, `.terraform.lock.hcl`, `secrets.sops.yml`, 스택 폴더의 링크 파일
- 경로별 지침으로 무엇을 먼저 볼지 정했다. Terraform 은 교체 · 삭제를 부르는 변경, 넓은 IAM 권한, 상태에 남는 비밀을 본다. `application/` 은 `service.yml` 검증 규칙과 ALB 우선순위 충돌을 본다
- 의도한 설계라 지적하지 말 것도 적었다. 서비스 간 HTTP, 단일 AZ RDS, 꺼 둔 인터페이스 엔드포인트와 Flow Logs, Fargate Spot 만 쓰는 것 등이다. 같은 지적이 PR 마다 반복되지 않게 하려는 것이다
- PR 제목은 `<type>(<스택>): <한글 요약>` 형식, 본문에는 Jira 키(`NV-숫자`)가 있는지 경고로 확인한다

## scripts

| 스크립트 | 용도 |
| --- | --- |
| [`tf.sh`](https://github.com/Grandis-2/nova-infra/blob/main/scripts/tf.sh) | `.env` 를 읽고 `terraform -chdir=<스택>` 을 실행한다. init 에 backend 설정을 붙이고, 쓰기 명령은 `TF_ALLOW_LOCAL_WRITE=1` 과 관리자 세션이 모두 있을 때만 통과시킨다. 경로 앞 `aws/` 는 생략할 수 있다 (`scripts/tf.sh vpc/nova_apnortheast2 plan`) |
| [`link-global.sh`](https://github.com/Grandis-2/nova-infra/blob/main/scripts/link-global.sh) | 새 스택 폴더에 공용 파일 링크를 만든다. `terraform/aws/` 아래만 받는다 |
| [`validate-all.sh`](https://github.com/Grandis-2/nova-infra/blob/main/scripts/validate-all.sh) | 모든 스택과 모듈에 `terraform fmt -check` 와 `validate` 를 돌린다. `init -backend=false` 에 임시 `TF_DATA_DIR` 을 써서 원격 상태와 기존 `.terraform` 을 건드리지 않는다 |
| [`app-secrets.sh`](https://github.com/Grandis-2/nova-infra/blob/main/scripts/app-secrets.sh) | 서비스 비밀 `secret.yml` 을 검사해 `secrets.sops.yml` 로 암호화하거나 다시 푼다. 키가 환경변수 이름 형식인지, 인프라가 넣는 이름(`SPRING_DATASOURCE_PASSWORD` 등)과 겹치지 않는지, 값이 문자열인지 본다. 풀 때는 `umask 077` 로 임시 파일에 먼저 풀어 실패해도 빈 원문이 남지 않게 한다 |

## 운영 메모

- 새 스택을 만들 때 순서: 폴더 생성 → `link-global.sh` 로 링크 → `backend.tf` 에 새 키 → 다른 스택이 읽을 거면 `remote_state_global.tf` 맵에 추가 → `atlantis.yaml` 에 프로젝트 추가(층 번호와 `when_modified`). 아직 저장소에 올리지 않은 스택의 프로젝트는 `autoplan.enabled: false` 로 둔다. 켜 두면 공용 파일이 바뀐 PR 에서 Atlantis 가 없는 폴더를 plan 하다 실패한다.
- 스택 하나는 PR 하나에 층 하나씩 올린다. 여러 층을 한 PR 에 섞으면 위층 plan 을 다시 돌려야 한다.
- state 키와 `remote_state_global.tf` 의 키 경로는 바꾸지 않는다.
- `global.auto.tfvars` 의 `tfstate_bucket` 은 atlantis-deploy 저장소의 `terraform.tfvars` 에 있는 버킷 이름과 같아야 한다.
- 로컬 plan 은 `.env` 를 만든 뒤 `scripts/tf.sh <스택> init`, `plan` 순서로 한다. secretsmanager 와 cognito 는 로컬 읽기 전용 역할로 plan 되지 않는다.
