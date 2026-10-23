# SQS

서비스끼리 비동기로 메시지를 주고받는 큐 10개와 각 큐의 DLQ, 그리고 EventBridge Scheduler 가 쓰는 DLQ 하나를 만듭니다. 큐와 DLQ 한 쌍은 모듈 하나가 만듭니다.

코드는 [`terraform/aws/sqs/grandis-nova/ap-northeast-2`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/sqs/grandis-nova/ap-northeast-2)와 [`terraform/aws/sqs/_modules/queue`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/sqs/_modules/queue)에 있습니다.

| 항목 | 값 |
| --- | --- |
| 큐 종류 | 표준 큐 |
| 큐 수 | 10개, DLQ 10개, `nova-prod-scheduler-dlq` |
| 기본 가시성 시간 | 360초 |
| 보관 기간 | 본 큐 4일, DLQ 14일 |
| long polling | 20초 |
| DLQ 로 넘기는 수신 횟수 | 5회 |
| 암호화 | SSE-SQS |

| 큐 | 보내는 서비스 | 받는 서비스 |
| --- | --- | --- |
| `preorder-register`, `preorder-cancel` | preorder, worker | worker |
| `draw-register` | order, worker | worker |
| `preorder-events` | order, waitingroom, catalog, worker | preorder |
| `order-events` | preorder, catalog, payment, order, worker | order |
| `payment-events` | order | payment |
| `notification` | preorder, order | member |
| `waitingroom-events` | preorder | waitingroom |
| `catalog-events` | order, preorder | catalog |
| `admin-alert` | order | member |

worker 가 자기가 받는 큐에 보내기도 하는 것은 재시도 때문입니다. 등록과 취소는 한 세대 내내 실패하면 약 12분 뒤에 다음 세대로 다시 보냅니다.

## 설계 결정

### FIFO 가 아닌 표준 큐를 씁니다

메시지는 적어도 한 번 전달되고 순서는 보장되지 않습니다. 그래서 받는 쪽이 중복과 순서 뒤바뀜을 견뎌야 합니다. 보내는 서비스는 아웃박스 테이블에 먼저 쓰고 릴레이가 SQS 로 보내므로, 커밋된 이벤트가 사라지지는 않습니다. 대신 릴레이가 같은 이벤트를 두 번 보낼 수 있으므로 중복은 받는 쪽에서 거릅니다.

### 큐 이름에 환경 접두사를 붙이지 않습니다

백엔드 설정에 큐 이름이 논리 이름 그대로 적혀 있고, 계정과 리전마다 환경이 하나뿐이라 이름이 겹칠 일이 없습니다. 그래서 다른 리소스와 달리 `nova-prod-` 접두사를 붙이지 않습니다.

### 가시성 시간은 대부분 소비자가 직접 정합니다

큐에 설정된 360초는 최대 처리 시간의 두 배쯤으로 잡은 기본값입니다. 실제로는 preorder 와 order 가 수신할 때 5분을 주고, worker 는 재시도 간격만큼 가시성 시간을 늘립니다. 큐의 값은 이런 지정이 없는 소비자를 위한 것입니다.

### 5회 수신에 실패한 메시지는 DLQ 로 보내 14일 보관합니다

처리할 수 없는 메시지 하나가 계속 되돌아오면 소비자가 그 메시지에 붙잡힙니다. 그래서 모든 큐에 DLQ 를 붙였습니다. 실패 원인은 대개 DB 장애이므로, 5회를 다시 받는 데 걸리는 시간(preorder 약 6~12분, order 약 7분)이 DB 장애 조치 시간보다 길도록 맞췄습니다. DLQ 는 원인을 찾아 고친 뒤 다시 흘릴 시간을 벌기 위해 최대치인 14일 동안 보관합니다. 각 DLQ 는 자기 원본 큐로만 다시 흘릴 수 있게 묶여 있어서, 콘솔의 redrive 기능을 바로 쓸 수 있습니다.

scheduler DLQ 에는 원본 큐가 없습니다. [Scheduler](aws-scheduler)가 RunTask 호출을 재시도한 끝에 실패하면 이곳에 넣습니다.

## 다른 스택과의 관계

이 스택은 다른 스택의 상태를 읽지 않습니다. [IAM](aws-iam) 스택은 각 서비스의 `service.yml` 에 적힌 `queues` 를 보고 이 스택의 큐에 대한 권한을 태스크 역할에 줍니다. [ECS](aws-ecs)는 worker 의 적체 기반 증설에 큐 이름을 쓰고, Scheduler 는 scheduler DLQ 를 씁니다.

[CloudWatch 모니터링](monitoring-cloudwatch) 스택은 큐마다 경보 두 개를 만듭니다. 가장 오래된 메시지가 10분 동안 기준(기본 300초)을 넘으면 적체 경보가, DLQ 에 메시지가 한 건이라도 들어오면 DLQ 경보가 울립니다. 일부러 늦게 다시 보내는 큐는 적체 기준을 길게 잡았습니다. `preorder-register` 와 `preorder-cancel` 은 1200초, `draw-register` 는 7200초입니다.

## 운영할 때 주의할 점

- 큐를 더하려면 `variables.tf` 의 `queues` 에 이름을 넣고, 보내고 받을 서비스의 `service.yml` 에도 적은 뒤 sqs, iam, ecs 순서로 적용합니다. 경보는 모니터링 스택을 적용하면 함께 생깁니다.
- 큐 이름은 백엔드 설정과 같아야 합니다. 이름을 바꾸면 큐가 새로 만들어지고, 남아 있던 메시지는 옛 큐와 함께 지워집니다.
- `admin-alert` 의 적체 기준은 보관 기간과 같은 4일이라 사실상 울리지 않습니다. 소비자가 없던 때 넣은 값이므로, member 가 이 큐를 실제로 소비하고 있으면 지워서 기본 기준으로 돌립니다.
- DLQ 를 다시 흘리기 전에 원인을 먼저 고칩니다. 그대로 흘리면 5회 뒤에 다시 DLQ 로 돌아옵니다.
