# Scheduler

정해진 시각에 단발 배치 태스크를 띄웁니다. EventBridge Scheduler 스케줄 그룹 하나를 만들고, `service.yml` 에 `schedule` 이 있는 서비스마다 스케줄을 하나씩 만들어 [ECS](aws-ecs) 앱 클러스터에 RunTask 를 호출합니다.

이 스택은 서비스를 켜거나 끄지 않습니다. 앱 서비스는 늘 떠 있고, 대수는 오토스케일링과 preorder 앱이 정합니다.

코드는 [`terraform/aws/scheduler/nova_apnortheast2`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/scheduler/nova_apnortheast2)에 있습니다.

| 항목 | 값 |
| --- | --- |
| 스케줄 그룹 | `nova-prod-batch` |
| 스케줄 | `nova-prod-batch-imagecleanup` 1개 |
| 시각 | 매일 05:00 (Asia/Seoul) |
| 대상 | 앱 클러스터 `nova-prod`, 태스크 1개 |
| 용량 | `FARGATE_SPOT` |
| 네트워크 | app 서브넷, 서비스의 보안 그룹, 공인 IP 없음 |
| 재시도 | 최대 3회, 1시간 이내 |
| 실패 보관 | scheduler DLQ (14일) |

지금 스케줄로 띄우는 것은 사진 정리 배치(batch-imagecleanup) 하나입니다. 업로드 버킷에서 쓰지 않는 상품, 홍보, 배너 사진을 지우는 일인데, 지금은 `dry-run` 으로 설정되어 있어서 지울 대상을 세어 로그만 남깁니다. 정합성 검사 배치는 상시 서비스로 실행되므로 이 스택과 관계가 없습니다. 자세한 내용은 [application](application) 페이지에 있습니다.

## 설계 결정

### 하루 한 번 도는 일은 서비스가 아니라 단발 태스크로 띄웁니다

사진 정리는 하루에 한 번 돌고 끝나는 일입니다. 서비스로 상시 띄우면 하루 대부분을 놀면서 요금을 냅니다. `schedule` 을 적은 서비스는 ecs 스택이 태스크 정의만 만들고, 이 스택이 정해진 시각에 태스크를 띄웁니다. 태스크는 일을 마치면 종료하므로 실행되는 동안에만 요금이 붙습니다. 배치도 다른 서비스와 같은 모듈로 태스크 정의를 만들기 때문에, 설정과 비밀이 들어가는 경로도 같습니다.

### 스케줄에는 리비전 번호 없이 패밀리 이름만 넘깁니다

ecs 스택이 설정이나 이미지를 바꾸면 태스크 정의에 새 리비전이 생깁니다. 스케줄에 패밀리 이름만 넘기면 다음 실행은 항상 최신 리비전으로 뜨므로, 리비전이 바뀔 때마다 이 스택을 다시 적용할 필요가 없습니다.

### Spot 으로 띄우고, 회수되면 그날은 건너뜁니다

사진 정리는 하루 늦어져도 문제가 없는 일이라 가장 싼 `FARGATE_SPOT` 을 골랐습니다. 태스크가 회수되면 그날은 건너뛰고 다음 날 다시 실행합니다.

### 실패는 두 경로로 알립니다

RunTask 호출 자체가 실패하면(권한 문제나 용량 부족) 세 번 재시도한 뒤 scheduler DLQ 에 남고, 한 건만 쌓여도 [CloudWatch 모니터링](monitoring-cloudwatch)의 DLQ 경보가 울립니다. 태스크는 떴는데 배치 코드가 실패하면 ECS 태스크 종료 이벤트로 잡습니다. CloudWatch 모니터링 스택이 ecs 스택의 출력으로 배치 태스크만 골라 알립니다.

### 단발 태스크는 다른 서비스를 호출할 수 없습니다

RunTask 로 띄운 태스크에는 Service Connect 프록시가 없어서 `<서비스>.nova.local` 주소를 풀지 못합니다. 다른 서비스를 호출해야 하는 배치는 정합성 검사처럼 서비스로 띄워야 합니다. 사진 정리는 DB 와 S3 만 쓰므로 이 제약에 걸리지 않습니다.

## 다른 스택과의 관계

[ECS](aws-ecs) 스택에서 클러스터와 태스크 정의를, [IAM](aws-iam) 스택에서 Scheduler 역할을, [SQS](aws-sqs) 스택에서 scheduler DLQ 를 읽습니다. Scheduler 역할은 앱 클러스터에서만 RunTask 를 호출할 수 있고, 배치 서비스의 역할만 태스크에 넘길 수 있습니다. 네트워크 값은 [VPC](aws-vpc)와 [보안 그룹](aws-securitygroup) 스택에서 읽습니다.

## 운영할 때 주의할 점

- 새 배치를 추가할 때는 ecs 스택을 먼저 적용합니다. 태스크 정의가 ecs 출력에 없으면 이 스택의 plan 이 멈춥니다.
- 실행 시각은 `service.yml` 의 `schedule` 만 고치면 바뀝니다. 새벽에는 정합성 검사(03:00)와 order 의 재고 장부 대조(04:00, 05:00)가 함께 돌므로 DB 부하가 겹치지 않는지 확인합니다.
- 손으로 한 번 실행하려면 ECS 콘솔이나 CLI 에서 같은 태스크 정의로 RunTask 를 호출합니다. 서브넷과 보안 그룹은 스케줄과 같은 값을 씁니다.
- 사진 정리를 실제로 켜려면 `application/batch-imagecleanup/application.yml` 의 `dry-run` 을 `false` 로 바꿉니다. 지울 대상을 catalog 쪽과 먼저 확인합니다.
