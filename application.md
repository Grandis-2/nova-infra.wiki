# application (서비스 정의)

`terraform/application/` 은 Terraform 스택이 아니라 서비스를 정의하는 폴더입니다. 폴더 하나가 서비스 하나이고, 그 안의 YAML 파일을 여러 스택이 함께 읽습니다. 새 서비스를 띄우거나 대수, 경로, 설정을 바꾸는 일은 대부분 이 폴더의 파일 하나를 고치는 PR 로 끝납니다.

코드는 [`terraform/application`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/application)과 이를 읽는 [`locals_services.tf`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/variables/locals_services.tf)에 있습니다.

| 파일 | 내용 | 읽는 곳 |
| --- | --- | --- |
| `service.yml` | 인프라 정의(크기, 포트, 배포 방식, 대수, ALB 경로, 호출 관계, 큐, 비밀) | ecr, iam, securitygroup, secretsmanager, ecs, scheduler |
| `application.yml` | 운영 Spring 설정(비밀과 주소는 빼고 적음) | ecs |
| `secrets.sops.yml` | 외부에서 받은 비밀을 sops 로 암호화한 파일 | secretsmanager, ecs |

## 서비스 목록

CPU 는 Fargate 단위(1024 = 1 vCPU)이고 메모리는 MiB 입니다.

| 서비스 | CPU / 메모리 | 배포 | 용량 | 대수 (min / max) | 외부 노출 |
| --- | --- | --- | --- | --- | --- |
| waitingroom | 2048 / 4096 | Blue/Green | Spot | 1 / 5 | ALB (대기열, 사전예약 접수) |
| preorder | 1024 / 2048 | Blue/Green | Spot | 1 / 5 | ALB |
| catalog | 1024 / 2048 | Blue/Green | Spot | 2 / 4 | ALB |
| order | 1024 / 2048 | Blue/Green | Spot | 1 / 4 | ALB |
| member | 1024 / 2048 | Blue/Green | Spot | 1 / 3 | ALB |
| payment | 1024 / 2048 | 롤링 | Spot | 1 / 3 | 내부 전용 (order 가 호출) |
| worker | 1024 / 2048 | 롤링 | Spot | 1 / 4 | 내부 전용 (큐 소비) |
| mock | 1024 / 2048 | 롤링 | 온디맨드 | 1 / 5 | ALB `/external*` |
| batch-reconciliation | 512 / 1024 | singleton | 온디맨드 | 1 / 1 | 없음 |
| batch-imagecleanup | 512 / 1024 | 서비스 없음 | Spot | 하루 1회 | 없음 |

DB 를 쓰는 서비스는 mock 을 빼면 모두 `shop` 스키마를 씁니다. mock 은 `external_mock` 을 씁니다. Redis 는 배치 두 개와 worker 를 뺀 모든 서비스가 `main` 클러스터 하나를 함께 씁니다.

ALB 규칙은 우선순위 숫자가 작을수록 먼저 확인합니다. waitingroom 의 `POST /api/v1/preorders` 규칙이 preorder 규칙보다 앞에 있으므로, 같은 경로라도 접수 요청만 대기열을 거치고 조회 요청은 preorder 로 바로 갑니다.

## 설계 결정

### 서비스 정의는 Terraform 밖의 YAML 에 둡니다

서비스를 고치는 사람은 대개 백엔드 개발자입니다. HCL 과 스택 구조를 몰라도 폴더 하나만 보면 되도록 YAML 로 분리했습니다. 서비스 하나를 추가하면 ECR 저장소, 태스크 역할, 보안 그룹, 비밀, ECS 서비스가 여러 스택에서 함께 생깁니다. 이것을 스택마다 따로 적으면 서비스 이름과 포트가 스택끼리 어긋나기 쉽습니다. `locals_services.tf` 를 각 스택 폴더에 심볼릭 링크로 넣어, 모든 스택이 같은 파일로 서비스 목록을 읽게 했습니다.

YAML 은 타입 검사를 받지 않는다는 약점이 있습니다. 그래서 `locals_services.tf` 가 plan 첫머리에서 형식을 직접 검사합니다. 모르는 필드나 오타가 있는 불리언 값, 다른 서비스와 겹치는 ALB 우선순위, 존재하지 않는 서비스를 가리키는 `calls` 같은 오류가 있으면 plan 이 멈추고, 오류 문장에 해당 폴더 이름이 함께 찍힙니다. 숫자로만 된 커밋 해시를 따옴표 없이 쓰면 YAML 이 숫자로 읽어 앞자리 0이 사라지므로, `image_tag` 는 따옴표로 감싸야 통과합니다.

### application.yml 에는 인프라가 아는 값을 적지 않습니다

`application.yml` 은 be 저장소의 예시 설정을 운영 값으로 고친 파일입니다. 서비스 이름과 포트, DB 주소, Redis 주소, 다른 서비스의 주소는 ecs 스택이 채워 넣으므로 적지 않습니다. 적더라도 인프라가 넣은 값이 적용됩니다. 덕분에 DB 를 옮기거나 서비스 포트를 바꿔도 YAML 여러 곳을 고칠 일이 없습니다.

비밀은 `${WAITING_TOKEN_SECRET}` 같은 자리표시로만 씁니다. 비밀처럼 보이는 키에 실제 값이 들어 있으면 plan 이 멈춥니다. 자세한 동작은 [ECS](aws-ecs) 페이지에 있습니다.

### 비밀은 만들 수 있는 것과 받아 오는 것으로 나눕니다

