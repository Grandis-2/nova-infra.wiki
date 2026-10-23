# ECS

앱이 도는 곳이다. `terraform/aws/ecs/nova_apnortheast2` 한 스택이 앱 클러스터와 관측 클러스터, 퍼블릭 ALB, Service Connect 네임스페이스, 서비스별 태스크 정의와 ECS 서비스, 오토스케일링, 마이그레이션 태스크까지 만든다. 서비스 목록은 이 스택에 없다. [application](application) 폴더의 `service.yml` 을 읽어 서비스마다 모듈 `terraform/aws/ecs/_modules/service` 를 한 번씩 부른다.

## 한눈에 보기

| 항목 | 값 |
|---|---|
| 앱 클러스터 | `nova-prod`. 용량 공급자 `FARGATE` · `FARGATE_SPOT`, 기본은 `FARGATE` |
| 관측 클러스터 | `nova-prod-observability`. obs 전용 EC2 용량 공급자 하나 (게이트웨이 · 브라우저 수집기는 Fargate) |
| 앱 서비스 | 9개 + Scheduler 가 띄우는 단발 태스크 정의 1개 (`batch-imagecleanup`) |
| 아키텍처 | `X86_64` (이미지 빌드 플랫폼에 맞춤) |
| Spot | `spot: false` 가 아니면 전부 Spot. 서비스마다 남기는 온디맨드 수 `spot_on_demand_base = 0` |
| ALB | 인터넷용 1개, HTTPS 443 (`ELBSecurityPolicy-TLS13-1-2-2021-06`), idle timeout 65초, 액세스 로그 켬, 삭제 방지 켬 |
| 기본 응답 | 어느 규칙에도 안 걸리면 404 JSON (`details.source = "edge"`) |
| 서비스 디스커버리 | Cloud Map private DNS `nova.local` + Service Connect |
| 로그 | 서비스마다 `/ecs/nova-prod-<서비스>`, 14일 보존 |
| Container Insights | `disabled` |
| obs 호스트 | ASG 1대 `t4g.large`(부하 시험 기간 값, 평소 `t4g.medium`), 데이터 EBS gp3 100 GiB |
| 마이그레이션 | Flyway 태스크 2개(`migration` · `mock-migration`), 512 CPU / 1024 MiB, Spot |

코드: [ecs 스택](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/ecs/nova_apnortheast2) · [서비스 모듈](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/ecs/_modules/service)

## 구성

```mermaid
flowchart LR
  CF[CloudFront] -->|X-Origin-Verify| ALB
  ALB -->|경로 규칙| WR[waitingroom]
  ALB --> PO[preorder]
  ALB --> CA[catalog]
  ALB --> OR[order]
  ALB --> ME[member]
  ALB --> MO[mock]
  WR -->|Service Connect| PO
  OR -->|Service Connect| PA[payment]
  WK[worker] -->|Service Connect| MO
  subgraph app[앱 클러스터 nova-prod]
    WR
    PO
    CA
    OR
    ME
    PA
    WK
    MO
    BR[batch-reconciliation]
  end
  subgraph obs[관측 클러스터 nova-prod-observability]
    GW[otel-gateway] --> OBS[obs EC2]
  end
  app -->|OTLP 4318| GW
```

payment 와 worker, batch-reconciliation 은 ALB 규칙이 없다. 바깥에서는 닿지 않고 다른 서비스가 Service Connect 로만 부른다.

## 서비스 모듈이 서비스 하나에 만드는 것

`_modules/service` 는 `service.yml` 하나를 받아 아래를 만든다. 무엇을 만들지는 필드가 있는지로 갈린다.

