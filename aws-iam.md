# IAM

ECS 태스크, 배치 스케줄러, GitHub Actions, bastion, 관측 스택이 쓰는 IAM 역할을 만든다. 서비스별 태스크 역할은 `terraform/application/<서비스>/service.yml` 에서 자동으로 생기고, 권한도 그 파일에 적은 큐와 버킷까지만 준다. 사람과 Atlantis 가 쓰는 역할은 이 저장소에서 만들지 않는다.

경로: [`terraform/aws/iam/grandis-nova`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/iam/grandis-nova), 모듈 [`terraform/aws/iam/_modules/task_role`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/iam/_modules/task_role)

## 한눈에 보기

| 역할 | 주체 | 하는 일 | 파일 |
| --- | --- | --- | --- |
| `nova-prod-<서비스>-task` × 10 | ECS 태스크 (앱 코드) | `service.yml` 의 큐 · 업로드 버킷 · 대수 조정, ECS Exec | `main.tf`, 모듈 `task_role` |
| `nova-prod-ecs-task-execution` | ECS 에이전트 | 이미지 pull, 로그, `app/*` · `shared/*` · `db/app/*` 시크릿 읽기 | `execution.tf` |
| `nova-prod-migration-execution` | ECS 에이전트 (Flyway 태스크) | 이미지 pull, 로그, `db/migrator` 시크릿 읽기 | `migration.tf` |
| `nova-prod-github-deploy` | GitHub Actions (be 저장소 main) | ECR push, 서비스 재배포, 마이그레이션 태스크 실행 | `github_deploy.tf` |
| `nova-prod-github-deploy-mock` | GitHub Actions (mock 저장소 main) | mock 이미지 · 서비스 · 마이그레이션만 | `github_deploy_mock.tf` |
| `nova-prod-scheduler-execution` | EventBridge Scheduler | 배치 태스크 `RunTask`, 실패 시 DLQ 로 보내기 | `scheduler.tf` |
| `nova-prod-ecs-infrastructure-lb` | ECS | Blue/Green 때 리스너 규칙 · 타깃 그룹 전환 | `ecs_lb.tf` |
| `nova-prod-bastion` (+ 인스턴스 프로파일) | EC2 | SSM 접속 | `bastion.tf` |
| `nova-prod-obs` | 관측 스택 ECS 태스크 | Loki · Tempo · Mimir 버킷, 설정 버킷 읽기, 경보 SNS, CloudWatch 읽기 | `obs.tf` |
| `nova-prod-obs-execution` | 관측 스택 ECS 에이전트 | Grafana · mysqld_exporter 시크릿 읽기 | `obs.tf` |
| `nova-prod-obs-instance` (+ 프로파일) | 관측 클러스터 EC2 | ECS 에이전트, SSM, 데이터 EBS 붙이기 | `obs.tf` |

GitHub OIDC 공급자는 계정에 이미 있어서 만들지 않고 조회해 쓴다 (`create_github_oidc_provider = false`).

## 설계 결정

### 태스크 역할은 서비스마다 하나, 권한은 `service.yml` 에서 나온다

`module "task_role"` 이 `local.services` 를 `for_each` 로 돌아 서비스마다 역할 하나를 만든다. `deploy: false` 인 서비스도 역할은 미리 만든다. 권한은 `service.yml` 의 필드에서 정해진다.