JWT 서명 키나 관리자 비밀번호 해시, 서비스끼리 나눠 쓰는 토큰처럼 만들어 낼 수 있는 값은 `generated_secrets` 에 적고 Terraform 이 생성합니다. 사람이 값을 다룰 일이 없습니다. waitingroom 과 preorder 는 같은 공유 토큰을 적어서 같은 서명 키를 읽습니다.

카카오나 토스처럼 바깥에서 받은 값은 평문 파일 `secret.yml` 에 적은 뒤 `scripts/app-secrets.sh` 로 암호화하고, 암호화한 `secrets.sops.yml` 만 커밋합니다. 평문 파일은 `.gitignore` 에 들어 있습니다. sops 는 값만 암호화하고 키 이름은 평문으로 두므로, ecs 스택은 복호화하지 않고도 키 이름을 환경변수 이름으로 써서 태스크 정의에 비밀 참조를 만듭니다. 값은 [Secrets Manager](aws-secretsmanager) 스택이 적용할 때 풀어서 넣습니다.

### 두 배치는 서로 다른 방식으로 실행합니다

batch-reconciliation 은 정합성 검사를 맡고, 상시 실행되는 서비스입니다. 관리자가 요청한 검사를 5초마다 가져가야 하므로 단발 태스크로는 처리할 수 없습니다. HTTP 요청은 받지 않고, 정기 검사는 앱 안의 스케줄러가 매일 03:00 에 실행합니다. 같은 검사가 동시에 두 번 돌지 않도록, 배포할 때 옛 태스크를 먼저 내리는 `singleton` 방식을 씁니다.

batch-imagecleanup 은 쓰지 않는 사진을 지우는 단발 태스크입니다. `schedule` 이 있으면 ecs 스택은 서비스 없이 태스크 정의만 만들고, [Scheduler](aws-scheduler) 스택이 매일 05:00 에 태스크를 띄웁니다. 일을 마치면 종료하므로 실행되는 동안에만 요금이 붙습니다. 지금은 `dry-run` 으로 설정되어 있어서 지울 대상을 세어 로그만 남깁니다.

### 크기와 대수를 정한 이유는 service.yml 주석에 남깁니다

waitingroom 은 첫 몰림을 한 대가 받아 내야 합니다. 기동 직후의 JIT 예열이 CPU 의 절반을 쓰기 때문에 태스크를 2 vCPU 로 키워 그 비용을 한 번만 치르게 했습니다. catalog 는 한 대로 운영할 때 20초짜리 몰림에 CPU 가 막혀 상세 조회까지 초 단위로 느려졌고, Spot 이 회수되면 서비스가 비었습니다. 그래서 최소 대수를 2로 정했습니다.

worker 는 정상 종료에 최악의 경우 35초쯤 걸립니다. 기본 종료 대기 시간 30초로는 처리 중에 강제 종료되어 그 메시지가 가시성 시간만큼 늦어지므로, `stop_timeout` 을 60초로 늘렸습니다. mock 은 판정 부하를 받는 대상이라 온디맨드로 띄웁니다. worker 설정의 `mock-max-instances` 는 mock 의 최대 대수와 같게 맞추고, worker 는 그 범위 안에서 동시 요청 수를 스스로 조절합니다.

### 되돌리기는 image_tag 하나로 합니다

`image_tag` 의 기본값은 `latest` 입니다. 되돌릴 때는 커밋 해시 앞 여섯 자리 이상이나 버전 태그를 적습니다. ecs 스택이 ECR 에서 그 이미지를 찾아 다이제스트로 고정하고, [ECR](aws-ecr) 수명 주기 정책은 고정된 이미지를 지우지 않습니다. 고정해 둔 동안에는 release 가 `latest` 를 옮겨도 이 서비스는 바뀌지 않습니다.

## 다른 스택과의 관계

이 폴더에는 상태가 없습니다. [ECR](aws-ecr), [IAM](aws-iam), [보안 그룹](aws-securitygroup), [Secrets Manager](aws-secretsmanager), [ECS](aws-ecs), [Scheduler](aws-scheduler) 스택이 `locals_services.tf` 를 거쳐 필요한 필드를 읽습니다. ECS 스택은 거의 모든 필드와 `application.yml` 을 읽고, Scheduler 스택은 `schedule` 만 읽습니다.

[RDS](aws-rds) 스택은 이 폴더를 읽지 않습니다. 서비스별 DB 계정 비밀 목록은 RDS 스택 안에 따로 적혀 있습니다.

## 운영할 때 주의할 점

- 새 서비스는 이미지가 아직 없으면 `deploy: false` 로 먼저 올립니다. ECR 저장소와 역할, 보안 그룹만 생기고 ECS 서비스는 뜨지 않습니다. be 가 이미지를 올린 뒤 `deploy: true` 로 바꿉니다. DB 를 쓴다면 RDS 스택의 계정 비밀 목록에도 그 서비스가 있어야 합니다.
- `routes` 개수나 `deployment` 를 바꾸면 ECS 서비스가 다시 만들어지면서 잠깐 멈춥니다. 규칙 하나에는 경로와 메서드를 합쳐 네 개까지 넣을 수 있습니다.
- `scaling.max` 나 Hikari 풀을 키우면 ecs 스택의 DB 연결 예산 검사에 걸릴 수 있습니다. 그때는 RDS 의 `max_connections` 를 먼저 올립니다.
- 외부 비밀을 바꾼 뒤에는 secretsmanager 스택을 적용하고 서비스를 다시 배포해야 반영됩니다. 태스크는 기동할 때만 비밀을 읽습니다.
- preorder 의 회차 증설을 끌 때는 회차 구간 밖에서 끕니다. 앱이 마지막에 올려 둔 최소 대수가 그대로 남으므로, 끈 뒤 두 서비스의 최소 대수를 `service.yml` 값으로 직접 맞춥니다.