| 리소스 | 만드는 조건 |
|---|---|
| 로그 그룹 `/ecs/<이름>` | 항상 |
| 태스크 정의 (Fargate, awsvpc) | 항상 |
| ECS 서비스 | `schedule` 이 없을 때. 있으면 태스크 정의만 만들고 [Scheduler](aws-scheduler) 가 띄운다 |
| ALB 대상 그룹 · 리스너 규칙 | `routes` 가 있을 때. 규칙마다 대상 그룹 1개, Blue/Green 이면 2개 |
| 컨테이너 헬스체크 | `routes` 없이 `health` 만 있을 때 (worker) |
| 오토스케일링 대상 · 대상 추적 정책 | `scaling.max > min` |
| 순간 폭주 증설 정책과 경보 | 오토스케일링이 걸린 서비스 |
| 증설 한계 경보 `-at-max` | 오토스케일링이 걸린 서비스 |
| 고정 CPU 경보 `-cpu-high` | 늘릴 수단이 없는 서비스 (batch-reconciliation) |
| 5xx 경보 `-5xx` | ALB 대상 그룹이 있는 서비스. 1분에 50건 이상이고 요청의 2% 를 넘으면 울린다 (몇 건으로 튀지 않게 건수와 비율을 함께 본다) |

컨테이너는 하나뿐이다. 사이드카를 두지 않는다. 로그는 `awslogs` 드라이버로 CloudWatch Logs 에 바로 가고, 트레이스와 지표는 이미지 안의 OTel Java 에이전트가 직접 보낸다.

## 설계 결정

### 설정은 SPRING_APPLICATION_JSON 하나로 넣는다

이미지에는 운영 설정 파일이 없다. `config.tf` 가 `application/<서비스>/application.yml` 을 읽고, 인프라만 아는 값을 덧붙여 JSON 하나로 만든 뒤 `SPRING_APPLICATION_JSON` 환경변수로 넣는다. 인프라가 덧붙이는 값은 이렇다.

- `spring.datasource.url` (RDS 주소, `sslMode=REQUIRED`), Redis 호스트 · 포트 · TLS
- `calls` 에 적은 속성마다 상대 서비스 주소 `http://<서비스>.nova.local:<포트>`
- `jwt: verify` 면 member 의 JWKS 주소
- 업로드 버킷 · CDN 주소, SQS 리전, 회차 증설 대상(`nova.scaling.*`)
- `server.port`, `management.server.port`, 로그 형식 `logging.structured.format.console = ecs`

이렇게 고른 이유는 설정을 인프라와 같은 PR 에서 바꾸고, plan 에서 미리 검사하려는 것이다. 설정이 태스크 정의에 들어 있으니 값을 바꾸면 apply 가 새 리비전을 만들고 그대로 배포된다. 이미지를 다시 빌드할 필요가 없다.

계산값은 `"spring.datasource.url"` 처럼 점이 든 키로 최상위에 둔다. `jsonencode` 가 키를 사전순으로 쓰기 때문에 `spring` 블록 뒤에 `spring.…` 가 오고, Spring 은 같은 키면 뒤의 값을 쓴다. 그래서 yml 에 같은 값을 잘못 적어도 인프라 값이 이긴다.

대가는 태스크 정의에 설정 전체가 평문으로 남는다는 점이다. 그래서 비밀은 이 경로로 넣지 않는다. 비밀은 Secrets Manager ARN 을 `secrets` 로 넘겨(`<ARN>:<json 키>::`) 태스크 정의에 값이 남지 않게 한다. `application.yml` 에 `password` · `secret` · `private-key` 같은 키가 `${ENV}` 자리표시가 아닌 값을 가지면 plan 이 멈춘다. `SPRING_APPLICATION_JSON` 이 환경변수보다 우선하므로, 실제 값을 적으면 Secrets Manager 값을 덮어 버리기 때문이다.

### plan 에서 먼저 막는 것 (precondition)

배포한 뒤에야 드러나는 실수를 plan 단계로 당겨 왔다. `config.tf` 의 `terraform_data.config_check` 와 다른 리소스에 걸린 조건은 이렇다.

| 검사 | 막는 이유 |
|---|---|
| `deploy: true` 인데 `application.yml` 이 비었다 | 인프라 계산값만 받고 기동에 실패한다 |
| `application.yml` 에 비밀 값이 있다 | 위에 적은 덮어쓰기 문제 |
| `secrets.sops.yml` · `generated_secrets` 의 시크릿이 아직 없다 | secretsmanager 스택을 먼저 apply 해야 한다 |
| 비밀 키가 인프라 환경변수 이름과 겹친다 | 태스크 정의가 깨진다 |
| DB 연결 예산 | 아래 따로 적는다 |
| 입장 속도와 preorder 대수 | 아래 따로 적는다 |
| DB 주소가 비었다 | 모든 서비스가 재시작만 반복한다 |
| 고정한 `image_tag` 에 맞는 이미지가 정확히 1개가 아니다 | 없는 이미지로 배포되거나 엉뚱한 이미지를 고른다 |
| `profiling: true` 인데 OTel 에이전트가 꺼져 있다 | 프로파일 확장은 에이전트가 읽는다 |

