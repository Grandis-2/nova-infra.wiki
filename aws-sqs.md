# SQS

서비스 사이의 비동기 메시지 큐 10개와 각각의 DLQ, 그리고 EventBridge Scheduler 용 DLQ 하나를 만든다. 큐 한 쌍은 모듈 하나가 만든다. 경로는 [`terraform/aws/sqs/grandis-nova/ap-northeast-2`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/sqs/grandis-nova/ap-northeast-2)이고 모듈은 [`terraform/aws/sqs/_modules/queue`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/sqs/_modules/queue/main.tf)다.

## 한눈에 보기

| 항목 | 값 |
| --- | --- |
| 큐 종류 | 표준 큐 (FIFO 아님, 공정 큐 설정 없음) |
| 큐 수 | 10개 + DLQ 10개 + `nova-prod-scheduler-dlq` |
| 가시성 시간 | 360초 (소비자가 수신할 때 따로 주지 않을 때의 기본값) |
| 보관 기간 | 본 큐 4일, DLQ 14일 |
| long polling | 20초 |
| DLQ 로 넘기는 수신 횟수 | 5회 |
| 암호화 | SQS 관리 키(SSE-SQS) |
| redrive | 각 DLQ 는 자기 원본 큐로만 다시 흘릴 수 있다 |

## 모듈이 만드는 것

`_modules/queue` 는 이름 하나를 받아 세 리소스를 만든다.

- 본 큐 `<이름>`: `redrive_policy` 로 5회 수신 뒤 DLQ 로 넘긴다
- DLQ `<이름>-dlq`: 14일 보관
- `redrive_allow_policy`: DLQ 를 `byQueue` 로 묶어 그 원본 큐만 소스로 허용한다. 콘솔이나 API 의 "DLQ 다시 흘리기"를 바로 쓸 수 있다

DLQ 를 모든 큐에 붙이는 이유는 처리할 수 없는 메시지(poison message) 하나가 계속 되돌아오며 소비자를 붙잡는 것을 막기 위해서다. 5회 뒤에는 DLQ 로 빠지고, 거기 쌓이면 경보가 울린다.

## 큐 목록

큐 이름에는 `nova-prod-` 접두사를 붙이지 않는다. 백엔드 설정에 큐 이름이 논리 이름 그대로 고정돼 있고, 계정과 리전마다 환경이 하나뿐이라 겹칠 일이 없다.

보내고 받는 쪽은 `application/<서비스>/service.yml` 의 `queues` 를 [IAM](aws-iam) 스택이 태스크 역할 권한으로 바꾼 것을 기준으로 적었다.

| 큐 | 보내는 서비스 | 받는 서비스 | 내용 |
| --- | --- | --- | --- |
| `preorder-register` | preorder, worker | worker | 외부 예약 등록 |
| `preorder-cancel` | preorder, worker | worker | 외부 예약 취소 |
| `draw-register` | order, worker | worker | 럭키드로우 응모 전달, 추첨 요청 |
| `preorder-events` | order, waitingroom, catalog, worker | preorder | preorder 가 받는 이벤트. waitingroom 의 회차 일정 재발행 요청도 여기로 온다 |
| `order-events` | preorder, catalog, payment, order, worker | order | order 가 받는 이벤트 |
| `payment-events` | order | payment | 결제 요청 |
| `notification` | preorder, order | member | 사용자 알림 |
| `waitingroom-events` | preorder | waitingroom | 회차 일정 |
| `catalog-events` | order, preorder | catalog | 일반 상품 판매 준비, 회차 일정 변경 (회차 캐시 무효화) |
| `admin-alert` | order | member | 관리자 알림 |

worker 가 자기 큐(`preorder-register`, `preorder-cancel`, `draw-register`)에 보내는 권한도 가진 것은 재시도 때문이다. 등록과 취소는 한 세대(4차례) 내내 실패하면 약 12분 뒤 다음 세대로 다시 보낸다. `draw-register` 는 메시지를 지우지 않고 가시성 시간을 늘려 1분, 5분, 15분, 30분, 1시간 간격으로 다시 받는다.

DLQ 권한은 두 가지로 나뉜다. preorder 는 `preorder-events`, `preorder-register`, `preorder-cancel` 의 DLQ 를 들여다보고 옮길 수 있다(`dlq`). member 와 worker 는 확정 거절된 메시지를 재시도 없이 바로 DLQ 에 넣는다(`dlq_send`). member 는 `notification` 과 `admin-alert`, worker 는 `draw-register` 가 대상이다.

## 설계 결정

### 표준 큐를 쓴다

FIFO 큐는 쓰지 않는다. 메시지는 적어도 한 번 전달되고 순서는 보장되지 않으므로, 소비자가 중복과 순서 뒤바뀜을 견뎌야 한다. 보내는 쪽(order, preorder, catalog)은 아웃박스 테이블에 먼저 쓰고 릴레이가 SQS 로 보내므로(`nova.outbox.transport: sqs`) 커밋된 이벤트가 사라지지는 않는다. 대신 릴레이가 같은 이벤트를 두 번 보낼 수 있어서, 중복은 받는 쪽이 걸러야 한다.

### 가시성 360초, 소비자가 덮어쓴다

