# IAM

ECS 태스크, 배치 스케줄러, GitHub Actions, bastion, 관측 스택이 사용하는 IAM 역할을 만듭니다. 서비스별 태스크 역할은 `terraform/application/<서비스>/service.yml`마다 하나씩 생기고, 권한도 그 파일에 적은 큐와 버킷까지만 줍니다. 사람과 Atlantis가 쓰는 역할은 이 저장소가 아니라 atlantis-deploy 저장소에 있습니다.

코드는 [`terraform/aws/iam/grandis-nova`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/iam/grandis-nova)와 모듈 [`_modules/task_role`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/iam/_modules/task_role)에 있습니다.

| 역할 | 사용하는 주체 | 하는 일 |
| --- | --- | --- |
| `nova-prod-<서비스>-task` | 서비스 태스크 | `service.yml`에 적은 큐와 업로드 버킷 사용, ECS Exec |
| `nova-prod-ecs-task-execution` | 서비스 태스크의 ECS 에이전트 | 이미지 pull, 로그 전송, 서비스 비밀 읽기 |
| `nova-prod-migration-execution` | Flyway 마이그레이션 태스크 | `db/migrator` 비밀 하나만 읽기 |
| `nova-prod-github-deploy` | be 저장소 GitHub Actions | 이미지 push, 서비스 재배포, 마이그레이션 실행 |
| `nova-prod-github-deploy-mock` | mock 저장소 GitHub Actions | mock 이미지와 서비스만 배포 |
| `nova-prod-scheduler-execution` | EventBridge Scheduler | 배치 태스크 실행 |
| `nova-prod-ecs-infrastructure-lb` | ECS | Blue/Green 배포 때 리스너 전환 |
| `nova-prod-bastion` | bastion EC2 | SSM 접속 |
| `nova-prod-obs` 외 2개 | 관측 스택 | 관측 버킷 사용, 경보 발송, Grafana 비밀 읽기 |

## 설계 결정

### 태스크 역할의 권한은 `service.yml`에서 만들어집니다

서비스마다 역할을 하나씩 만들고, 권한은 `service.yml`에 적은 필드로 정합니다. `queues.send`에 적은 큐에는 보내기 권한이, `queues.consume`에 적은 큐에는 받기와 지우기 권한이 붙습니다. `uploads`를 켠 서비스는 업로드 버킷의 이미지 경로에 쓸 수 있고, `scales`에 적은 서비스의 최소 대수를 바꿀 수 있는 권한도 같은 방식으로 붙습니다. 서비스를 하나 늘려도 이 스택은 고칠 필요가 없고, 권한은 이름을 적은 리소스에만 생깁니다. 권한 요약은 출력 `service_permissions`로 plan에서 바로 확인할 수 있습니다.

업로드 권한을 주기 전에는 업로드 버킷에 HTTPS가 아닌 요청을 거부하는 정책이 실제로 걸려 있는지 확인합니다. 이 정책은 [cdn](aws-cdn) 스택이 붙이는데, 적용 순서를 믿지 않고 실제 버킷 정책을 읽어 `postcondition`으로 검사합니다. 정책이 없거나 거부 범위가 좁아져 있으면 plan이 멈춥니다.

### 실행 역할은 하나를 함께 쓰고, 비밀은 이름 패턴으로 허용합니다

서비스 태스크는 실행 역할 `nova-prod-ecs-task-execution` 하나를 함께 씁니다. 이 역할은 `nova-prod/app/*`, `nova-prod/shared/*`, `nova-prod/db/app/*` 이름의 비밀을 읽을 수 있습니다. 비밀 ARN을 하나씩 나열하지 않으므로 서비스 비밀이 새로 생겨도 이 스택을 다시 적용할 필요가 없습니다.

대신 이 역할은 모든 서비스의 비밀을 읽을 수 있습니다. 서비스마다 실행 역할을 나누면 범위가 줄지만 역할도 서비스 수만큼 늘어납니다. 그래서 역할은 하나로 두고, 서비스가 읽을 필요가 없는 비밀을 패턴 밖에 둡니다. DB 마스터 비밀은 어떤 역할도 읽지 못합니다. 운영 비밀(`nova-prod/ops/*`)도 패턴 밖에 있어서, 관측 스택과 부하 시험 역할이 각자 필요한 것만 따로 허용받아 읽습니다.