`localhost` 가 남은 설정과 `deploy: false` 서비스를 부르는 설정은 `check` 블록으로 경고만 한다. 카카오 리다이렉트처럼 일부러 넣는 로컬 값이 있어서 plan 을 멈추지는 않는다.

**DB 연결 예산.** 서비스마다 `max(desired, min, max) × Hikari 풀 크기` 를 더하고, 배포 중 잠깐 두 배가 되는 것을 감안해 2를 곱한 뒤 사람 · 마이그레이션 몫으로 50 을 더한다. 이 값이 RDS `max_connections` 를 넘으면 plan 이 멈춘다. 지금 값은 (40 + 30 + 40 + 30 + 50 + 150 + 10 + 10) × 2 + 50 = 770 이고 한도는 1200 이다. 이 검사가 없으면 증설이 오히려 장애가 된다. 늘어난 태스크가 DB 에 붙지 못하기 때문이다.

**입장 속도와 preorder 대수.** preorder 의 `nova.scaling.enabled` 가 켜져 있으면 두 가지를 본다. 회차 오픈 때 preorder 대수(`surge`, 지금 3)가 ⌈waitingroom `max-global-credit`(150) ÷ 태스크당 초당 접수(100)⌉ = 2 이상이고 preorder `scaling.max`(5) 이하여야 한다. 평소에는 `scaling.min`(1) × 100 이 `global-credit`(50) 이상이어야 한다. 대기열이 내보내는 속도를 뒤의 접수 서비스가 받지 못하는 설정을 PR 단계에서 걸러 낸다.

### Spot 을 기본으로, 회수되면 안 되는 것만 온디맨드

`service.yml` 의 `spot` 은 기본이 `true` 이고, 스택 변수 `spot_on_demand_base` 가 0 이라 Spot 서비스는 태스크 전부가 `FARGATE_SPOT` 에 뜬다. 모듈은 `FARGATE` base N, weight 0 과 `FARGATE_SPOT` weight 1 을 함께 걸어 두므로, 이 값을 1 로 올리면 서비스마다 온디맨드 1대를 남기고 그 위로만 Spot 이 된다.

온디맨드로 띄우는 것은 둘이다.

- **mock**: 판정 부하 시험의 대상이다. 회수로 대수가 흔들리면 시험 결과가 흔들린다.
- **batch-reconciliation**: 회수되면 돌던 정합성 검사가 실패로 끝나고 그날은 다시 돌지 않는다.

나머지(사용자 요청을 받는 서비스까지)를 Spot 에 둔 것은 비용 때문이다. 대신 회수되면 그 서비스가 잠깐 비거나 대수가 준다. catalog 는 이 때문에 `min: 2` 로 두 대를 유지한다. worker 는 중단돼도 메시지가 큐에 남아 다시 처리되므로 Spot 에 잘 맞는다. 마이그레이션 태스크와 Scheduler 배치도 Spot 이다. 회수되면 release 가 배포를 멈추거나(마이그레이션), 그날 정리를 건너뛰고 다음 날 다시 돈다(배치).

서비스는 `availability_zone_rebalancing = ENABLED` 로 두 AZ 에 나눠 뜬다. singleton 은 끈다. 태스크가 1개라 나눌 것이 없고, AWS 가 최대 100% 배포와 함께 받지 않는다.

### 배포 방식은 서비스마다 고른다

`service.yml` 의 `deployment` 로 셋 중 하나를 고른다.

| 방식 | 쓰는 서비스 | 동작 |
|---|---|---|
| `blue_green` | waitingroom, preorder, catalog, order, member | ECS 자체 Blue/Green. 새 버전을 green 대상 그룹에 다 띄우고 헬스체크가 통과하면 리스너 규칙 가중치를 한 번에 옮긴다. 옛 버전은 5분(bake) 남겨 바로 되돌릴 수 있다 |
| `rolling` | payment, mock, worker | 새 태스크가 정상이 되는 만큼 옛 태스크를 내린다. 최소 100%, 최대 200% |
| `singleton` | batch-reconciliation | 옛 태스크를 먼저 내리고(최소 0%, 최대 100%) 새로 띄운다. 같은 작업이 동시에 두 번 돌지 않게 한다 |

