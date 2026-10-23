# Lambda

가끔 생기는 일을 이벤트로 받아 처리하는 Lambda 함수를 만드는 스택이다. 경로는 [`terraform/aws/lambda/nova_apnortheast2`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/lambda/nova_apnortheast2)이고, 함수 코드는 저장소 루트의 [`functions/`](https://github.com/Grandis-2/nova-infra/blob/main/functions)에 있다. 지금 함수는 ALB와 CloudFront 접근 로그를 Loki 로 보내는 `nova-prod-edge-logs` 하나다. 코드가 하는 일은 [edge-logs 함수](functions-edge-logs) 페이지에 따로 적었다.

## 한눈에 보기

| 항목 | 값 |
|---|---|
| 함수 | `nova-prod-edge-logs` (python3.13, arm64) |
| 트리거 | 로그 버킷의 `alb/` · `cloudfront/` 접두사에 객체 생성(`s3:ObjectCreated:*`) |
| 메모리 / 시간 제한 | 256 MiB / 300초 |
| 네트워크 | app 서브넷, `edge-logs` SG (securitygroup 스택 소유) |
| 재시도 | 비동기 호출 2회, 이벤트 최대 나이 3,600초 |
| 실패 큐 | `nova-prod-edge-logs-failed` (SQS, 14일 보관, SSE) |
| 실패 경보 | 실패 큐에 메시지가 1개라도 보이면 `nova-prod-alerts` SNS → Slack |
| 실행 로그 | `/aws/lambda/nova-prod-edge-logs`, 14일 보관 |
| 동시 실행 예약 | 없음 (계정 한도 10) |
| 적용 층 | `execution_order_group` 7 |

## 설계 결정

### 함수마다 쓰는 공통 모듈

[`_modules/function`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/lambda/_modules/function/main.tf) 하나가 함수 본체와 함께 실행 역할, 로그 그룹, 재시도 설정, 실패 큐, 경보를 만든다. 함수별 `.tf` 파일은 이 모듈을 부르면서 이름, 크기, 환경 변수, 네트워크, 추가 권한만 넘긴다. 실패 처리와 로그 권한처럼 빠뜨리기 쉬운 것을 함수를 더할 때마다 다시 쓰지 않으려는 것이다. 트리거와 함수가 부르는 AWS API 권한은 함수마다 다르므로 부르는 쪽이 정한다.

모듈은 코드가 표준 라이브러리와 boto3 만 쓴다고 가정한다. 의존성 설치 단계가 없으니 zip 은 폴더를 그대로 묶으면 되지만, 외부 패키지가 필요한 함수가 생기면 이 모듈로는 만들 수 없다.

### 코드는 Terraform 이 직접 묶어 올린다

`archive_file` 이 `functions/<함수>/` 를 zip 으로 묶고(`tests/` 와 `__pycache__/` 는 뺀다), 그 해시를 `source_code_hash` 로 넘긴다. 코드 한 줄만 바꿔도 해시가 달라져 함수가 다시 올라간다. Atlantis 의 `lambda` 프로젝트는 `../../../../functions/**` 도 지켜보므로 코드만 고친 PR 에서도 이 스택이 plan 된다.

별도 배포 파이프라인이나 S3 아티팩트를 두지 않은 것은 함수가 작고 드물게 바뀌기 때문이다. 대신 코드 서명(CKV_AWS_272)은 쓰지 않는다. 서명할 배포 경로가 따로 없다.

archive provider 는 모듈의 `versions.tf` 에서만 선언한다. 공용 `version.tf` 에 넣으면 그 파일을 공유하는 모든 스택이 다시 plan 된다.

### 재시도 뒤 실패는 on_failure 큐로

S3 이벤트는 비동기 호출이라 Lambda 가 알아서 다시 시도한다. 모듈은 재시도를 2회(`max_retry_attempts`)로, 이벤트 최대 나이를 1시간으로 두고, 그래도 실패한 이벤트를 `aws_lambda_function_event_invoke_config` 의 `on_failure` 대상인 SQS 큐로 보낸다. `dead_letter_config` 대신 이 방식을 쓴 이유는 실패 레코드에 원래 요청(`requestPayload`)과 오류가 함께 담겨 다시 보내기 쉽기 때문이다.

이벤트 최대 나이 1시간은 Loki 와 맞춘 값이다. Loki 는 같은 스트림의 가장 새 줄보다 1시간 넘게 오래된 줄을 받지 않으므로, 그보다 늦게 재시도해도 소용이 없다.

경보는 `AWS/SQS ApproximateNumberOfMessagesVisible` 최댓값이 5분 동안 0 을 넘으면 울린다. 재시도로 결국 성공한 일시 오류는 큐에 남지 않으니 울리지 않는다. 메시지를 다시 보내거나 지울 때까지 경보 상태가 이어지는 것은 의도한 동작이다. 메시지가 오래 없으면 SQS 가 지표를 보내지 않아 `treat_missing_data = notBreaching` 이다.

### 권한은 좁게

- 로그는 자기 로그 그룹에만 쓴다. 관리형 `AWSLambdaBasicExecutionRole` 은 모든 로그 그룹에 쓸 수 있어서 쓰지 않고 인라인 정책으로 `${log_group_arn}:*` 만 연다.
- VPC 안에서 도는 함수만 `AWSLambdaENIManagementAccess` 를 붙인다.
- 실패 큐에는 `sqs:SendMessage` 하나만 준다.
- 함수가 부르는 API 는 `policy_json` 으로 받는다. edge-logs 는 로그 버킷의 `alb/*`, `cloudfront/*` 에 대한 `s3:GetObject` 뿐이다. 같은 버킷의 `cloudfront-grafana/` 는 운영 도구 로그라 넣지 않았다.
- 함수가 만들어진 뒤에 역할 권한이 붙으면 첫 호출이 실패하므로 함수에 `depends_on` 을 건다.

### VPC 안에서 도는 이유

edge-logs 가 보내는 곳은 OTel 게이트웨이의 `otel-ingest.<네임스페이스>` 주소인데, 이 이름은 VPC 의 private DNS 에서만 풀린다. 그래서 app 서브넷에 붙인다. S3 는 무료 S3 Gateway 엔드포인트로 가므로 NAT 를 지나지 않는다. Loki 로 바로 보내지 않고 게이트웨이를 거치는 것은 마스킹을 한 곳에서 하고, obs 가 다시 뜨는 동안 게이트웨이 큐가 데이터를 들고 있게 하려는 것이다.

### S3 알림은 한 파일에 모은다

S3 버킷 알림은 버킷마다 리소스 하나가 설정 전체를 정한다. 함수별로 `aws_s3_bucket_notification` 을 만들면 나중에 적용한 쪽이 앞의 것을 덮어쓴다. 그래서 [`s3_notifications.tf`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/lambda/nova_apnortheast2/s3_notifications.tf) 한 곳에서 버킷마다 리소스 하나를 두고, 함수를 더할 때는 `lambda_function` 블록만 늘린다. 버킷은 s3 스택 소유지만 알림 설정은 이 스택이 갖는다.

### 동시 실행을 예약하지 못한다

계정의 Lambda 동시 실행 한도가 10 이다. AWS 는 예약하지 않은 몫이 10 아래로 내려가는 것을 허용하지 않아서 함수마다 `reserved_concurrent_executions` 를 걸 수 없다. 지금은 계정 한도가 사실상 상한이다. 한도를 올리면 `reserved_concurrency` 변수로 함수마다 상한을 둔다.

### 그 밖에 끈 checkov 항목

- X-Ray(CKV_AWS_50): 짧은 일괄 처리라 트레이스를 보지 않는다.
- 환경 변수 KMS 암호화(CKV_AWS_173): 환경 변수에 비밀을 넣지 않는다. 비밀이 필요하면 Secrets Manager 에서 읽는다.
- 로그 그룹 KMS · 1년 보관(CKV_AWS_158, 338): 처리 결과 확인용이라 짧게 두고, 원본은 S3 에 남는다.

## 다른 스택과의 연결

읽는 것

| 원격 상태 | 쓰는 값 |
|---|---|
| vpc | `app_subnet_ids` |
| securitygroup | `edge_logs_security_group_id` |
| s3 | `log_bucket` (ARN · 이름) |
| monitoring/lgtm | `gateway_ingest_endpoint` (이 스택만 읽어 공용 `remote_state_global` 에 넣지 않았다) |

경보 토픽 `nova-prod-alerts` 는 monitoring/cloudwatch 스택이 만들고, 여기서는 `data "aws_sns_topic"` 으로 이름으로 찾는다.

내보내는 것: `edge_logs_function_name`, `edge_logs_failed_queue_url`.

게이트웨이 SG 의 4318 인바운드와 Lambda SG 는 [securitygroup](aws-securitygroup) 스택에 있다.

## 운영 메모

### 함수 더하기

1. `functions/<함수>/handler.py` 와 `tests/` 를 만든다. 외부 패키지는 쓰지 않는다.
2. `nova_apnortheast2/<함수>.tf` 에서 `../_modules/function` 을 부른다. `description` 은 AWS 로 가는 값이라 ASCII 만 받는다(변수 검증이 막는다).
3. VPC 안의 대상을 부르면 `subnet_ids` 와 SG 를 넘긴다. SG 는 securitygroup 스택에 만든다.
4. S3 트리거라면 `s3_notifications.tf` 의 해당 버킷 리소스에 블록을 더한다.

### 실패한 이벤트 다시 보내기

경보가 오면 실패 큐의 메시지에서 `requestPayload` 를 꺼내 같은 함수를 `--invocation-type Event` 로 다시 부르고, 호출이 받아들여졌을 때(202)만 메시지를 지운다. 반복문 전체는 [`terraform/aws/lambda/README.md`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/lambda/README.md#실패한-이벤트-다시-보내기)에 있다. 두 가지를 알고 시작해야 한다.

- 파일을 보내다 중간 묶음에서 실패했다면 앞 묶음은 이미 들어가 있다. 다시 보내면 Loki 에 같은 줄이 두 번 남을 수 있다.
- 한 시간이 지난 엣지 로그는 다시 보내도 Loki 가 버린다. 그때는 로그 버킷에서 원본을 직접 본다.

### 적용 순서

층 7 이다. 게이트웨이 주소를 lgtm 출력에서 읽으므로 lgtm 의 게이트웨이를 바꾸는 PR 이라면 lgtm 을 먼저 적용하고 이 스택을 다시 plan 한다.