모듈 설명대로 기본 가시성 시간은 최대 처리 시간의 두 배 정도로 잡은 360초다. 실제로는 대부분의 소비자가 수신할 때 직접 정한다. preorder 와 order 는 5분을 주고, worker 는 재시도 간격만큼 가시성을 늘린다. 큐의 값은 그런 지정이 없는 소비자를 위한 기본값이다.

### 5회 수신 뒤 DLQ, DLQ 는 14일

5회는 짧은 장애를 넘길 만큼의 여유다. preorder 소비자는 실패하면 30초부터 최대 5분까지 늘려 가며 다시 받는데, 실패의 대부분이 DB 장애이므로 5회 재수신에 걸리는 6~12분이 DB 장애 조치보다 길게 맞춰 두었다. DLQ 보관은 최대치인 14일이다. 원인을 찾고 고친 뒤 다시 흘릴 시간을 벌기 위해서다.

### Scheduler DLQ 는 따로

`nova-prod-scheduler-dlq` 는 모듈 밖에서 만든다. 원본 큐가 없고, EventBridge Scheduler 의 RunTask 호출이 실패했을 때 [Scheduler](aws-scheduler) 스택이 `dead_letter_config` 로 여기에 넣는다. 보관은 14일이다.

## 경보

[CloudWatch 모니터링](monitoring-cloudwatch) 스택이 이 스택의 `queues` 출력을 따라 큐마다 경보 두 개를 만든다.

**적체(`<큐>-age`)**: `ApproximateAgeOfOldestMessage` 최대값이 10분(5분 × 2) 동안 문턱을 넘으면 울린다. 기본 문턱은 300초다. 일부러 늦게 다시 보내는 큐는 그 지연보다 길게 따로 준다.

| 큐 | 문턱 | 이유 |
| --- | --- | --- |
| `preorder-register`, `preorder-cancel` | 1200초 | 세대 사이 재전송 간격(약 12분, 최대 14.4분)보다 길게 |
| `draw-register` | 7200초 | 가시성 연장 재시도가 합계 약 1시간 51분 걸린다 |
| `admin-alert` | 345600초 | 보관 기간(4일)과 같아 사실상 울리지 않는다. 관리자 알림 소비자가 없던 때 넣은 값이다 |
| 나머지 | 300초 | |

**DLQ(`<큐>-dlq`)**: DLQ 의 `ApproximateNumberOfMessagesVisible` 이 0 을 넘으면 바로 울린다. DLQ 에 들어온 메시지는 재시도를 모두 실패한 것이므로 한 건이라도 사람이 봐야 한다. Scheduler DLQ 도 같은 경보를 받는다. 경보 설명에는 "원인을 찾고 redrive 하라"가 적혀 있다.

이와 별도로 Grafana 에 "포기한 예약 동기화 작업" 경보가 있다. worker 가 등록이나 취소를 끝내 포기한 건을 앱 지표로 센다([LGTM](monitoring-lgtm)). 큐 길이와 처리량은 [SQS 대시보드](monitoring-dashboards)에서 본다.

worker 는 `preorder-register`, `preorder-cancel`, `draw-register` 세 큐에 쌓인 메시지 합을 기준으로 늘어난다(태스크당 50건, 최대 4대). 이 설정은 [application](application)에 있다.

## 다른 스택과의 연결

이 스택은 다른 스택을 읽지 않는다.

내보내는 것
- `queues`: 큐 이름별 `{ arn, url, name, dlq_arn, dlq_url, dlq_name }`. [IAM](aws-iam)(태스크 역할 권한), [ECS](aws-ecs)(적체 기반 증설의 큐 이름), [CloudWatch 모니터링](monitoring-cloudwatch)(경보), [부하 시험](aws-loadtest)(큐 관찰 권한)이 읽는다
- `scheduler_dlq`: `{ arn, name }`. [Scheduler](aws-scheduler)와 IAM(Scheduler 역할의 DLQ 쓰기 권한), CloudWatch 모니터링이 읽는다

## 운영 메모

- 큐를 더하려면 `variables.tf` 의 `queues` 에 이름을 넣고, 보내고 받을 서비스의 `service.yml` `queues` 에 적은 뒤 sqs → iam → ecs 순서로 apply 한다. 경보는 monitoring 을 apply 하면 따라 생긴다.
- 큐 이름은 백엔드 설정과 같아야 한다. 이름을 바꾸면 큐가 새로 만들어지고 남은 메시지는 옛 큐와 함께 지워진다.
- 적체 문턱을 큐별로 덮을 때 이름을 틀리면 기본값으로 조용히 남는다. 그래서 monitoring 스택의 `check` 블록이 없는 큐 이름을 plan 에서 경고한다.
- `admin-alert` 의 적체 문턱 덮어쓰기는 소비자가 배포되면 지우기로 한 값이다. member 의 `service.yml` 은 이미 `admin-alert` 를 받으므로, member 가 실제로 소비하고 있으면 지워서 기본 문턱(300초)으로 돌린다.
- DLQ 를 다시 흘릴 때는 원인을 먼저 고친다. 그대로 흘리면 5회 뒤 다시 DLQ 로 돌아온다.