| `service.yml` 필드 | 붙는 정책 | 내용 |
| --- | --- | --- |
| (모든 서비스) | `base` | ECS Exec 채널(`ssmmessages:*Channel`), `/ecs/nova-prod*` 로그 그룹 쓰기 |
| `queues.send` | `queue` / `Send` | `SendMessage`, `GetQueueUrl`, `GetQueueAttributes` |
| `queues.consume` | `queue` / `Consume` | 받기 · 지우기 · 가시성 변경 + `GetQueueUrl` · `GetQueueAttributes` |
| `queues.dlq` | `queue` / `InspectDlq` | DLQ 에 대해 consume 과 같은 권한 |
| `queues.dlq_send` | `queue` / `SendToDlq` | 재시도해도 같은 결과가 나올 메시지를 DLQ 에 바로 넣기 |
| `uploads` | `upload` / `PutImages` | 업로드 버킷 `products/`, `promotions/`, `banners/` 아래 `PutObject` |
| `upload_cleanup` | `upload` / `DeleteImages` | 같은 접두 아래 `DeleteObject` |
| `scales` | `scaling` | 지정한 ECS 서비스의 최소 대수 바꾸기 |

서비스를 하나 늘리면 이 스택을 고칠 필요가 없고, 큐 권한도 큐 이름으로 적은 것만 생긴다. 권한 요약은 output `service_permissions` 로 plan 에서 바로 보인다. 지금은 catalog 만 `uploads`, batch-imagecleanup 만 `upload_cleanup`, preorder 만 `scales`(waitingroom, preorder)를 쓴다.

태스크 역할에는 KMS 권한을 주지 않는다. JWT 서명은 KMS 가 아니라 Secrets Manager 에 넣은 PEM 개인키로 한다.

### 업로드 권한은 객체 접두와 버킷 정책을 함께 확인한 뒤 준다

`upload` 정책은 버킷 전체가 아니라 catalog 의 이미지 용도별 접두 세 개로 좁힌다. 앱에 용도가 늘면 이 목록도 늘려야 하고, 빠지면 그 용도의 업로드가 AccessDenied 로 실패한다.

권한을 주기 전에 업로드 버킷 정책에 비TLS 요청 거부가 실제로 걸려 있는지도 본다. 정책은 [cdn](aws-cdn) 스택이 붙이는데, 적용 순서에 기대지 않고 `data "aws_s3_bucket_policy"` 로 실제 정책을 읽어 `postcondition` 으로 구문을 검사한다. 모든 주체, `s3:*`, 버킷과 객체, `aws:SecureTransport = false` 조건 하나만 있는 Deny 문이 있어야 통과한다. 조건이 더 붙은 Deny 는 거부 범위가 좁아지므로 통과시키지 않는다.

### 대수 조정 권한은 대상 서비스로 좁힌다

preorder 는 회차 일정에 맞춰 waitingroom 과 자기 자신의 최소 대수를 미리 올린다. Application Auto Scaling 의 확장 대상 ARN 은 무작위 id 라 대상별로 묶을 수 없다. 그래서 `RegisterScalableTarget` 은 조건으로 "ECS 서비스의 DesiredCount" 로만 좁히고, 실제로 어느 서비스인지는 등록할 때 함께 필요한 `ecs:DescribeServices` · `ecs:UpdateService` 를 대상 서비스 ARN 으로 묶어 제한한다. 결과적으로 preorder 는 `scales` 에 적은 서비스만 건드릴 수 있다.

### 실행 역할은 공용 하나, 시크릿은 이름 패턴으로 준다

서비스 태스크는 실행 역할 하나(`nova-prod-ecs-task-execution`)를 같이 쓴다. AWS 관리형 `AmazonECSTaskExecutionRolePolicy` 에 시크릿 읽기 정책 하나를 더한다.

```hcl
Resource = [for p in ["app", "shared", "db/app"] :
  "arn:...:secret:${local.name_prefix}/${p}/*"]
```

시크릿 ARN 을 하나씩 나열하지 않고 이름 패턴으로 주므로, 서비스 비밀이 새로 생겨도 iam 을 다시 적용할 필요가 없다. 대신 이 공용 역할은 모든 서비스의 비밀을 읽을 수 있다. 서비스별로 실행 역할을 나누면 이 범위를 줄일 수 있지만 역할 수가 서비스 수만큼 늘어난다. 지금은 공용 하나를 두고, 사람용 비밀만 패턴 밖으로 뺐다.