ALB 로 사용자 트래픽을 받는 서비스는 대부분 Blue/Green 이다. 새 버전이 전부 뜨기 전에는 사용자가 섞인 버전을 보지 않고, bake 시간 동안은 규칙만 되돌리면 된다. CodeDeploy 를 쓰지 않고 ECS 의 `deployment_configuration.strategy = "BLUE_GREEN"` 을 쓴다. 별도 앱 · 배포 그룹 없이 서비스 리소스 하나로 끝난다.

Blue/Green 리스너 규칙은 처음에 blue 100 · green 0 가중치로 두 대상 그룹을 함께 건다. 배포 때 ECS 가 이 가중치를 바꾸므로 Terraform 은 `action` 을 무시한다. 서비스의 `load_balancer` 블록도 배포마다 primary 와 alternate 가 맞바뀌어서 무시한다. 그 대가로, 배포 방식이나 규칙 개수, 대상 그룹이 바뀌면 `terraform_data.lb_shape` 를 거쳐 서비스를 지우고 다시 만든다. 그동안 서비스가 잠깐 멈춘다. 드문 구조 변경이라 감수했다. 그래서 `service.yml` 주석들이 "경로는 기존 규칙 안에서 늘린다"고 적어 둔 것이다.

모든 방식에 배포 서킷 브레이커(`rollback = true`)를 켠다. 망가진 이미지가 재시작만 반복하며 배포가 끝나지 않는 상황을 막는다.

이미지는 `image_tag` 로 고른다. `latest` 면 `<저장소>:latest` 를 쓰고, be release 가 새 이미지를 올린 뒤 force-new-deployment 하면 그것으로 배포된다. 커밋 해시 앞자리나 버전 태그(`0.0.N-rM`)를 적으면 ECR 에서 그 이미지를 찾아 다이제스트로 고정한다. 되돌리기는 이 값 하나를 바꾸는 PR 이다. `task_definition` 을 무시하지 않으므로 설정과 이미지 태그는 Terraform 이 끝까지 관리한다.

### ALB 대상 그룹 헬스체크: 넣을 때는 빠르게, 뺄 때는 신중하게

대상 그룹은 `interval 5초 · timeout 4초 · healthy 2 · unhealthy 5` 이고 관리 포트의 `/actuator/health/readiness` 를 본다. 새로 등록된 태스크는 첫 검사 한 번만 통과하면 요청을 받으므로 간격을 ALB 최솟값으로 줄여 증설이 빨리 반영되게 했다. 반대로 빼는 것은 25초(5번) 연속 실패해야 한다. 부하가 몰리면 정상 태스크도 readiness 응답이 몇 초씩 늦는데, 이때 빨리 빼면 남은 태스크로 부하가 몰려 줄줄이 빠진다. readiness 는 DB · Redis 를 보지 않고 앱 상태만 본다. DB 장애로 태스크를 갈아 끼우지 않으려는 것이다. 등록 해제 지연은 30초다.

ALB 를 거치지 않는 worker 는 컨테이너 헬스체크를 쓴다. 이미지에 curl · wget 이 없어 bash 의 `/dev/tcp` 로 HTTP 요청을 직접 보내고 상태 코드 200 만 확인한다. 그래서 `health.path` 는 영문 · 숫자 · `/._-` 만 받는다.

### 원본 확인 헤더가 없으면 404

ALB 보안 그룹은 CloudFront IP 대역만 받지만, 그 대역은 모든 CloudFront 배포가 공유한다. 남의 배포를 거쳐서도 ALB 에 닿을 수 있다. 그래서 모든 서비스 규칙에 `X-Origin-Verify` 헤더 조건을 넣는다. 값은 이 스택의 `random_password`(40자)이고 [edge](aws-edge) 스택이 CloudFront 원본 요청에 붙인다. 헤더가 없으면 어느 규칙에도 걸리지 않아 기본 동작인 404 로 끝난다.

