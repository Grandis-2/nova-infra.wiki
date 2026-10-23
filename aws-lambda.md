# Lambda

가끔 생기는 일을 이벤트로 받아 처리하는 Lambda 함수를 만듭니다. 지금 있는 함수는 ALB와 CloudFront의 접근 로그를 Loki로 보내는 `nova-prod-edge-logs` 하나이며, 함수 코드가 하는 일은 [edge-logs 함수](functions-edge-logs) 페이지에 따로 적었습니다.

코드는 [`terraform/aws/lambda/nova_apnortheast2`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/lambda/nova_apnortheast2)에 있고, 함수 코드는 저장소 루트의 [`functions/`](https://github.com/Grandis-2/nova-infra/blob/main/functions)에 있습니다.

| 항목 | 값 |
| --- | --- |
| 함수 | `nova-prod-edge-logs` (python3.13, arm64) |
| 트리거 | 로그 버킷의 `alb/`, `cloudfront/` 접두사에 객체가 생길 때 |
| 메모리, 제한 시간 | 256 MiB, 300초 |
| 네트워크 | app 서브넷, `edge-logs` 보안 그룹 |
| 재시도 | 비동기 호출 재시도 2회, 이벤트 최대 나이 1시간 |
| 실패 큐 | `nova-prod-edge-logs-failed` (SQS, 14일 보관) |
| 실행 로그 | `/aws/lambda/nova-prod-edge-logs`, 14일 보관 |
| 적용 층 | 7 |

## 설계 결정

### 함수는 실패 처리까지 묶은 공통 모듈로 만듭니다

공통 모듈 `_modules/function` 하나가 함수 본체와 함께 실행 역할, 로그 그룹, 재시도 설정, 실패 큐, 경보를 만듭니다. 함수별 파일은 이 모듈을 부르면서 이름과 크기, 환경 변수, 네트워크, 추가 권한만 넘깁니다. 함수를 더할 때마다 실패 처리나 로그 권한을 새로 쓰다가 빠뜨리는 일이 없도록 이렇게 묶었습니다.

이 모듈은 함수 코드가 표준 라이브러리와 boto3만 쓴다고 가정합니다. 의존성을 설치하는 단계가 없으므로, 외부 패키지가 필요한 함수는 이 모듈로 만들 수 없습니다.

### 코드는 별도 파이프라인 없이 Terraform이 묶어서 올립니다

`archive_file`이 `functions/<함수>/` 폴더를 zip으로 묶고, 그 해시가 바뀌면 함수가 다시 올라갑니다. Atlantis는 `functions/` 아래도 지켜보므로 코드만 고친 PR에서도 이 스택이 plan됩니다. 함수가 작고 드물게 바뀌어서 배포 파이프라인이나 S3 아티팩트를 따로 두지 않았습니다.

그 대가로 코드 서명은 쓰지 않습니다. 서명을 끼워 넣을 배포 경로가 없기 때문입니다.

### 재시도까지 실패한 이벤트는 SQS 큐에 남깁니다

S3 이벤트는 비동기 호출이라 Lambda가 두 번 더 시도합니다. 그래도 실패한 이벤트는 `on_failure` 대상인 SQS 큐로 보냅니다. `dead_letter_config` 대신 이 방식을 고른 것은 실패 레코드에 원래 요청과 오류가 함께 담겨 다시 보내기 쉽기 때문입니다.

이벤트 최대 나이를 1시간으로 정한 것은 Loki에 맞춘 것입니다. Loki는 1시간보다 오래된 줄을 받지 않으므로, 그보다 늦게 재시도해도 소용이 없습니다.

실패 큐에 메시지가 하나라도 보이면 경보가 `nova-prod-alerts` 토픽을 거쳐 Slack으로 갑니다. 재시도로 결국 성공한 일시 오류는 큐에 남지 않으므로 경보도 울리지 않습니다. 메시지를 다시 보내거나 지울 때까지 경보 상태가 이어지는 것은 의도한 동작입니다.

### 권한은 함수가 쓰는 만큼만 엽니다

관리형 정책 `AWSLambdaBasicExecutionRole`은 모든 로그 그룹에 쓸 수 있어서 쓰지 않고, 함수가 자기 로그 그룹에만 쓰도록 인라인 정책을 붙입니다. 실패 큐에는 `sqs:SendMessage` 하나만 줍니다. edge-logs가 읽을 수 있는 객체도 로그 버킷의 `alb/`, `cloudfront/` 아래로 한정했습니다.

### 함수는 VPC의 app 서브넷에서 실행합니다

edge-logs가 로그를 보내는 OTel 게이트웨이 주소 `otel-ingest.<네임스페이스>`는 VPC의 private DNS에서만 풀립니다. 그래서 함수를 app 서브넷에 붙였고, S3는 게이트웨이 엔드포인트로 가므로 NAT를 지나지 않습니다. Loki로 바로 보내지 않고 게이트웨이를 거치는 것은 마스킹을 한곳에서 하고, obs가 재배포되는 동안 게이트웨이가 데이터를 붙잡아 두게 하려는 것입니다.

### 동시 실행은 함수마다 예약하지 않습니다

계정의 Lambda 동시 실행 한도가 10이라서, AWS가 함수별 예약을 허용하지 않습니다. 지금은 계정 한도 10이 곧 상한입니다. 한도를 올리면 `reserved_concurrency` 변수로 함수마다 상한을 둘 수 있습니다.

## 다른 스택과의 관계

[VPC](aws-vpc)에서 서브넷을, [보안 그룹](aws-securitygroup)에서 함수용 보안 그룹을, [S3](aws-s3)에서 로그 버킷을, [LGTM](monitoring-lgtm)에서 게이트웨이 주소를 읽습니다. 경보 토픽은 [CloudWatch 경보](monitoring-cloudwatch) 스택이 만들고, 이 스택은 이름으로 찾습니다.

## 실패한 이벤트 다시 보내기

경보가 오면 실패 큐의 메시지에서 `requestPayload`를 꺼내 같은 함수를 `--invocation-type Event`로 다시 부르고, 호출이 받아들여졌을 때만 메시지를 지웁니다. 전체 반복문은 [`terraform/aws/lambda/README.md`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/lambda/README.md#실패한-이벤트-다시-보내기)에 있습니다.

파일을 보내다가 중간에서 실패했다면 앞부분은 이미 Loki에 들어가 있어서, 다시 보내면 같은 줄이 두 번 남을 수 있습니다. 1시간이 지난 로그는 다시 보내도 Loki가 버리므로, 그때는 로그 버킷의 원본을 직접 봅니다.

## 운영할 때 주의할 점

- S3 버킷 알림은 버킷마다 리소스 하나가 설정 전체를 정합니다. 함수별로 따로 만들면 나중에 적용한 쪽이 앞의 것을 덮어쓰므로, 트리거는 `s3_notifications.tf`에 있는 버킷 리소스에 블록을 더해서 추가합니다.
- 함수의 `description`은 AWS로 가는 값이라 ASCII만 받습니다.
- 게이트웨이 주소를 LGTM 출력에서 읽으므로, 게이트웨이를 바꾸는 PR이라면 LGTM을 먼저 적용하고 이 스택을 다시 plan합니다.