배포 전에 실행하는 Flyway 마이그레이션은 스키마를 바꾸는 `db/migrator` 계정을 씁니다. 이 권한을 공용 실행 역할에 주면 모든 서비스가 마이그레이션 계정을 읽게 되므로, `nova-prod-migration-execution`을 따로 두고 그 비밀 하나만 읽게 했습니다.

### GitHub Actions는 장기 키 없이 OIDC로 main 브랜치에서만 역할을 받습니다

배포 역할은 GitHub OIDC 토큰으로 잠시 빌려 쓰며, 저장소에 액세스 키를 두지 않습니다. 신뢰 정책은 대상 저장소의 main 브랜치에서 온 토큰만 받습니다. 저장소는 이름과 함께 고유 ID로 적기 때문에, 같은 이름의 저장소가 새로 생기더라도 이 역할을 빌릴 수 없습니다.

배포 역할에는 태스크 정의를 등록하는 권한을 주지 않습니다. 태스크 정의는 Terraform이 관리하고, 배포는 같은 정의로 태스크를 다시 띄울 뿐입니다. 그래서 GitHub Actions는 컨테이너 설정이나 역할을 바꿀 수 없습니다. mock 저장소에는 별도 역할을 주어 mock 이미지와 서비스만 다루게 했고, be 역할의 이미지 push 대상에서는 mock 저장소를 뺐습니다.

### 나중에 적용되는 스택의 ARN은 이름 규칙으로 계산합니다

iam은 4층, ecs는 5층, monitoring은 6층에 있습니다. ecs가 iam의 역할 ARN을 원격 상태로 읽기 때문에, iam이 거꾸로 ecs의 출력을 읽으면 순환이 생깁니다. 그래서 iam은 클러스터, 서비스, 로그 그룹, 경보 토픽의 ARN을 `nova-prod` 이름 규칙으로 직접 계산합니다. 그 대가로 해당 스택에서 리소스 이름을 바꾸면 iam의 권한이 아무 오류 없이 빗나갑니다. 먼저 적용되는 sqs, s3, ecr, secretsmanager의 값은 원격 상태로 읽습니다.

적용 순서가 어긋난 plan은 `precondition`으로 막습니다. be 배포 역할의 이미지 push 권한은 ecr 스택의 저장소 목록으로 만드는데, ecr보다 먼저 만든 plan을 적용하면 마이그레이션 저장소가 빠진 채 들어가 배포 전체가 실패합니다. 그래서 그 저장소가 없으면 plan을 멈춥니다.

### 관측 스택의 역할은 서비스 역할과 섞지 않습니다

관측 스택은 태스크 역할, 실행 역할, 컨테이너 인스턴스 역할을 따로 가집니다. 태스크 역할은 Loki, Tempo, Mimir 버킷의 객체를 읽고 쓰고 지울 수 있지만, CloudWatch Logs Insights 권한은 받지 않습니다. 조회한 데이터 양만큼 요금이 붙기 때문입니다. 실행 역할은 Grafana와 mysqld_exporter가 쓰는 비밀만 읽습니다.

## 다른 스택과의 관계

[s3](aws-s3), [sqs](aws-sqs), [ecr](aws-ecr), [Secrets Manager](aws-secretsmanager) 스택의 상태를 읽습니다. 만든 역할은 [ECS](aws-ecs), [스케줄러](aws-scheduler), [bastion](aws-bastion), [LGTM](monitoring-lgtm) 스택이 읽어 가고, 배포 역할 ARN은 각 저장소 워크플로의 `role-to-assume`에 들어갑니다.

## 운영할 때 주의할 점

- 이 스택에서 만드는 역할과 인스턴스 프로파일의 이름은 모두 `nova-`로 시작해야 합니다. Atlantis는 그 이름의 IAM 리소스만 관리할 수 있습니다.
- ecs나 monitoring 스택에서 리소스 이름을 바꿀 때는 iam의 ARN 계산식도 함께 고칩니다.
- 역할 이름 `nova-prod-obs`는 바꾸지 않습니다. [s3](aws-s3) 스택의 관측 버킷 정책이 이 이름의 역할만 객체에 접근하도록 막아 두었습니다.
- GitHub 저장소를 옮기면 저장소 ID가 바뀝니다. 그때는 `terraform.tfvars`에 적은 저장소 값을 다시 확인합니다.