규칙 하나의 조건 값은 5개까지라 헤더 1개를 빼면 경로와 메서드는 합쳐 4개다. `service.yml` 검사가 이 한도를 지킨다. 기본 서비스를 두지 않고 404 로 끝내는 것도 의도다. 새 API 의 경로 누락이 다른 서비스의 401 · 404 로 숨지 않는다.

mock 의 관리 경로(`/external/config*` · `faults*` · `reset*`)에는 규칙을 두 개 더 둔다. 58번은 `Origin` 이 프런트 도메인일 때만 mock 으로 보내고, 59번은 나머지를 403 으로 막는다. `Origin` 은 흉내 낼 수 있는 헤더라 인증이 아니고, 실수로 부르는 것을 막는 장치다.

### 오토스케일링: 대상 추적 + 순간 폭주 증설 + 앱이 정하는 최소 대수

`scaling.max > min` 인 서비스에만 오토스케일링을 건다. 세 층으로 되어 있다.

**대상 추적 (평상시).** CPU 60%(`cpu_target`)를 목표로 한다. 큐를 소비하는 worker 는 큐 적체도 본다. 세 큐(`preorder-register` · `preorder-cancel` · `draw-register`)의 보이는 메시지 수를 더해 태스크 수로 나눈 값을 50 에 맞춘다. CPU 로는 밀린 일이 보이지 않기 때문이다. 태스크가 0이거나 지표가 비어도 나누는 수를 1 로 본다. 축소 쿨다운 300초, 확장 60초다. 요청 수 대상 추적(`ALBRequestCountPerTarget`)도 모듈에 있지만 쓰지 않는다. Blue/Green 은 배포마다 트래픽 받는 대상 그룹이 바뀌어 지표 대상을 고정할 수 없다.

**순간 폭주 증설 (`burst.tf`, 단계 조정).** 대상 추적의 경보는 AWS 가 "1분 지표 3번 연속"으로 정해 두어서, 몰리고 나서 증설이 시작되기까지 3분이 넘는다. 사전예약 오픈처럼 1~2분 안에 몰리는 트래픽에는 늦다. 그래서 따로 경보를 둔다.

| 종류 | 기준 | 대상 |
|---|---|---|
| cpu | CPU 70% 초과가 1분 지표 2번 연속 | 오토스케일링이 걸린 모든 서비스 |
| requests | 태스크당 분당 요청이 기준을 1번 넘음 | waitingroom 3500, preorder 1500, catalog 1400 |
| backlog | 태스크당 적체가 대상 추적 목표의 2배(100)를 1번 넘음 | worker |

CPU 를 2번 보는 이유는 새 태스크가 JVM 을 띄우는 1분 동안 CPU 가 치솟아서다. 한 번만 보면 증설이 다시 증설을 부른다. 요청 기준은 부하 시험에서 잰 태스크 하나의 한계(catalog 분당 약 2,000건, preorder 약 2,100건, waitingroom 약 6,000건)보다 낮게 잡았다. 요청 수는 blue · green 대상 그룹을 더해서 보므로 Blue/Green 서비스도 쓸 수 있다.

늘리는 폭은 지금 대수에 비례한다. 기준에서 기준의 2배(CPU 는 +20%p)까지는 +100%, 그 위면 +200%, 최소 1대다. 쿨다운은 60초다. 증설을 시작할 때 Slack(경보 토픽)에 알리고, 끝났다는 알림은 보내지 않는다. max 까지 늘렸는데 CPU 가 70% 를 넘는 상태가 3분 이어지면 `-at-max` 경보가 사람을 부른다. 태스크 수만 보면 Blue/Green 배포 중 두 묶음이 함께 떠서 상한에 닿은 것처럼 보이므로 CPU 를 같이 본다.

**앱이 정하는 최소 대수.** 사전예약은 오픈 시각을 미리 안다. preorder 앱이 회차 일정을 보고 오픈 15분 전부터 30분 뒤까지 waitingroom 과 preorder 의 최소 대수를 올린다. preorder `service.yml` 의 `scales: [waitingroom, preorder]` 가 이것을 켠다. Terraform 은 두 가지를 해 준다.

