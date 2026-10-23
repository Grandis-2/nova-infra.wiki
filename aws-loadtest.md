# 부하 시험 (loadtest)

부하 시험 도구 [Grandis-2/nova-loadtest](https://github.com/Grandis-2/nova-loadtest)가 돌 자리를 만드는 스택이다. 경로는 [`terraform/aws/loadtest/nova_apnortheast2`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/loadtest/nova_apnortheast2)이다. k6 를 ECS Fargate 에 여러 대 띄워 운영과 같은 경로(CloudFront → WAF → ALB)로 부하를 보내고, k6 지표는 운영과 같은 Mimir 에 쌓아 서비스 지표와 나란히 본다. 시나리오, 판정, 워크플로는 nova-loadtest 저장소가 맡고, 이 스택은 AWS 리소스만 만든다.

## 한눈에 보기

| 리소스 | 값 |
|---|---|
| ECS 클러스터 | `nova-prod-loadtest`, FARGATE 만(Spot 없음), Container Insights 켬, 서비스 없음 |
| 작업 정의 | `controller` 0.25 vCPU / 512 MiB, `k6` 4 vCPU / 8 GiB, `token-minter` 0.5 vCPU / 1 GiB. 모두 X86_64, `:latest` 이미지 |
| k6 컨테이너 | `stopTimeout` 120초, `nofile` 65536, OTel 출력 `http/protobuf` |
| ECR | `nova/loadtest-k6`, `nova/loadtest-controller`, `nova/loadtest-token-minter`. 15개 보관, 태그 없는 것 3일 |
| S3 버킷 | `nova-prod-loadtest-<계정>`. `tokens/` 1일, `results/` 180일, 버전 관리 없음 |
| 로그 그룹 | `/ecs/nova-prod-loadtest`, 7일 |
| SG | k6, controller, minter 셋. 모두 인바운드 없음 |
| IAM | GitHub OIDC 역할 2(run, build), 태스크 역할 3, 실행 역할 2 |
| SSM 파라미터 | `/nova-prod/loadtest/run-task`, `/nova-prod/loadtest/observability` |
| 적용 층 | `execution_order_group` 7 |

## 시험 한 번의 흐름

```mermaid
flowchart TB
  GH[GitHub Actions<br/>environment loadtest 승인] -->|RunTask| C[컨트롤러<br/>app 서브넷]
  C -->|RunTask| M[토큰 발급기<br/>app 서브넷]
  M -->|tokens/| S3[(S3)]
  C -->|RunTask × N| K[k6<br/>public 서브넷 · 공인 IP]
  S3 -->|토큰 읽기| K
  K -->|443| API[CloudFront → WAF → ALB]
  K -->|OTLP HTTP 4318<br/>otel-ingest| G[OTel 게이트웨이] --> Mimir[(Mimir)]
  C -->|9009 조회<br/>obs 태스크 IP| Mimir
  K -->|k6-i.json| R[(S3 results/)]
  C -->|plan · summary| R
```

평소에는 태스크가 한 대도 없다. 시험을 돌리면 nova-loadtest 의 `loadtest-<시나리오>` 워크플로가 SSM 파라미터 두 개를 읽어 컨트롤러를 RunTask 로 띄운다. 컨트롤러가 토큰 발급기와 k6 N 대를 띄우고, 정해 둔 시작 시각에 k6 가 함께 부하를 보낸다. 컨트롤러는 시험 중 1분마다 Mimir 를 조회해 진행 값을 남기고, 끝나면 태스크별 k6 요약을 모아 판정한다.

## 설계 결정

### 시험 리소스를 스택 하나에 모은다

이 저장소는 리소스 종류별 스택(ecr, s3, iam, ecs …)이 원칙인데 이 스택만 예외다. 시험 리소스를 종류별 스택에 흩으면 운영 리소스와 섞여 구분하기 어렵고, 시험 쪽만 고쳐도 운영 스택이 plan 된다. 한 스택에 두면 한 번에 적용하고 다 쓰면 한 번에 걷어낼 수 있다. 파일은 안에서 종류별(`ecr.tf`, `s3.tf`, `iam.tf` …)로 나눴다.

기존 리소스를 고쳐야 하는 것은 원래 주인 스택에 남겼다.

| 바꾸는 것 | 있는 곳 |
|---|---|
| 부하 시험 헤더 비밀 `nova-prod/ops/loadtest/header` | [secretsmanager](aws-secretsmanager) |
| 그 헤더를 보낸 요청의 WAF 요청 제한 예외 | [edge](aws-edge) |
| 게이트웨이의 k6 지표 거르기 | [LGTM](monitoring-lgtm) |
| 엣지 로그에서 시험 요청 줄 버리기 | [edge-logs 함수](functions-edge-logs) |

게이트웨이, obs, VPC 엔드포인트 SG 에 들어오는 규칙은 예외로 이 스택이 더한다. 규칙을 별도 리소스(`aws_vpc_security_group_ingress_rule`)로 만들기 때문에 SG 를 가진 스택과 다투지 않고, 이 스택을 지우면 규칙도 같이 사라진다.

### k6 만 public 서브넷에 공인 IP 로

NAT 가 t4g.micro 라 k6 의 부하와 이미지 내려받기가 NAT 를 지나면 서비스보다 NAT 가 먼저 막힌다. 그래서 k6 만 public 서브넷에서 공인 IP 로 나간다. 컨트롤러와 발급기는 오가는 양이 적어 app 서브넷과 NAT 로 충분하다. 이 배치는 SSM `run-task` 파라미터의 `subnets`, `assignPublicIp` 로 워크플로에 넘어간다.

공인 IP 몇 개에서 초당 수백, 수천 건을 보내면 WAF 의 IP 당 5분 3,000회 제한에 바로 걸린다. 그래서 비밀 헤더(`x-nova-loadtest`)를 보낸 요청만 요청 제한 규칙(ApiRateLimit, QueueRateLimit)을 건너뛰게 했다. 관리형 규칙, 본문 상한, 패턴 규칙은 그대로 적용된다. User-Agent 로 예외를 걸지 않은 이유는 누구나 흉내 낼 수 있어서다.

### 지표는 게이트웨이를 거쳐 운영 Mimir 로

k6 는 OTel 출력으로 `otel-ingest.<네임스페이스>:4318` 에 지표를 보낸다. 엣지 로그 Lambda 와 같은 길이다. RunTask 로 띄운 태스크는 Service Connect 를 쓸 수 없어 Cloud Map 이름으로 붙는다. k6 의 기본 프로토콜은 gRPC(4317)인데 SG 가 4318 만 열어서 `K6_OTEL_EXPORTER_PROTOCOL=http/protobuf` 로 고정한다. 수집 주소 자체는 컨트롤러가 RunTask 때 넣는다.

시험 지표를 따로 저장하지 않고 운영 Mimir 에 넣은 것은 같은 시각의 서비스 지표와 한 쿼리로 비교하려는 것이다. 대가는 시계열 한도(테넌트 15만)를 운영과 나눠 쓴다는 점이다. 이를 세 겹으로 막는다.

- nova-loadtest 계획 단계가 시험 하나의 예상 시계열이 2만 개를 넘으면 실행하지 않는다.
- 게이트웨이의 `filter/k6` 가 판정에 쓰지 않는 k6 내장 지표(Trend 6개, `iteration_duration` 등)를 버리고, `transform/k6` 가 속성을 정해 둔 10개로 줄인다. 스크립트가 `tags.name` 을 빠뜨려 URL 이 그대로 들어오면 `(unnamed)` 하나로 모은다.
- k6 리소스 속성은 `service.namespace=loadtest` 다. `nova` 로 두면 운영 SLO 기록 규칙에 시험 지표가 섞인다.

### 컨트롤러는 obs 태스크 IP 로 Mimir 를 조회한다

Mimir 는 Cloud Map 에 등록되어 있지 않고, 등록하려면 obs 서비스를 다시 만들어야 한다. obs 를 건드리지 않으려고 컨트롤러가 관측 클러스터의 RUNNING 태스크를 ECS API 로 찾아 ENI 사설 IP 의 9009 포트로 직접 붙는다. 여럿이면 가장 늦게 시작한 것을 고른다. 클러스터, 서비스, 포트, 조회 경로는 SSM `observability` 파라미터에 있다.

9009 에는 인증 없는 Mimir 관리 API 도 함께 열려 있다. 그래서 obs SG 의 9009 인바운드는 컨트롤러 SG 하나에만 연다.

### 역할을 잘게 나눈 이유

서비스 공용 실행 역할은 쓰지 않는다. 그 역할은 서비스 비밀 전부(서명키, DB 비밀번호)를 읽을 수 있고, 시험 쪽이 앱 역할을 넘기기 시작하면 앱과 시험의 권한 경계가 흐려진다. 대신 실행 역할 둘을 따로 둔다.

| 실행 역할 | 쓰는 태스크 | 읽는 비밀 |
|---|---|---|
| `-execution` | 컨트롤러, k6 | 부하 시험 헤더 |
| `-minter-execution` | 토큰 발급기 | member JWT 서명키 |

GitHub 역할도 둘이다. 하나로 두면 main 조건으로 맡는 빌드 워크플로도 컨트롤러를 띄울 수 있어 승인 없이 운영에 부하를 보내는 길이 생긴다.

| 역할 | 신뢰 조건(OIDC `sub`) | 할 수 있는 것 |
|---|---|---|
| `-github-run` | `environment:loadtest` (승인자, main 만) | 컨트롤러 RunTask, 태스크 확인과 중지, 결과 읽기, 컨트롤러 로그 읽기, 남은 토큰 지우기 |
| `-github-build` | `ref:refs/heads/main` | 시험 ECR 셋에 push, 태스크 확인과 중지(`stop.yml`) |

OIDC `sub` 는 저장소 이름이 바뀌어도 그대로인 immutable subject 형식(`<owner>@<id>/<repo>@<id>`)으로 맞췄다. ECS 권한은 모두 `ecs:cluster` 조건으로 시험 클러스터에만 묶고, RunTask 는 작업 정의 패밀리로 좁혀 run 역할은 컨트롤러만, 컨트롤러는 k6 와 발급기만 띄울 수 있다. 세션은 1시간이라 긴 시험은 워크플로가 50분마다 OIDC 토큰을 다시 받아 세션을 바꾼다.

### 토큰 경로는 버킷 정책으로 한 번 더 막는다

`tokens/` 에는 서명된 시험 회원 토큰이 있다. IAM 허용만으로는 계정 안의 다른 역할도 넓은 S3 권한이 있으면 읽을 수 있으므로, 버킷 정책에서 작업마다 정한 역할이 아닌 모든 주체를 Deny 한다.

| 작업 | 허용되는 역할 |
|---|---|
| 읽기 | k6 |
| 쓰기 | 발급기 |
| 지우기 | 컨트롤러, github-run (컨트롤러가 죽었을 때 뒷정리) |

토큰은 시험이 끝나면 컨트롤러가 바로 지우고, 수명주기 1일이 못 지운 것을 치운다. 버전 관리를 켜면 지운 토큰이 이전 버전으로 남으므로 켜지 않았다. 결과(`results/`)는 180일 보관하므로 nova-loadtest 쪽에서 요약에 토큰이나 헤더가 들어가지 않게 한다.

k6 역할은 `results/*/k6-*.json` 에 쓰기만 할 수 있다. 시험 ID 와 태스크 번호는 실행할 때 정해져 IAM 으로 태스크 하나의 키까지 좁힐 수 없다. 다른 태스크의 요약을 덮어쓸 수 있는 것은 모든 태스크가 같은 이미지라 받아들였다.

### 발급기의 JWT 값은 member 설정을 그대로 읽는다

발급기가 토큰에 넣는 issuer, audience, `kid` 는 `terraform/application/member/application.yml` 의 `jwt` 블록을 `yamldecode` 해서 넣는다. `kid` 는 서명키에서 계산되는 값이 아니라 설정값이고, 검증하는 서비스는 `kid` 로 공개키를 고른다. 두 곳에 따로 적으면 어긋났을 때 모든 요청이 401 이 된다. 그래서 Atlantis 는 이 스택이 그 파일도 지켜보게 한다.

### `:latest` 이미지와 실행 파라미터

RunTask 는 이미지를 바꿀 수 없어 작업 정의는 `:latest` 를 가리킨다. 저장소는 `IMMUTABLE_WITH_EXCLUSION` 으로 커밋 해시 태그는 덮어쓸 수 없고 `latest` 만 옮길 수 있다. nova-loadtest 빌드는 시험이 돌고 있지 않을 때만 `latest` 를 옮기고, 결과에 이미지 다이제스트와 커밋을 남긴다.

nova-loadtest 는 공개 저장소라 클러스터 이름, 서브넷, SG ID 를 거기 적지 않는다. 이 스택이 SSM 파라미터 두 개에 JSON 으로 넣고, 워크플로가 읽어 컨트롤러에 넘긴다. 비밀이 아니므로 plan 에서 값이 보이게 `insecure_value` 로 둔다. 키 이름과 형식은 nova-loadtest 와 맞춘 약속이다.

### Spot 을 쓰지 않는다

시험 도중에 k6 태스크가 회수되면 그 시험 결과를 버려야 한다. 컨트롤러와 발급기는 작아 아낄 것도 없다. 그래서 FARGATE 만 쓴다. 대신 아래처럼 태스크가 떠 있는 시간을 줄여 비용을 막는다.

## 비용을 막는 장치

| 장치 | 내용 |
|---|---|
| 평소 0대 | 서비스가 없고 RunTask 로만 뜬다. Container Insights 도 태스크가 없으면 비용이 없다 |
| 태스크 대수 상한 | nova-loadtest `runner.max_tasks`(20). Fargate vCPU 할당량을 운영과 같이 쓰므로 운영 사용분을 뺀 값이다 |
| 시나리오별 상한 | 초당 요청, 지속 시간, VU 의 최댓값을 넘으면 계획 단계에서 실행하지 않는다 |
| 시간 상한 | k6 시나리오는 길이가 정해져 있어 컨트롤러가 죽어도 계획한 시간에 끝난다. 워크플로 실행 작업은 350분 제한이고, 뒷정리 단계가 남은 태스크를 멈춘다 |
| 한 번에 하나 | 모든 시나리오 워크플로가 같은 `concurrency` 그룹을 쓴다 |
| NAT 우회 | k6 트래픽이 t4g.micro NAT 를 지나지 않아 NAT 를 키우지 않아도 된다 |
| 보관 기간 | 로그 7일, 토큰 1일, 결과 180일, 이미지 15개 |

## 운영과 섞이지 않게 한 장치

- 클러스터, 역할, SG, 버킷, ECR 을 모두 시험 전용으로 두고 서비스 역할을 빌려 쓰지 않는다.
- 시험 요청은 User-Agent `nova-loadtest/<시험 ID>` 로 고정되어 있어 CloudFront, ALB, 서비스 로그에서 골라낼 수 있다. 엣지 로그 Lambda 는 이 줄을 Loki 로 보내지 않는다.
- k6 지표는 `service.namespace=loadtest` 로 운영 SLO 기록 규칙에서 빠지고, 데이터 포인트의 `test_id` 로 시험마다 거를 수 있다.
- WAF 예외는 요청 제한 두 개에만 걸려 있다.
- 시험 실행은 environment 승인을 거친 역할만 할 수 있다.

시험 상품, 시험 회원, 경보 사일런스처럼 데이터와 사람 쪽 장치는 nova-loadtest 의 runbook 이 맡는다.

## 결과 확인

- **실행 중**: GitHub Actions `run` 작업 로그에 컨트롤러 로그가 `[controller]` 로 옮겨진다. 1분마다 초당 요청, p95, p99, 실패율, 5xx, VU 가 한 줄씩 나온다. github-run 역할은 로그 그룹의 `controller/*` 스트림만 읽을 수 있다.
- **끝난 뒤**: 실행 요약과 Slack 알림, S3 `results/<시험 ID>/summary.json`(`summary.md`). 구간별 지연과 실패율, 진행 표, k6 태스크별 종료 코드와 요청 수가 들어 있다. 태스크별 k6 원본 요약은 같은 경로의 `k6-<i>.json` 이다.
- **Grafana**: Mimir 에서 k6 지표를 `test_id` 로 걸러 서비스 대시보드와 같은 시간대로 본다. 실행기 CPU 는 k6 지표에 없어서 이 클러스터의 Container Insights(작업 정의 패밀리별 CPU)로 본다. 80% 를 넘으면 실행기가 병목이라 그 결과는 쓰지 않는다.
- **멈추기**: nova-loadtest 의 `stop` 워크플로에 시험 ID 를 넣거나, 안 되면 콘솔에서 `startedBy` 가 시험 ID 인 태스크를 멈춘다.

## 다른 스택과의 연결

읽는 것

| 원격 상태 | 쓰는 값 |
|---|---|
| vpc | `vpc_id`, `public_subnet_ids`, `app_subnet_ids`, `vpce_security_group_id` |
| securitygroup | 게이트웨이 SG, obs SG (들어오는 규칙을 더한다) |
| secretsmanager | 부하 시험 헤더 ARN, `member/JWT_PRIVATEKEY` ARN |
| sqs | `preorder-register`, `preorder-cancel`, `preorder-events`, `order-events` ARN (컨트롤러가 정리 전에 큐가 비었는지 본다) |
| ecs | `observability_cluster_name`, `observability_cluster_arn` |
| monitoring/lgtm | `gateway_ingest_endpoint`, `obs_service_name` (이 스택만 읽어 공용 `remote_state_global` 에 넣지 않았다) |

GitHub OIDC 공급자는 계정에 이미 있는 것을 `data` 로 찾는다. 파일은 `terraform/application/member/application.yml` 을 직접 읽는다.

내보내는 것: `cluster_name`, `bucket`, `role_arns`(github-run, github-build ARN 은 nova-loadtest 저장소 변수에 넣는다), `repository_urls`, `run_parameters`.

## 운영 메모

- **층 7** 이라 lgtm 과 ecs 출력을 읽는다. lgtm 에서 게이트웨이를 끄면(`gateway_enabled = false`) 수집 주소가 비어 `observability` 파라미터의 precondition 이 plan 을 막는다.
- **헤더 값 교체**: secretsmanager 에서 `secret_versions["ops/loadtest-header"]` 를 올리고 secretsmanager → edge 순서로 적용한다. 그 사이에는 k6 가 옛 값을 보내 WAF 에 막히므로 시험을 하지 않는다.
- **member JWT 설정**을 바꾸면 이 스택도 plan 된다. 발급기 작업 정의의 환경 변수가 바뀐다.
- **작업 정의 플랫폼**은 X86_64 다. 바꾸면 nova-loadtest 빌드 플랫폼(`linux/amd64`)도 같이 바꾼다.
- **SSM 파라미터 키**를 바꾸면 nova-loadtest 워크플로와 컨트롤러도 같이 바꾼다.
- **걷어낼 때**: 이 스택을 destroy 하면 다른 스택 SG 에 더한 규칙도 함께 사라진다. ECR 은 `force_delete = false` 라 이미지를 먼저 지워야 하고, 버킷도 비워야 지워진다. 헤더 비밀, WAF 예외, 게이트웨이 필터, 엣지 로그 필터는 각 스택에서 따로 걷어낸다.
