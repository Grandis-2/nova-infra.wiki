# application (서비스 정의)

`terraform/application/` 은 Terraform 스택이 아니라 서비스 정의 폴더다. 폴더 하나가 서비스 하나이고, 안의 YAML 파일을 여러 스택이 함께 읽는다. 새 서비스를 띄우거나 대수 · 경로 · 설정을 바꾸는 일은 대부분 이 폴더의 파일 하나를 고치는 PR 로 끝난다.

## 한눈에 보기

| 파일 | 내용 | 읽는 곳 |
|---|---|---|
| `service.yml` | 인프라 정의: CPU · 메모리, 포트, 배포 방식, 대수, ALB 경로, 호출하는 서비스, DB · Redis · 큐, 비밀 | `terraform/variables/locals_services.tf` 를 거쳐 ecr · iam · securitygroup · secretsmanager · ecs · scheduler |
| `application.yml` | 운영 Spring 설정. 비밀과 주소는 빼고 적는다 | ecs 스택 `config.tf` → `SPRING_APPLICATION_JSON` |
| `secrets.sops.yml` | 외부에서 받은 비밀(카카오, 토스 키)의 sops 암호화본. 키 이름이 곧 환경변수 이름 | secretsmanager(값) · ecs(키 이름) |
| `secret.yml` | 위 파일의 평문 원본. `.gitignore` 로 커밋되지 않는다 | `scripts/app-secrets.sh` 만 |

폴더 이름이 서비스 키다. `_` 로 시작하는 폴더는 건너뛴다. 리소스 이름은 `nova-prod-<name>` 이고 `name` 을 비우면 폴더 이름을 쓴다.