- iam 스택이 preorder 태스크 역할에 두 서비스의 `RegisterScalableTarget` 권한을 준다.
- ecs 스택이 대상 서비스 이름과 기본 대수(min), 최대 대수(max)를 `nova.scaling.<대상>.*` 로 넣는다. 앱 설정과 `service.yml` 값이 어긋나지 않게 한 곳에서 넣는다.

대상의 오토스케일링 대상은 `app_min` 이라는 별도 리소스로 만들고 `min_capacity` 를 `ignore_changes` 로 둔다. 처음 만들 때만 min 을 넣고, 앱이 올려 둔 값을 다음 apply 가 되돌리지 않는다. max 는 계속 Terraform 이 맞춘다. 리소스를 따로 둔 것은 `lifecycle` 이 조건식을 받지 않아서다.

반응형 증설만으로는 JVM 기동과 예열 시간만큼 늦는다. 일정을 아는 트래픽은 미리 늘려 두는 쪽을 골랐다. 대가는 최소 대수의 주인이 둘(Terraform 과 앱)이 된다는 점이다. 앱의 `nova.scaling.enabled` 를 끄면 앱이 마지막에 넣은 값이 남고 Terraform 은 되돌리지 않으므로, 회차 구간 밖에서 끄거나 끈 뒤 직접 맞춰야 한다.

**늘릴 수 없는 서비스.** batch-reconciliation 처럼 max ≤ min 인 서비스는 CPU 85% 초과가 15분 이어지면 바로 경보를 보낸다.

### 서비스끼리는 Service Connect 로 부른다

내부 호출은 ALB 를 거치지 않는다. 모든 서비스가 Service Connect 클라이언트로 참여하고, 포트가 있는 서비스는 `<서비스>.nova.local:<포트>` 별칭으로 자신을 내놓는다. 이 주소를 `calls` 를 통해 앱 설정에 넣는다.

Cloud Map 의 `service_registries`(DNS 등록)가 아니라 Service Connect 를 쓴 이유는 Blue/Green 배포가 `service_registries` 를 지원하지 않기 때문이다. 대가도 있다. 별칭은 태스크 안의 프록시가 풀어 주므로, Service Connect 를 켜지 않은 태스크(Scheduler 가 RunTask 로 띄우는 배치)는 이 주소를 쓸 수 없다.

네임스페이스는 앱 클러스터와 관측 클러스터가 같이 쓴다. Service Connect 는 같은 네임스페이스면 클러스터를 넘어 이어지므로, 앱은 `otel-gateway.nova.local` 로 관측 클러스터의 게이트웨이에 닿는다. 내부 호출로 생긴 5xx 는 ALB 를 지나지 않아 서비스별 5xx 경보에 잡히지 않는다. 그것은 Grafana SLO 경보와 서비스 대시보드로 본다.

### OTel 에이전트는 환경변수 하나로 켠다

에이전트 jar 은 be 이미지의 `/otel/javaagent.jar` 에 들어 있다. 이 스택은 `JDK_JAVA_OPTIONS=-javaagent:/otel/javaagent.jar` 와 `OTEL_*` 변수만 넣는다. 사이드카가 없으니 태스크당 컨테이너가 하나로 끝난다. `JAVA_TOOL_OPTIONS` 를 쓰지 않는 것은 이미지가 이 변수에 힙 옵션을 넣어 두었기 때문이다. 여기서 주면 그 옵션이 덮여 사라진다.

| 설정 | 값과 이유 |
|---|---|
| 대상 서비스 | `otel_services = ["*"]`, 배포하는 서비스 전부. 목록에서 빼고 apply 하면 이미지 재빌드 없이 꺼진다 |
| 받는 곳 | `http://otel-gateway.nova.local:4318`, `http/protobuf`. 프로토콜과 포트가 어긋나면 아무것도 도착하지 않는다 |
| 샘플링 | `parentbased_always_on`. 샘플링은 수집기의 tail sampling 이 한다. 앞에서 자르면 버려진 쪽의 오류 트레이스를 다시 찾을 수 없다 |
| SQS 전파 | 메시지 속성에 trace context 를 실어 큐 너머까지 트레이스를 잇는다 |
| 로그 속성 | MDC 는 `traceId` 만 넣는다. 회원 ID 는 넣지 않는다 |
| 요청 헤더 | `x-amz-cf-id`, `x-amzn-trace-id` 를 스팬 속성으로 남겨 엣지 접근 로그와 잇는다 |

