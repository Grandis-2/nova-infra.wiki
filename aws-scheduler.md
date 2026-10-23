# Scheduler

정해진 시각에 단발 배치 태스크를 띄운다. `terraform/aws/scheduler/nova_apnortheast2` 스택이 EventBridge Scheduler 스케줄 그룹 하나와, `service.yml` 에 `schedule` 이 있는 서비스마다 스케줄 하나를 만든다. 스케줄은 [ECS](aws-ecs) 클러스터에 RunTask 를 호출한다.

이 스택은 서비스를 켜고 끄지 않는다. 야간 · 주말에 앱 대수를 내리는 예약 동작은 없다. 앱 서비스는 상시 떠 있고, 대수는 오토스케일링과 preorder 앱(회차 일정)이 정한다.

## 한눈에 보기

| 항목 | 값 |
|---|---|
| 스케줄 그룹 | `nova-prod-batch` |
| 스케줄 | `nova-prod-batch-imagecleanup` 1개 |
| 시각 | `cron(0 5 * * ? *)`, Asia/Seoul. 매일 05:00 |
| 유연 시간 창 | 끔 (`OFF`) |
| 대상 | 앱 클러스터 `nova-prod` 에 RunTask, 태스크 1개 |
| 용량 | `FARGATE_SPOT` |
| 네트워크 | 앱 서브넷, 서비스 자기 보안 그룹, 공인 IP 없음 |
| 재시도 | 최대 3회, 이벤트 나이 1시간까지 |
| 실패 보관 | scheduler DLQ (sqs 스택, 14일 보존) |

코드: [scheduler 스택](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/scheduler/nova_apnortheast2/main.tf)

## 무엇을 언제 띄우나

| 서비스 | 시각 (Asia/Seoul) | 하는 일 |
|---|---|---|
| batch-imagecleanup | 매일 05:00 | 업로드 버킷에서 쓰지 않는 상품 · 홍보 · 배너 사진을 지운다. 지금은 `dry-run: true` 라 지울 대상을 세어 로그만 남긴다 |

정합성 검사(batch-reconciliation)는 이 스택에 없다. 관리자 실행 요청을 5초마다 가져가야 해서 ECS 서비스로 상시 띄우고, 정기 실행(매일 03:00)도 앱 안의 `@Scheduled` 가 맡는다. 자세한 내용은 [application](application).

## 설계 결정

### 하루 한 번 도는 일은 서비스가 아니라 단발 태스크로

사진 정리는 하루 한 번 돌고 끝나는 일이다. 서비스로 상시 띄우면 하루 대부분을 놀면서 요금을 낸다. `service.yml` 에 `schedule` 을 적으면 ecs 스택은 서비스 없이 태스크 정의만 만들고, 이 스택이 정해진 시각에 태스크를 하나 띄운다. 태스크는 일을 마치면 종료하므로 도는 동안만 요금이 붙는다.

배치도 be 의 Spring 애플리케이션이라 다른 서비스와 같은 모듈로 태스크 정의를 만든다. 설정(`SPRING_APPLICATION_JSON`)과 비밀(Secrets Manager)도 같은 경로로 들어간다.

`schedule` 을 쓰는 서비스는 `port: 0` 이어야 하고 `routes` · `deployment` · `scaling` 을 함께 쓸 수 없다. `locals_services.tf` 가 plan 에서 검사한다. 요청을 받지 않고, 서비스 배포 방식도 없기 때문이다.

### 리비전을 떼고 넘긴다

스케줄에는 태스크 정의 ARN 에서 리비전(`:N`)을 뗀 패밀리 이름을 넘긴다. ecs 스택이 설정이나 이미지를 바꿔 새 리비전을 등록해도, 다음 실행은 최신 ACTIVE 리비전으로 뜬다. 리비전마다 이 스택을 다시 apply 할 필요가 없다.

### Spot 으로 띄우고 회수되면 그날은 건너뛴다

용량은 `FARGATE_SPOT` 하나다. 사진 정리는 하루 늦어도 문제가 없는 일이라 가장 싼 쪽을 골랐다. 회수되면 그날은 건너뛰고 다음 날 다시 돈다. `launch_type` 은 용량 공급자 전략과 함께 쓸 수 없어서 비워 둔다.

### 실패는 두 갈래로 알린다

| 실패 | 어디서 보나 |
|---|---|
| RunTask 호출 자체가 실패 (권한, 용량 부족) | 3회 재시도 뒤 scheduler DLQ 에 남는다 |
| 태스크는 떴는데 배치 코드가 실패 (종료 코드 ≠ 0) | ECS 태스크 종료 이벤트. ecs 스택의 `batch_task_groups` 출력(`family:<태스크 정의>`)으로 [CloudWatch 모니터링](monitoring-cloudwatch)이 따로 알린다 |

### Service Connect 를 쓸 수 없다

RunTask 로 띄운 태스크에는 Service Connect 프록시가 없다. 그래서 `<서비스>.nova.local` 별칭을 풀지 못한다. 배치가 다른 서비스를 불러야 하면 이 방식이 맞지 않고, batch-reconciliation 처럼 서비스로 띄워야 한다. 사진 정리는 DB 와 S3 만 쓰므로 문제가 없다.

## 다른 스택과의 연결

| 스택 | 읽는 값 |
|---|---|
| [ECS](aws-ecs) | `cluster_arn`, `scheduled_task_definition_arns` |
| [IAM](aws-iam) | `scheduler_role_arn`. 이 클러스터에서 배치 태스크 정의로만 RunTask 하고, 배치 서비스의 역할만 넘길 수 있다 |
| [SQS](aws-sqs) | `scheduler_dlq.arn` |
| [VPC](aws-vpc) | 앱 서브넷 |
| [보안 그룹](aws-securitygroup) | 서비스별 보안 그룹 |

출력은 `schedule_names`(서비스 키 → 스케줄 이름)와 `schedule_group_name` 이다.

## 운영 메모

- **ecs 를 먼저 apply 한다.** 태스크 정의가 ecs 출력에 없으면 precondition 이 "ecs 를 먼저 apply 한 뒤 다시 plan 한다" 로 멈춘다. 새 배치를 추가하는 PR 은 ecs → scheduler 순서다.
- **시각 바꾸기.** `service.yml` 의 `schedule` 만 고치면 된다. 시간대는 Asia/Seoul 로 고정이다. 05:00 은 order 의 재고 장부 대조(04:00 · 05:00), 정합성 검사(03:00)와 함께 새벽에 몰려 있으니 DB 부하가 겹치지 않는지 본다.
- **손으로 한 번 돌리기.** Scheduler 를 거치지 않고 ECS 콘솔이나 CLI 에서 같은 태스크 정의로 RunTask 하면 된다. 서브넷과 보안 그룹은 스케줄과 같은 값을 쓴다.
- **사진 정리를 실제로 켜기.** `application/batch-imagecleanup/application.yml` 의 `nova.batch.image-cleanup.dry-run` 을 `false` 로 바꾼다. catalog 쪽과 지울 대상을 확인한 뒤 끈다.