패턴에 걸리지 않는 비밀은 다음과 같다. 이 비밀들은 각각 별도 실행 역할만 읽는다.

| 비밀 | 읽는 역할 |
| --- | --- |
| `nova-prod/db/admin` (DB 마스터) | 없음 (사람만) |
| `nova-prod/db/migrator` | `nova-prod-migration-execution` |
| `nova-prod/db/exporter` | `nova-prod-obs-execution` |
| `nova-prod/ops/*` (관리자 비밀번호, Grafana admin · OAuth, 부하 시험 헤더) | 공용 실행 역할은 못 읽는다. Grafana 관련은 `nova-prod-obs-execution` |

ECS 를 이 역할로 assume 하는 신뢰 정책(`ecs_assume`)에는 `aws:SourceAccount` 조건을 걸어 다른 계정의 ECS 가 이 역할을 빌리지 못하게 했다. 서비스 태스크 역할, 마이그레이션, 관측 역할도 같은 신뢰 정책을 쓴다.

### 마이그레이션은 별도 실행 역할로 돌린다

배포 전 DB 마이그레이션(Flyway)은 RDS 가 VPC 안에 있어 GitHub 러너에서 직접 닿지 않는다. 그래서 배포 역할이 클러스터 안에 마이그레이션 태스크를 `RunTask` 로 띄우고 끝나기를 기다린다. 이 태스크는 스키마를 바꾸는 `db/migrator` 계정을 써야 하는데, 공용 실행 역할에 그 권한을 주면 모든 서비스가 마이그레이션 계정을 읽을 수 있게 된다. 그래서 `nova-prod-migration-execution` 을 따로 두고 `nova-prod/db/migrator-??????` 하나만 읽게 했다 (끝 6자리는 Secrets Manager 가 붙이는 접미사). Flyway 는 AWS API 를 부르지 않으므로 태스크 역할은 두지 않는다. mock 마이그레이션도 같은 DB 계정을 쓰므로 이 실행 역할을 같이 쓴다.

### GitHub Actions 는 장기 키 없이 OIDC 로, main 브랜치만

배포 역할은 GitHub OIDC 토큰을 받아 `AssumeRoleWithWebIdentity` 로 잠깐 빌린다. 저장소에 액세스 키를 두지 않는다. 신뢰 정책은 두 조건을 건다.

- `aud = sts.amazonaws.com`
- `sub` 가 `repo:<저장소>:ref:refs/heads/main` 과 일치

저장소는 `owner@id/repo@id` 형식(immutable subject)으로 적는다. 저장소 이름이 같은 다른 저장소가 생기거나 이름이 바뀌어도 ID 가 다르면 역할을 빌릴 수 없다. 반대로 저장소를 옮기면 ID 가 바뀌므로 `terraform.tfvars` 를 다시 확인해야 한다. 세션은 최대 1시간이다.

be 배포 역할(`nova-prod-github-deploy`)의 권한은 다음과 같다.

| Sid | 권한 | 범위 |
| --- | --- | --- |
| `EcrLogin`, `EcrPush` | ECR 로그인, 이미지 push | mock 저장소 두 개를 뺀 nova ECR 저장소 |
| `DeployService` | `UpdateService`, `DescribeServices`, `ListTasks`, `DescribeTasks` | `ecs:cluster` 조건으로 nova-prod 클러스터 |
| `DescribeCluster` | `DescribeClusters` | nova-prod 클러스터 (이 액션은 클러스터 조건 키를 지원하지 않아 리소스로 제한) |
| `WatchDeployments` | Blue/Green 진행 상황 조회 | nova-prod 의 서비스 · 배포 · 리비전 |
| `RunMigration`, `PassMigrationRole` | 마이그레이션 태스크 실행, 마이그레이션 실행 역할만 넘기기 | `nova-prod-migration` 태스크 정의 |
| `ReadMigrationTarget`, `ReadMigrationLogs` | SSM 파라미터 `/nova-prod/migration/run-task`, Flyway 로그 | ecs 스택이 적어 둔 실행 대상과 로그 |