코드: [application](https://github.com/Grandis-2/nova-infra/blob/main/terraform/application) · [locals_services.tf](https://github.com/Grandis-2/nova-infra/blob/main/terraform/variables/locals_services.tf)

## 서비스 표

값은 각 `service.yml` 에서 읽었다. CPU 는 Fargate 단위(1024 = 1 vCPU), 메모리는 MiB 다. 스케일 방식의 CPU 는 대상 추적 60% 와 순간 폭주 증설 70% 를 함께 뜻한다(자세한 내용은 [ECS](aws-ecs)).

| 서비스 | CPU / 메모리 | 포트 (앱 / 관리) | 배포 | 용량 | 대수 (desired / min / max) | 스케일 방식 | 노출 |
|---|---|---|---|---|---|---|---|
| waitingroom | 2048 / 4096 | 8085 / 9085 | Blue/Green | Spot | 1 / 1 / 5 | CPU, 분당 요청 3500, 앱이 min 조정 | ALB 10 `/api/v1/preorders/queue*` `/api/v1/admin/waitingroom*`, 11 `POST /api/v1/preorders` |
| preorder | 1024 / 2048 | 8083 / 9083 | Blue/Green | Spot | 1 / 1 / 5 | CPU, 분당 요청 1500, 앱이 min 조정 | ALB 30 `/api/v1/preorders*` `/api/v1/admin/preorders*` |
| catalog | 1024 / 2048 | 8082 / 9082 | Blue/Green | Spot | 2 / 2 / 4 | CPU, 분당 요청 1400 | ALB 50 상품 · 리뷰 · 카테고리, 51 홍보 · 배너 · 이미지 업로드 |
| order | 1024 / 2048 | 8084 / 9084 | Blue/Green | Spot | 1 / 1 / 4 | CPU | ALB 20 재고 · 드로우, 40 주문 · 장바구니 |
| member | 1024 / 2048 | 8080 / 9080 | Blue/Green | Spot | 1 / 1 / 3 | CPU | ALB 90 인증 · 내 정보 · 알림, 91 관리자 회원 · `/.well-known/*` |
| payment | 1024 / 2048 | 8085 / 9086 | Rolling | Spot | 1 / 1 / 3 | CPU | 내부만 (order 가 호출) |
| worker | 1024 / 2048 | 9087 (관리만) | Rolling | Spot | 1 / 1 / 4 | CPU, 큐 적체 50/태스크 | 내부만. mock 을 호출 |
| mock | 1024 / 2048 | 8081 / 9081 | Rolling | 온디맨드 | 1 / 1 / 5 | CPU | ALB 60 `/external*` (관리 경로는 프런트 Origin 만) |
| batch-reconciliation | 512 / 1024 | 없음 | singleton | 온디맨드 | 1 / 1 / 1 | 없음 | 없음 |
| batch-imagecleanup | 512 / 1024 | 없음 | 서비스 없음 | Spot | 하루 1회 1태스크 | 없음 | 없음 |

DB 는 mock 만 `external_mock` 이고 나머지 DB 를 쓰는 서비스는 모두 `shop` 이다. waitingroom 과 worker 는 DB 를 쓰지 않는다. Redis 는 batch 두 개와 worker 를 뺀 모두가 `main` 클러스터 하나를 같이 쓴다. ALB 우선순위는 숫자가 작을수록 먼저 맞춰 본다. waitingroom 의 11번(POST)이 preorder 의 30번보다 앞서므로, 같은 `/api/v1/preorders` 라도 접수만 대기열을 거치고 조회는 preorder 로 간다. order 의 20번(재고)도 catalog 의 50번(`/api/v1/admin/products*`)보다 앞에 둬서 재고 경로를 먼저 가져간다.

## service.yml 에서 리소스까지

```mermaid
flowchart LR
  Y["application/&lt;서비스&gt;/service.yml"] --> L["locals_services.tf<br/>형식 검사 · 기본값"]
  L --> ECR["ecr: 저장소"]
  L --> IAM["iam: 태스크 역할<br/>(큐 · 버킷 · scales 권한)"]
  L --> SG["securitygroup: 서비스 SG,<br/>calls 대로 인바운드"]
  L --> SM["secretsmanager: 생성 · 외부 비밀"]
  L --> ECS["ecs: _modules/service<br/>태스크 정의 · 서비스 · ALB · 스케일링"]
  L --> SCH["scheduler: schedule 이 있는 것만"]
  A["application.yml"] --> CFG["ecs config.tf<br/>SPRING_APPLICATION_JSON"]
  CFG --> ECS
```

`locals_services.tf` 는 각 스택 폴더에 심볼릭 링크로 들어가 있다. 스택마다 같은 파일을 읽으므로 서비스 목록이 스택끼리 어긋나지 않는다. ecs 스택에서는 `deploy: true` 인 서비스마다 `module "service"` 를 한 번씩 부르고, `schedule` 이 있으면 `create_service = false` 로 태스크 정의만 만든다.

## 설계 결정

### 서비스 정의를 Terraform 밖의 YAML 로 뺐다

서비스를 고치는 사람은 대개 백엔드 개발자다. HCL 과 스택 구조를 몰라도 폴더 하나만 보면 되게 했다. 서비스 하나를 추가하면 ECR 저장소, 태스크 역할, 보안 그룹, 비밀, ECS 서비스, ALB 규칙이 여러 스택에서 함께 생긴다. 이것을 스택마다 따로 적으면 서비스 이름과 포트가 스택끼리 쉽게 어긋난다.

대가는 YAML 이 타입 검사를 받지 않는다는 점이다. 그래서 `locals_services.tf` 가 plan 첫머리에서 직접 검사한다. 오류가 있으면 일부러 `tonumber("application/<서비스>/service.yml — <오류>")` 를 계산시켜 plan 을 멈추고, 오류 문장에 폴더 이름이 그대로 찍히게 했다. 검사하는 것은 이렇다.

- 모르는 필드, 숫자가 아닌 `cpu` · `memory` · `port`
- `image_tag` 형식. 숫자뿐인 커밋 해시를 따옴표 없이 쓰면 YAML 이 숫자로 읽어 앞자리 0 이 사라지므로 따옴표를 강제한다
- `deployment`, `jwt` 값, 불리언 필드에 문자열 `"true"` 나 오타가 들어간 경우
- `blue_green` 인데 `routes` 가 없음, `routes` 가 있는데 `health` 가 없음
- ALB 규칙 하나에 경로 + 메서드가 4개를 넘음, 다른 서비스와 우선순위가 겹침
- `stop_timeout` 이 2~120초 밖 (Fargate 상한 120초)
- `schedule` 을 쓰면서 포트나 `routes`, `deployment`, `scaling` 을 함께 씀
- `scaling.backlog` 모양이 틀림 (틀리면 적체 기반 증설이 조용히 빠진다)
- `requests_per_task` 를 `routes` 없는 서비스에 씀
- `calls` 가 없는 서비스나 포트 없는 서비스를 가리킴
- `scales` 대상이 없거나, 오토스케일링(max > min)이 없거나, ECS 서비스가 아님
- 비밀 키가 환경변수 이름 형식이 아니거나, `generated_secrets` 와 `secrets.sops.yml` 에 같은 키가 있음

### application.yml 은 인프라 값을 적지 않는다

`application.yml` 은 be 저장소의 `application.yml.example` 을 운영 값으로 고친 것이다. 공통 파일 없이 서비스마다 필요한 값을 다 적는다. 다만 아래 값은 인프라가 채우므로 적지 않는다. 적더라도 인프라 값이 이긴다.

- `spring.application.name`, `server.port`, `management.server.port`
- `spring.datasource.url`, `spring.data.redis.*`
- `jwt.jwk-set-uri`, `calls` 에 적은 속성, SQS 리전
- `uploads` · `upload_cleanup` 이면 `nova.upload.*`
- `scales` 가 있으면 `nova.scaling.cluster` · `region` · `<대상>.service` · `baseline` · `max`

주소와 포트를 인프라가 넣으니 DB 를 옮기거나 서비스 포트를 바꿔도 YAML 을 여러 군데 고칠 일이 없다. 비밀은 `${WAITING_TOKEN_SECRET}` 같은 자리표시로만 쓴다. 비밀처럼 보이는 키에 실제 값이 있거나 `localhost` 가 남아 있으면 plan 이 멈추거나 경고한다.

### 비밀은 두 갈래다

- **생성 비밀** (`generated_secrets`). JWT 서명 키(`rsa-2048`), 관리자 비밀번호 해시(`admin-bcrypt`), 공유 토큰(`shared/<이름>`)처럼 만들 수 있는 값은 Terraform 이 만든다. 사람이 값을 다루지 않는다. waitingroom 과 preorder 는 `shared/waiting-token` 을 같이 적어 같은 서명 키를 읽는다.
- **외부 비밀** (`secrets.sops.yml`). 카카오, 토스처럼 바깥에서 받은 값이다. `secret.yml` 에 평문으로 적고 `scripts/app-secrets.sh encrypt <서비스>` 로 암호화해 암호화본만 커밋한다. sops 는 값만 암호화하고 키는 평문으로 두므로, ecs 스택은 복호화 없이 키 이름(= 환경변수 이름)을 읽어 태스크 정의에 ARN 참조를 만든다. 값은 secretsmanager 스택이 apply 때 푼다.

어느 쪽이든 태스크 정의에는 `<시크릿 ARN>:<키>::` 참조만 남고 값은 남지 않는다. 자세한 내용은 [Secrets Manager](aws-secretsmanager).

### 배치 두 개는 띄우는 방식이 다르다

**batch-reconciliation (정합성 검사)** 은 상시 서비스다. 관리자의 실행 요청을 5초마다 가져가야 해서 단발 태스크로는 안 된다. HTTP 를 받지 않고(`web-application-type: none`) 앱 안의 `@Scheduled` 로 돈다. 정기 실행은 매일 03:00(Asia/Seoul, `nova.batch.reconciliation.cron`)이다. 기본값 04:00 은 order 의 재고 장부 대조와 겹쳐 앞당겼다. `deployment: singleton` 이라 배포 때 옛 태스크를 먼저 내려 같은 검사가 동시에 두 번 돌지 않는다. 회수되면 그날 검사가 실패로 끝나므로 `spot: false` 다. 대수가 1로 고정이라 오토스케일링 대신 CPU 85% 15분 경보가 걸린다.

**batch-imagecleanup (안 쓰는 사진 정리)** 은 단발 태스크다. `schedule: "cron(0 5 * * ? *)"` 이 있으면 ecs 스택은 서비스 없이 태스크 정의만 만들고, [Scheduler](aws-scheduler) 스택이 매일 05:00(Asia/Seoul)에 RunTask 로 한 번 띄운다. 일을 마치면 종료하므로 도는 동안만 요금이 붙는다. 지금은 `dry-run: true` 라 지울 대상을 세어 로그만 남긴다.

두 배치는 합치기 전 쓰던 DB 계정 `batch` 를 같이 쓴다(`db_account: batch`).

### 서비스마다 고른 값의 이유

`service.yml` 주석에 적힌 이유를 정리하면 이렇다.

- **waitingroom 2 vCPU.** 첫 몰림을 1대가 받는다. JIT 예열이 CPU 의 절반을 쓰는데, 태스크를 키워 그 비용을 한 번만 치르게 했다. Fargate 는 2 vCPU 에 메모리를 최소 4 GiB 요구한다.
- **catalog min 2.** 1대일 때 20초짜리 몰림에 CPU 가 막혀 같은 태스크의 상세 조회까지 초 단위로 늦었고, 전부 Spot 이라 회수되면 서비스가 비었다.
- **분당 요청 기준.** 부하 시험에서 잰 태스크 하나의 한계(catalog 약 2,000건에 CPU 100%, preorder 약 2,100건에 84%, waitingroom 약 6,000건에 100%)보다 낮게 잡았다. preorder 는 ALB 로 직접 오는 조회 · 폴링만 센다. 접수(POST)는 waitingroom 이 Service Connect 로 넘겨서 ALB 지표에 없고, CPU 경보가 맡는다.
- **mock 온디맨드, max 5.** 판정 부하(초당 500건)를 받는 대상이라 회수로 대수가 흔들리면 안 된다. worker 의 `mock-max-instances` 를 mock 의 max 와 같게 두고, worker 가 그 안에서 동시 요청 수를 스스로 맞춘다.
- **worker `stop_timeout: 60`.** 정상 종료가 최악 약 35초 걸린다(롱 폴링 5초 + 처리 20초 + 두 번째 큐 롱 폴링 5초 + 삭제). 기본 30초면 처리 중에 강제 종료돼 그 메시지가 가시성 시간(120초) 뒤로 밀린다.
- **preorder `scales`.** 회차 일정을 보고 오픈 15분 전부터 waitingroom 과 preorder 의 최소 대수를 올린다. 오픈 때 preorder 대수(`surge` 3)는 waitingroom 의 최대 입장 속도를 받을 수 있어야 하고, ecs 스택이 plan 에서 이것을 확인한다.

### 이미지 고정과 되돌리기

`image_tag` 는 기본이 `latest` 다. be release 가 새 이미지를 올리고 ECS 에 force-new-deployment 를 걸면 그대로 배포된다. 되돌릴 때는 커밋 해시 앞 6자리 이상이나 버전 태그(`0.0.N-rM`)를 적는다. ecs 스택이 ECR 에서 그 이미지를 찾아 다이제스트로 고정하고, [ECR](aws-ecr) 수명 주기 정책은 그 이미지를 지우지 않는다. 고정하는 동안에는 release 가 `latest` 를 옮겨도 이 서비스는 바뀌지 않는다.

## 다른 스택과의 연결

이 폴더는 상태가 없다. 아래 스택이 `locals_services.tf` 로 읽는다.

| 스택 | 쓰는 필드 |
|---|---|
| [ECR](aws-ecr) | 서비스 목록, `name`, `image_tag` (고정 이미지 보호) |
| [IAM](aws-iam) | `queues`, `uploads`, `upload_cleanup`, `scales`, 비밀 목록 (태스크 · 실행 역할 권한) |
| [보안 그룹](aws-securitygroup) | `port`, `calls`, `jwt`, `db`, `redis`, `profiling` |
| [Secrets Manager](aws-secretsmanager) | `generated_secrets`, `secrets.sops.yml` |
| [ECS](aws-ecs) | 거의 전부와 `application.yml` |
| [Scheduler](aws-scheduler) | `schedule` |

[RDS](aws-rds) 스택은 이 폴더를 읽지 않는다. 서비스별 DB 계정 비밀(`nova-prod/db/app/<계정>`)은 rds 스택 `secrets.tf` 의 목록에 직접 들어 있다.

## 운영 메모

- **새 서비스 추가.** 폴더를 만들고 `service.yml` 과 `application.yml` 을 쓴다. 이미지가 아직 없으면 `deploy: false` 로 먼저 올린다. ECR 저장소와 역할, 보안 그룹은 생기고 ECS 서비스는 뜨지 않는다. be 가 이미지를 푸시한 뒤 `deploy: true` 로 바꾼다. DB 를 쓰면 rds 스택의 계정 비밀 목록에도 그 계정이 있어야 한다.
- **`routes` 개수나 `deployment` 를 바꾸면** ECS 서비스가 다시 만들어져 잠깐 멈춘다. 경로는 기존 규칙에 넣는다. 규칙 하나에 경로 + 메서드 4개가 한도다.
- **`scaling.max` 나 Hikari 풀을 키우면** ecs 스택의 DB 연결 예산 검사에 걸릴 수 있다. 그때는 rds 의 `max_connections` 를 먼저 올린다.
- **preorder `nova.scaling.enabled` 를 끌 때**는 회차 구간 밖에서 끈다. 앱이 마지막에 넣은 최소 대수가 남고 Terraform 은 되돌리지 않는다. 끈 뒤에는 두 서비스의 최소 대수를 `service.yml` 의 min 으로 직접 맞춘다.
- **외부 비밀을 바꾸면** secretsmanager 를 apply 한 뒤 서비스를 다시 배포해야 반영된다. 태스크는 뜰 때 비밀을 읽는다.
- **포트.** payment 와 waitingroom 은 앱 포트가 둘 다 8085 다. 태스크마다 ENI 가 따로라 충돌하지 않지만, 관리 포트는 서비스 포트와 같게 두면 앱이 기동하지 않는다.