`profiling: true` 인 서비스에는 Pyroscope 확장 변수를 더 넣는다. Fargate 가 perf_events 를 막아 CPU 프로파일은 `itimer` 로 받는다. 기동 시간은 에이전트를 켜면 약 17.5~20초, 끄면 약 8~9초다. ALB 헬스체크 유예 120초 안에 든다.

로그는 두 경로로 나간다. 컨테이너 표준 출력은 `awslogs` 로 CloudWatch Logs 에 가고(ECS JSON 형식이라 Logs Insights 로 바로 거른다), 에이전트는 같은 로그를 OTLP 로 Loki 에 보낸다.

### 관측 클러스터를 따로 둔다

obs(Loki · Tempo · Mimir · Grafana · Pyroscope)와 OTel 게이트웨이, 브라우저 수집기는 `nova-prod-observability` 클러스터에 있다. 클러스터는 요금이 없고 실행 격리는 클러스터와 상관없이 이미 되어 있다. 나눈 것은 권한과 일괄 작업의 범위다. 앱 배포 역할은 앱 클러스터 조건만 받아 관측 서비스에 닿지 않고, 앱 클러스터 전체를 멈추거나 다시 만들어도 관측은 남는다.

obs 만 EC2 에 둔다. WAL 과 TSDB, Grafana DB 가 재시작에도 남는 디스크에 있어야 하는데 Fargate 디스크는 태스크와 함께 사라진다. 이 스택이 만드는 것은 호스트 쪽이다.

- 데이터 EBS(gp3 100 GiB, `prevent_destroy`)는 인스턴스와 따로 산다. 부팅 스크립트가 볼륨을 붙이고 마운트한 뒤에야 클러스터에 들어간다. 붙이지 못하면 인스턴스를 꺼서 ASG 가 새로 띄우게 한다.
- ASG 는 1대로 고정이고 볼륨과 같은 AZ 의 서브넷 하나에 묶는다. 인스턴스가 죽으면 새로 띄우고 같은 볼륨을 다시 붙인다.
- 인스턴스는 ARM(t4g), `cpu_credits = "unlimited"`, IMDSv2 강제, awsvpc 태스크의 IMDS 접근은 막는다.
- 스냅샷과 백업은 두지 않는다. 잃는 것은 S3 로 아직 올라가지 않은 최근 데이터와 Grafana 에서 손으로 만든 것뿐이다.

obs 서비스와 태스크 정의 자체는 [LGTM 스택](monitoring-lgtm)이 만든다.

### 마이그레이션은 클러스터 안에서 돈다

RDS 는 VPC 안 db 서브넷에 있어 GitHub 러너에서는 닿지 않는다. 그래서 Flyway 태스크 정의를 이 스택에 두고, be release 가 배포 전에 RunTask 로 한 번 띄워 끝나기를 기다린다. 실패하면 배포하지 않는다. 서브넷과 보안 그룹, 용량 공급자는 태스크 정의에 담을 수 없어 SSM 파라미터 `/nova-prod/migration/run-task` 에 JSON 으로 적어 둔다. 비밀이 아니므로 plan 에서 보이게 `insecure_value` 로 둔다. mock 저장소도 같은 방식으로 `external_mock` 스키마를 올린다.

`redgate/flyway` 이미지의 드라이버는 MariaDB 2.7 이라 Connector/J 의 `sslMode` 를 모른다. 그래서 같은 뜻의 `useSsl=true&trustServerCertificate=true` 로 옮겨 넣는다.

### Container Insights 는 끈다

태스크 수와 CPU, 메모리는 무료 AWS/ECS 지표로 본다. 배포 실패나 태스크 기동 실패는 [CloudWatch 모니터링](monitoring-cloudwatch)의 ECS 이벤트 경보가 알린다. 켜면 사용자 지정 지표로 과금되는데 그만큼 얻는 것이 없다.

## 다른 스택과의 연결

읽는 것 (remote state)