`RegisterTaskDefinition` 은 주지 않는다. 태스크 정의는 Terraform 이 관리하고, 배포는 `force-new-deployment` 로 같은 정의를 다시 띄우는 것뿐이다. 그래서 GitHub Actions 가 컨테이너 설정이나 역할을 바꿀 수 없다.

mock 저장소는 별도 역할(`nova-prod-github-deploy-mock`)을 받는다. be 역할을 같이 쓰면 mock 워크플로가 모든 nova 이미지와 서비스에 손댈 수 있기 때문이다. mock 역할은 `nova/mock` · `nova/mock-migration` 저장소, `nova-prod-mock` 서비스, mock 마이그레이션 태스크만 다룬다. 반대로 be 역할의 ECR push 대상에서는 mock 저장소 두 개를 뺀다.

### 배치 스케줄러는 예약된 배치의 역할만 넘길 수 있다

EventBridge Scheduler 가 쓰는 `nova-prod-scheduler-execution` 은 nova-prod 클러스터에서 `nova-prod-*` 태스크 정의를 `RunTask` 로 띄운다. 태스크에 넘길 수 있는 역할(`iam:PassRole`)은 공용 실행 역할과, `service.yml` 에 `schedule` 이 있는 서비스의 태스크 역할뿐이다. 실행에 실패한 호출은 sqs 스택의 스케줄러 DLQ 로 보낸다. 신뢰 정책에는 ECS 실행 역할과 같은 `aws:SourceAccount` 조건이 걸려 있다.

### 다른 스택의 ARN 은 이름 규칙으로 계산해 순환을 끊는다

iam 은 층 4, ecs 는 층 5, monitoring 은 층 6 이다. ecs 는 iam 의 역할 ARN 을 원격 상태로 읽으므로, iam 이 거꾸로 ecs 의 output 을 읽으면 순환이 된다. 그래서 iam 은 ecs 와 monitoring 이 만드는 리소스의 ARN 을 `nova-prod` 이름 규칙으로 직접 만든다.

- 클러스터 `cluster/nova-prod`, 서비스 `service/nova-prod/nova-prod-<서비스>`, 태스크 정의 `task-definition/nova-prod-*`
- 로그 그룹 `/ecs/nova-prod*`, 마이그레이션 SSM 파라미터와 로그 그룹
- 경보 SNS 토픽 `nova-prod-alerts` (monitoring 스택)
- 관측 데이터 EBS 의 Name 태그 `nova-prod-obs-data` (ecs 스택)

대가는 그 스택에서 이름을 바꾸면 iam 의 권한이 조용히 빗나간다는 점이다. 이름을 바꿀 때는 iam 의 계산식도 함께 고친다.

반대로 이미 앞 층에 있는 sqs, s3, ecr, secretsmanager 는 원격 상태로 읽는다.

### 순서가 어긋난 plan 은 precondition 으로 막는다

be 배포 역할의 ECR push 권한은 ecr 스택의 저장소 목록으로 만든다. ecr 을 적용하기 전에 만든 plan 을 적용하면 `migration` 저장소가 빠진 채 들어가고, release 는 마이그레이션 이미지를 올리지 못해 아무것도 배포하지 못한다. 그래서 `aws_iam_role_policy.github_deploy` 에 `precondition` 을 걸어 ecr output 에 `migration` 이 없으면 plan 을 멈춘다.

### 관측 스택 역할은 서비스 역할과 섞지 않는다

관측 스택(LGTM)은 태스크 역할, 실행 역할, 컨테이너 인스턴스 역할을 따로 가진다.

