# CloudWatch 경보

`terraform/aws/monitoring/cloudwatch/nova_apnortheast2` 는 AWS 관리형 지표로 거는 경보와 그 경보를 Slack 으로 보내는 길을 만든다. SNS 토픽 `nova-prod-alerts` 를 서울과 us-east-1 에 하나씩 두고, AWS Chatbot 이 두 토픽을 같은 Slack 채널로 보낸다. Grafana 경보([LGTM 스택](monitoring-lgtm))와 ECS 서비스 모듈의 경보도 이 서울 토픽에 싣기 때문에, 경보가 어디서 생기든 Slack 에서는 한 채널로 모인다.

## 한눈에 보기

| 항목 | 값 |
|---|---|
| SNS 토픽 | `nova-prod-alerts` (서울, us-east-1 각 1개) |
| Slack 연결 | AWS Chatbot 채널 설정 1개. API 는 us-west-2 로 부른다 |
| CloudWatch 대시보드 | `nova-prod` 1개 (ALB, ECS, SQS, Valkey, CloudFront, WAF) |
| 이벤트 규칙 | ECS 배포 실패 · 태스크 기동 실패 · 태스크 비정상 종료 · 배치 비정상 종료 |
| 추가 지표 구독 | CloudFront `api` · `images` 배포 (캐시 적중률 · 오리진 지연 · 오류 코드별 비율) |
| Container Insights | 쓰지 않는다. 태스크 수는 무료 지표 `AWS/ECS LiveTaskCount` 로 본다 |

### 경보 목록

| 분류 | 경보 | 기준 | 정의한 곳 |
|---|---|---|---|
| 사용자가 이미 아프다 | ALB 자체 5xx | `HTTPCode_ELB_5XX_Count` 5분 합 > 20 | 이 스택 |
| | 서비스 5xx | 1분에 50건 이상이면서 요청의 2% 초과, 2분 중 1번 | ECS 서비스 모듈 `<서비스>-5xx` |
| | 태스크 0개 | `LiveTaskCount` < 1 이 5분 연속, 지표 끊김도 장애로 | 이 스택 |
| | 비정상 대상 | 대상 그룹 `UnHealthyHostCount` > 0 이 3분 연속 | 이 스택 |
| | CloudFront 5xx 비율 | 5분 평균 > 5% 가 2번 연속 (`api` · `images`) | 이 스택 (us-east-1) |
| | 증설 한계 | 태스크가 max 에 닿았고 CPU 도 기준 초과인 상태가 3분 | ECS 서비스 모듈 `<서비스>-at-max` |
| | 늘릴 수 없는 서비스의 CPU | 85% 초과 15분 | ECS 서비스 모듈 `<서비스>-cpu-high` |
| 곧 아파진다 | Valkey 엔진 CPU | 평균 > 80% 15분 (노드마다) | 이 스택 |
| | Valkey 메모리 | > 80% 10분 | 이 스택 |
| | Valkey 축출 | `Evictions` > 0 한 번이라도 | 이 스택 |
| | RDS CPU · 메모리 · 스토리지 | CPU > 80% 15분, 여유 메모리 < 256 MiB 15분, 남은 스토리지 < 10 GiB | 이 스택 (`rds_instance_ids` 를 넣어야 생긴다) |
| | 큐 적체 | 가장 오래된 메시지 > 300초 10분 (큐별 예외 있음) | 이 스택 |
| 조용히 실패했다 | DLQ 적재 | 메시지 1건 이상 (Scheduler DLQ 포함) | 이 스택 |
| | 배치 비정상 종료 | ECS 이벤트: 종료 코드 0 · 143 이 아니거나 기동 실패 | 이 스택 (EventBridge) |
| | 배포 · 기동 실패, 태스크 죽음 | ECS 이벤트 | 이 스택 (EventBridge) |
| 공격 · 차단 | WAF 차단 급증 | 5분 차단 > 500 (전체), > 100 (`ApiRateLimit` · `QueueRateLimit`) | 이 스택 (us-east-1) |
| 트래픽이 없어도 | 인증서 만료 | 남은 날 ≤ 14일 (ALB · CloudFront, API · Grafana 인증서) | 이 스택 |
| 엣지 설정 어긋남 | ALB 자체 4xx 비율 | 5분 요청이 20건 이상일 때 비율 > 50% 가 15분 | 이 스택 |
| 관측 경로 | obs 태스크 0개, obs CPU 크레딧, 게이트웨이 0개, 브라우저 수집기 0개 | [LGTM 스택](monitoring-lgtm) 참고 | lgtm 스택 |