| 스택 | 가져오는 값 |
|---|---|
| [VPC](aws-vpc) | VPC ID, 퍼블릭 · 앱 서브넷 |
| [보안 그룹](aws-securitygroup) | ALB · 서비스별 · 마이그레이션 · obs 인스턴스 보안 그룹 |
| [IAM](aws-iam) | 실행 역할, 서비스별 태스크 역할, Blue/Green 용 LB 역할, obs 인스턴스 프로파일 |
| [ECR](aws-ecr) | 저장소 URL · 이름 |
| [RDS](aws-rds) | DB 주소 · 포트, 서비스 계정 비밀, `max_connections` |
| [ElastiCache](aws-elasticache) | Redis 엔드포인트 · 포트 |
| [SQS](aws-sqs) | 큐 이름 |
| [S3](aws-s3) · [CDN](aws-cdn) | 로그 버킷, 업로드 버킷, 이미지 URL 접두사 |
| [Secrets Manager](aws-secretsmanager) | 앱 · 생성 · 공유 비밀 ARN |
| [ACM](aws-acm) | ALB 인증서 |

경보 토픽(`nova-prod-alerts`)은 remote state 로 읽지 않는다. 그 토픽을 만드는 monitoring/cloudwatch 스택이 ecs 출력을 읽기 때문에, 순환을 피하려고 클러스터 ARN 에서 파티션 · 리전 · 계정을 떼어 이름 규칙으로 ARN 을 만든다.

내보내는 것 (outputs)

| 읽는 스택 | 값 |
|---|---|
| [edge](aws-edge) | `alb_dns_name`, `origin_verify_header`(sensitive) |
| [Scheduler](aws-scheduler) | `cluster_arn`, `scheduled_task_definition_arns` |
| [CloudWatch 모니터링](monitoring-cloudwatch) | 클러스터, 서비스 이름, 대상 그룹 ARN 접미사, `batch_task_groups` |
| [LGTM](monitoring-lgtm) | 관측 클러스터, 네임스페이스, obs 용량 공급자 · 서브넷 · 마운트 경로 · 데이터 디렉터리, ALB |
| [부하 시험](aws-loadtest) | 관측 클러스터 |

## 운영 메모

- **apply 순서.** 위 표의 스택 출력을 모두 읽으므로 그 스택들이 먼저 apply 돼 있어야 한다. scheduler 와 monitoring, edge 는 ecs 뒤다. 시크릿이 없으면 `config_check` 가, DB 주소가 없으면 `db_ready` 가 원인을 알려 준다.
- **서비스가 다시 만들어지는 변경.** 배포 방식(롤링 ↔ Blue/Green)을 바꾸거나 `routes` 개수를 바꾸면 서비스를 지우고 다시 만든다. 잠깐 멈추므로 경로는 기존 규칙 안에서 늘린다.
- **원본 확인 헤더 교체.** `random_password.origin_verify` 의 `keepers.rotation` 을 올리고 이 스택을 apply 한 뒤 edge 와 monitoring/lgtm 을 apply 한다. 그 사이에는 CloudFront 가 옛 값을 보내 API 가 404 다. 이 값을 읽는 스택은 `sensitive()` 로 감싸야 공개 PR 의 plan 댓글에 찍히지 않는다.
- **OTel 게이트웨이 주소.** Service Connect 별칭은 태스크가 뜰 때 정해진다. 앱 태스크가 게이트웨이보다 먼저 떠 있었다면 앱을 다시 띄워야 전송이 시작된다.
- **obs 인스턴스 크기.** 키울 때는 이 스택을 먼저, 줄일 때는 monitoring/lgtm 을 먼저 apply 한다. 태스크 메모리가 인스턴스보다 크면 obs 가 뜨지 못한다. 지금 `t4g.large` 는 부하 시험 기간 값이고 평소는 `t4g.medium` 이다. AMI 는 `ignore_changes` 라 자동으로 바뀌지 않는다. 갱신하려면 `obs_ami_id` 를 넣거나 `-replace` 한다. 교체하는 동안 obs 가 잠깐 빈다.
- **ALB 삭제.** 삭제 방지가 켜져 있다. 스택을 지울 때만 `enable_deletion_protection = false` 로 먼저 apply 한다.
- **DB 연결 예산에 걸리면** rds 스택의 `max_connections` 를 먼저 올리고 ecs 를 apply 한다.