- 태스크 역할 `nova-prod-obs`: Loki · Tempo · Mimir 버킷의 객체 읽기 · 쓰기 · 삭제(보존 기간 지난 블록을 compactor 가 지운다), 설정 버킷 읽기, 경보 토픽 `sns:Publish`, Grafana CloudWatch 데이터소스용 지표 조회, ECS Exec. CloudWatch Logs Insights 권한은 주지 않는다. 조회한 데이터 양만큼 과금되기 때문이다.
- 실행 역할 `nova-prod-obs-execution`: Grafana admin 비밀번호, Grafana OAuth 클라이언트 secret, mysqld_exporter DB 비밀번호만 읽는다.
- 인스턴스 역할 `nova-prod-obs-instance`: ECS 에이전트와 SSM 관리형 정책, 그리고 부팅 때 데이터 EBS 를 붙이는 권한. 붙일 수 있는 볼륨은 Name 태그가 `nova-prod-obs-data` 인 것, 붙는 인스턴스는 이 프로파일을 쓰는 것으로 한정한다. 태스크에서는 인스턴스 메타데이터 접근을 막아 두었으므로(ecs 스택의 `ECS_AWSVPC_BLOCK_IMDS`) 이 권한이 컨테이너에 닿지 않는다.

역할 이름 `nova-prod-obs` 는 바꾸지 않는다. [s3](aws-s3) 스택의 관측 버킷 정책이 이 이름의 역할만 객체에 접근하게 막아 두었다.

## 다른 스택과의 연결

읽는 원격 상태: [s3](aws-s3) (업로드 버킷, 관측 버킷), [sqs](aws-sqs) (큐 · DLQ ARN, 스케줄러 DLQ), [ecr](aws-ecr) (저장소 ARN), [secretsmanager](aws-secretsmanager) (Grafana admin 시크릿 ARN). 서비스 목록은 `locals_services.tf` 로 읽는다.

| output | 읽는 스택 |
| --- | --- |
| `task_execution_role_arn` | ecs, lgtm (수집 게이트웨이 · RUM 수집기 태스크) |
| `task_role_arns` | ecs |
| `migration_execution_role_arn` | ecs (마이그레이션 태스크 정의) |
| `ecs_lb_role_arn` | ecs (Blue/Green) |
| `scheduler_role_arn` | [scheduler](aws-scheduler) |
| `bastion_instance_profile` | [bastion](aws-bastion) |
| `obs_task_role_arn`, `obs_execution_role_arn` | [lgtm](monitoring-lgtm) |
| `obs_instance_profile` | [ecs](aws-ecs) (관측 클러스터 용량 공급자) |
| `github_deploy_role_arn`, `github_mock_deploy_role_arn` | 각 저장소 워크플로의 `role-to-assume` |
| `service_permissions` | 사람이 plan 에서 확인하는 요약 |

## 운영 메모

- 사람의 읽기 전용 역할, 비상 관리자 역할, Atlantis 의 Terraform 역할은 이 저장소에서 만들지 않는다 (Atlantis 쪽은 atlantis-deploy 저장소). Atlantis 역할은 `nova-*` 이름의 IAM 리소스만 관리할 수 있으므로 여기서 만드는 역할 이름은 모두 `nova-` 로 시작해야 한다.
- 새 서비스는 `service.yml` 만 추가하면 태스크 역할이 생긴다. `uploads` · `upload_cleanup` 을 켜려면 cdn 스택이 업로드 버킷 정책을 먼저 붙여 두어야 한다 (위 `postcondition` 이 확인한다).
- 업로드 이미지 용도를 늘리면 `_modules/task_role/main.tf` 의 `upload_objects` 접두 목록도 늘린다.
- GitHub 저장소를 옮기거나 새로 만들면 `gh api repos/<owner>/<repo>/actions/oidc/customization/sub` 로 ID 형식을 확인해 `terraform.tfvars` 를 고친다.
- 정책 이름(`read-grafana-secret` 등)은 바꾸지 않는다. 이름을 바꾸면 지웠다가 다시 만들어서 그 사이 권한이 비는 순간이 생긴다.