응답 시간과 가용성(SLO 소진 속도), JVM, MySQL 엔진 지표 같은 앱 쪽 경보는 Grafana 가 맡는다([LGTM 스택](monitoring-lgtm#경보)).

## 설계 결정

### 경보는 사람이 바로 조치할 것만 만든다

`main.tf` 머리말이 이 스택의 기준이다. 울려도 할 일이 없는 경보가 쌓이면 사람들이 채널을 무시하게 되고, 그러면 진짜 장애도 놓친다. 그래서 경보를 "사용자가 이미 아프다 / 곧 아파진다 / 조용히 실패했다 / 공격 · 차단 / 트래픽이 없어도 / 엣지 설정 어긋남" 으로 나누고, 각 칸에 사람이 움직여야 하는 신호만 둔다. CPU 높음 같은 일반 경보는 늘릴 수 없는 서비스에만 건다. 늘릴 수 있는 서비스는 오토스케일링이 먼저 대응하고, max 까지 다 늘린 뒤에야 증설 한계 경보가 울린다.

### ALB 5xx 는 둘로 나눈다

ALB 가 직접 만든 5xx(대상 없음, 대상 시간 초과, 연결 오류)는 이 스택의 `alb-5xx` 가 5분에 20건을 넘을 때 알린다. 앱이 낸 5xx 는 서비스마다 ECS 모듈의 `<서비스>-5xx` 가 본다. 앱 경보는 1분에 50건 이상이면서 그 서비스 요청의 2% 를 넘을 때만 울린다. 건수 조건이 없으면 요청이 적은 시간대에 몇 건만 실패해도 비율이 튀어 오른다. 1분 지표가 늦게 들어와 `FILL` 이 0 으로 채우는 경우가 있어서, 2분을 보고 그중 한 번만 넘어도 울리게 했다.

### 태스크 0개는 지표가 끊긴 것도 장애로 본다

트래픽이 없는 시간에 태스크가 모두 죽으면 5xx 경보는 울리지 않는다. 그래서 서비스마다 `LiveTaskCount < 1` 경보를 두고 `treat_missing_data = "breaching"` 으로 지표가 끊긴 것도 태스크가 없는 것으로 친다. 배포나 singleton 재시작 때 잠깐 0 이 되는 것은 5분 연속 조건으로 넘긴다.

Container Insights 를 켜면 "목표 대비 모자란 태스크" 같은 수치를 얻지만, 이 저장소는 두 클러스터 모두 꺼 두고(`container_insights = "disabled"`) 무료 지표만 쓴다. 대신 그런 상태를 만드는 사건을 EventBridge 로 직접 받는다(`ecs_events.tf`).

| 규칙 | 이벤트 | 거르는 것 |
|---|---|---|
| `ecs-deployment-failed` | `SERVICE_DEPLOYMENT_FAILED` (서킷 브레이커가 되돌림) | 앱 · 관측 클러스터 두 곳 |
| `ecs-task-start-failed` | `SERVICE_TASK_PLACEMENT_FAILURE` · `SERVICE_TASK_CONFIGURATION_FAILURE` | 앱 · 관측 클러스터 두 곳 |
| `ecs-task-died` | 태스크 STOPPED 중 `EssentialContainerExited` · `TaskFailedToStart` · ELB/컨테이너 헬스체크 실패 | 앱 클러스터의 서비스 태스크만. 배포 · 스케일 인 · Spot 회수로 내린 태스크와 배치는 뺀다 |
| `batch-task-failed` | 배치 태스크 STOPPED 중 종료 코드가 0 · 143 이 아니거나 `TaskFailedToStart` | ECS 출력 `batch_task_groups` 의 group 만 |

배치를 따로 보는 이유는 둘 다 겉으로 잘 드러나지 않아서다. 상시 배치(정합성 검사)는 ECS 가 곧바로 새로 띄우고, 단발 배치(사진 정리)는 다음 날까지 다시 돌지 않는다. 143(SIGTERM)은 배포나 Spot 회수 때 나오는 코드라 뺀다. EventBridge 에서 SNS 로 보내는 것은 무료다.

### 큐 적체 기준은 큐마다 다르다

기본 기준은 가장 오래된 메시지가 300초를 넘는 상태가 10분 이어질 때다. 그런데 일부 큐는 일부러 메시지를 늦게 다시 받는다. 이런 큐에 300초를 걸면 정상 동작에도 울린다.

| 큐 | 기준 | 이유 |
|---|---|---|
| `preorder-register` · `preorder-cancel` | 1,200초 | worker 가 한 세대(4번) 실패하면 약 12분(최대 14.4분) 뒤 다음 세대로 다시 보낸다 |
| `draw-register` | 7,200초 | 가시성 시간을 1분, 5분, 15분, 30분, 1시간으로 늘려 다시 받는다. 합치면 약 1시간 51분이다 |
| `admin-alert` | 345,600초 (4일) | 관리자 알림 소비자가 아직 없어 쌓이기만 한다. 보관 기간과 같게 두어 울리지 않게 했고, 소비자가 배포되면 이 줄을 지운다 |

큐 이름을 잘못 쓰면 그 큐는 조용히 기본값을 쓰게 된다. 그래서 `check "queue_age_overrides"` 가 SQS 스택에 없는 큐 이름이 들어 있으면 plan 에서 알린다.

DLQ 는 재시도를 모두 실패한 메시지가 모이는 곳이라 한 건만 쌓여도 알린다. 원인을 고친 뒤 redrive 하는 것이 조치다.

### Valkey 는 축출 한 건도 알린다

대기열 순번과 세션이 Valkey 에 있어서, 메모리가 차서 키가 밀려나면 대기 순번이 사라진다. 메모리 80% 경보로 미리 알리고, 실제 축출(`Evictions > 0`)은 한 번만 일어나도 알린다. 엔진 CPU 는 단일 스레드라 `EngineCPUUtilization` 80% 를 기준으로 삼는다. 노드 목록은 ElastiCache 스택이 내보낸 엔드포인트에서 복제 그룹 ID 를 뽑아 데이터 소스로 읽으므로, 노드를 늘리면 경보도 같이 늘어난다.

### 트래픽이 없어도 알아야 하는 엣지 문제

공개 URL 을 주기적으로 찔러 보는 합성 모니터링 대신 AWS 가 이미 내는 지표 두 개로 본다.

- **인증서 만료**: ACM 은 만료 60일 전부터 자동 갱신한다. 그러니 14일 남았다는 것은 DNS 검증 레코드 같은 것이 깨져서 갱신이 막혔다는 뜻이다. `DaysToExpiry` 가 일 단위 정수라 14일 당일도 울리게 `<=` 로 비교한다. 만료되면 ACM 이 지표를 더 내지 않으므로 결측은 `ignore` 로 상태를 유지한다. ALB 인증서는 서울, CloudFront 인증서는 us-east-1 에 지표가 있어 경보도 나눠 만든다.
- **ALB 자체 4xx 비율**: 원본 확인 헤더나 리스너 규칙이 어긋나면 모든 요청이 ALB 기본 404 로 끝난다. 5xx 가 아니라서 다른 경보는 조용하다. `RequestCount` 는 대상을 고른 요청만 세기 때문에 전체를 `RequestCount + HTTPCode_ELB_4XX_Count` 로 계산하고, 5분에 20건이 안 되면 비율을 0 으로 본다. 스캐너 몇 건으로 비율이 튀지 않게 하려는 것이다. 15분 연속일 때만 울린다. 평소에도 스캐너의 없는 경로(404)와 목업 관리 경로 차단(403)이 섞여서, 기준 50% 는 일주일 지켜본 뒤 다시 정하기로 한 값이다.

### CloudFront 와 WAF 경보는 us-east-1 에 둔다

CloudFront 와 글로벌 WAF 지표는 us-east-1 에만 있다. CloudWatch 경보는 지표가 있는 리전에 만들어야 하고, 경보가 보낼 SNS 토픽도 같은 리전에 있어야 한다. 그래서 us-east-1 에 같은 이름의 토픽을 하나 더 두고, Chatbot 이 두 토픽을 모두 구독한다.

CloudFront 5xx 비율 경보는 ALB 경보가 못 보는 것, 예를 들어 CloudFront 가 원본에 연결하지 못한 경우를 잡는다. WAF 경보는 공격이나 스크립트 요청을 알리는 동시에, 정상 사용자가 막히는 오탐을 알아채는 용도로도 쓴다. 요청 수 제한 규칙(`ApiRateLimit`, 대기열 전용 `QueueRateLimit`)은 전체 차단(500)보다 낮은 100 을 기준으로 따로 본다.

CloudFront 추가 지표(캐시 적중률, 오리진 지연, 401, 403, 404, 502, 503, 504 비율)는 배포마다 월 요금이 붙는다. 그래서 `cloudfront_additional_metrics` 로 고른 배포(`api`, `images`)에만 켠다. 이 값은 `validation` 으로 두 키만 받는다. 키를 잘못 쓰면 for_each 에서 빠지고, plan 이 구독을 지우려 들기 때문이다.

### Slack 연결은 Chatbot 으로 하고, 메시지는 사용자 정의 형식으로 바꾼다

경보는 SNS 토픽에 모으고 AWS Chatbot 이 Slack 채널로 보낸다. 몇 가지 제약이 있다.

- Chatbot 의 Slack 워크스페이스 연결(OAuth)은 Terraform 으로 할 수 없다. 콘솔에서 한 번 연결하고 `terraform.tfvars` 에 워크스페이스 ID 와 채널 ID 를 넣는다. 둘 중 하나라도 비면 `check "alerts_destination"` 이 "경보가 아무 곳에도 가지 않는다" 고 경고한다.
- Chatbot API 는 서울 리전에 없어서 us-west-2 provider 로 부른다. 설정 자체는 글로벌이다.
- Chatbot 역할과 채널 가드레일은 모두 `CloudWatchReadOnlyAccess` 다. Slack 에서 경보 그래프를 그리는 데 필요한 만큼만 준다.
- Chatbot 은 CloudWatch 경보 메시지는 알아서 그려 주지만, ECS 이벤트 원문은 그리지 못한다. 그래서 EventBridge 대상마다 `input_transformer` 로 `{"version":"1.0","source":"custom","content":{...}}` 형식의 사용자 정의 알림을 만든다. `jsonencode` 는 `<` `>` 를 `<` `>` 로 바꿔 EventBridge 의 `<자리>` 치환이 깨지므로, 템플릿을 만든 뒤 다시 되돌린다.
- 배치 실패 알림에는 종료 코드 해석을 같이 적는다. `batch-imagecleanup` 의 종료 코드 2 는 예외가 아니라 "삭제 대기가 며칠째 남아 멈췄다" 는 뜻이고, 1 이 예외다.

### 소음을 줄이는 장치

위 결정들 안에 흩어져 있는 것을 모으면 이렇다.

- **연속 조건**: 태스크 0개 5분, 비정상 대상 3분, Valkey CPU 15분, ALB 4xx 비율 15분처럼 배포 중의 일시적인 값을 넘기는 평가 기간을 둔다.
- **최소 건수**: 서비스 5xx 는 1분 50건, ALB 4xx 비율은 5분 20건이 안 되면 보지 않는다.
- **결측 처리**: 대부분 `notBreaching` 이다. 데이터가 없으면 문제도 없다고 본다. 예외는 태스크 수(`breaching`, 끊긴 것이 곧 장애)와 인증서(`ignore`, 만료 뒤 지표가 멈춤) 둘뿐이다.
- **이벤트 필터**: 배포, 스케일 인, Spot 회수로 내린 태스크와 정상 종료 코드(0 · 143)는 처음부터 이벤트 패턴에서 뺀다.
- **큐별 기준**: 일부러 늦게 다시 받는 큐는 그 지연보다 긴 기준을 쓴다.
- **해소 알림**: ALB 5xx, 태스크 0개, Valkey, RDS, CloudFront 5xx, 인증서, ALB 4xx 비율에는 `ok_actions` 를 붙여 해소도 알린다. 비정상 대상, 큐 적체, DLQ, WAF 차단은 울릴 때만 보낸다.

Grafana 쪽 경보는 warning 이면 해소 알림을 보내지 않고, 같은 경보를 4시간마다만 다시 보낸다([LGTM 스택](monitoring-lgtm#알림-경로)).

## 다른 스택과의 연결

이 스택이 읽는 원격 상태:

| 스택 | 읽는 값 |
|---|---|
| [ECS](aws-ecs) | ALB ARN suffix, 클러스터 이름 · ARN, 관측 클러스터 ARN, 서비스 이름, 대상 그룹, `batch_task_groups` |
| [SQS](aws-sqs) | 큐 목록과 DLQ 이름, Scheduler DLQ |
| [ElastiCache](aws-elasticache) | 복제 그룹 엔드포인트 (노드 목록을 찾는다) |
| [Edge](aws-edge) · [CDN](aws-cdn) | CloudFront 배포 ID (`api`, `images`) |
| [ACM](aws-acm) | ALB · CloudFront 인증서 ARN (API, Grafana) |

내보내는 값은 `alerts_topic_arn` 과 `dashboard_name` 두 개다.

토픽을 쓰는 쪽은 원격 상태가 아니라 이름 규칙으로 찾는다.

- [ECS](aws-ecs) 스택은 클러스터 ARN 에서 파티션, 리전, 계정을 떼어 `arn:...:sns:...:nova-prod-alerts` 를 직접 만든다. 이 스택이 ECS 출력을 읽으므로, ECS 가 이 스택을 다시 읽으면 순환 참조가 된다.
- [LGTM 스택](monitoring-lgtm)은 `data "aws_sns_topic"` 으로 이름을 조회한다. Grafana 경보, obs 자체 경보, 게이트웨이 경보가 모두 이 토픽으로 간다.

## 운영 메모

- **처음 만들 때**: Chatbot 콘솔에서 Slack 워크스페이스를 먼저 연결한다. 채널이 비공개면 Amazon Q 앱을 채널에 초대해야 메시지가 들어온다.
- **apply 순서**: 이 스택이 lgtm 스택보다 먼저다. lgtm 이 토픽을 이름으로 조회하기 때문이다. ECS 서비스 모듈의 경보도 이 토픽으로 보낸다.
- **RDS 경보**: `rds_instance_ids` 가 비어 있으면 RDS 경보를 만들지 않는다. 지금 `terraform.tfvars` 에는 이 값이 없어서 RDS 경보가 없다. RDS 스택의 `rds_instance_id` 출력값을 넣으면 생긴다. 연결 사용률, 수집 끊김, 오래 도는 쿼리 같은 엔진 지표는 원래 Grafana 경보가 본다.
- **`admin-alert` 예외**: 관리자 알림 소비자가 배포되면 `queue_age_threshold_overrides` 에서 그 줄을 지운다. 지우지 않으면 4일이 지나야 울린다.
- **ALB 4xx 비율 기준**: 평소의 스캐너 트래픽을 일주일 정도 본 뒤 `alb_elb_4xx_ratio_threshold` 를 다시 정한다.
- **CloudWatch 대시보드**: `dashboard.tf` 의 `nova-prod` 대시보드는 ALB 요청 · 오류 · 응답 시간(500ms 목표선), 서비스별 태스크 수 · CPU, 큐 · DLQ, Valkey, CloudFront, WAF 를 한 화면에 둔다. Grafana 와 상관없이 AWS 콘솔에서 바로 열 수 있다. 자세한 분석은 [Grafana 대시보드](monitoring-dashboards)에서 한다.

코드: [monitoring/cloudwatch/nova_apnortheast2](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/monitoring/cloudwatch/nova_apnortheast2/main.tf)
