# edge-logs 함수

ALB와 CloudFront의 접근 로그 파일을 읽어서, 한 줄을 OTLP 로그 레코드 하나로 바꾸어 OTel 게이트웨이로 보내는 Lambda 코드입니다. 게이트웨이가 마스킹을 거쳐 Loki에 넣으므로, 엣지에서 생긴 503이나 캐시 결과를 Grafana에서 앱 로그와 같은 화면으로 볼 수 있습니다.

코드는 [`functions/edge-logs/handler.py`](https://github.com/Grandis-2/nova-infra/blob/main/functions/edge-logs/handler.py)에 있고, 함수 리소스와 트리거는 [Lambda](aws-lambda) 스택이 만듭니다.

| 항목 | 값 |
| --- | --- |
| 입력 | 로그 버킷 `alb/`, `cloudfront/`의 객체 생성 이벤트 |
| 출력 | OTLP HTTP(JSON)로 게이트웨이의 `/v1/logs`에 전송 |
| Loki 라벨 | `service_name`은 `alb` 또는 `cloudfront`, `service.namespace`는 `edge` |
| 묶음 크기 | 500줄 |
| 전송 시도 | 묶음마다 최대 3번, 요청마다 10초 제한 |
| 의존성 | 표준 라이브러리와 boto3 |

## 설계 결정

### 필드 이름은 OTel 의미 규약을 따릅니다

메서드, 경로, 상태 코드는 `http.request.method`, `url.path`, `http.response.status_code` 같은 OTel 이름으로 옮기고, 나머지는 `aws.alb.*`, `aws.cloudfront.*` 아래에 둡니다. 레코드 본문은 `GET /api/v1/items/42 503 0.005s`처럼 짧게 만들고, 상태 코드가 5xx면 ERROR, 4xx면 WARN으로 심각도를 정합니다.

엣지 로그와 앱 트레이스를 이어 볼 수 있도록 ALB 줄에는 `aws.xray.trace_id`를, CloudFront 줄에는 `aws.cloudfront.request_id`를 남깁니다. 두 값은 앱 스팬에 기록된 `x-amzn-trace-id`, `x-amz-cf-id` 헤더와 같아서, Grafana에서 로그 줄을 누르면 같은 요청의 트레이스로 넘어갈 수 있습니다.

### 개인정보가 섞일 수 있는 필드는 보내지 않습니다

쿼리 문자열, 쿠키, User-Agent, Referer는 보내지 않습니다. 토큰이나 개인정보가 섞일 수 있는데, 지연과 오류를 분석하는 데는 필요하지 않기 때문입니다. 사용자 IP는 CloudFront 로그에서만 IPv4 /24, IPv6 /48 대역으로 줄여서 보냅니다. ALB 로그의 클라이언트 IP는 CloudFront 엣지 주소일 뿐이라 아예 보내지 않습니다. 대상 그룹은 ARN 대신 이름만 남겨서 계정 ID가 로그에 들어가지 않게 했습니다.

### 파일을 통째로 풀지 않고 1 MiB씩 나누어 처리합니다

평소 로그 파일은 수백 KB이지만, 부하가 몰리면 ALB 노드 하나의 5분짜리 파일이 압축을 풀었을 때 100 MB를 넘습니다. 이것을 메모리에 한꺼번에 풀면 256 MiB 함수가 죽고, 같은 파일에 섞인 실제 사용자 로그까지 잃습니다. 그래서 압축을 1 MiB씩 풀어 줄 단위로 흘려보내고, 레코드는 500줄씩 묶어서 보냅니다. 메모리 사용량은 파일 크기와 상관없이 읽기 단위와 묶음 크기로 정해집니다.

그 대신 처리 시간이 길어지므로 제한 시간을 300초로 넉넉하게 잡았습니다.

### 압축 파일이 손상되지 않았는지 먼저 확인한 뒤 보냅니다

압축된 원본을 먼저 내려받아 끝까지 한 번 풀어 보고, CRC와 길이가 맞을 때만 보내기 시작합니다. 보내는 도중에 깨진 곳을 만나면, 이미 보낸 묶음이 재시도 때 다시 들어가 중복되기 때문입니다. 같은 파일을 두 번 푸는 비용을 들여 이 중복을 피합니다.

### 부하 시험 요청은 파싱하기 전에 버립니다

[부하 시험](aws-loadtest)은 모든 요청의 User-Agent를 `nova-loadtest/<시험 ID>`로 고정합니다. 이 줄에 담긴 정보는 k6 결과와 겹치고, 시험 중에는 로그 대부분이 이 줄이라 그대로 보내면 Loki 수집 한도를 넘깁니다. 그래서 무거운 파싱을 하기 전에 문자열만 보고 거르고, 버린 줄 수만 실행 로그에 남깁니다.

User-Agent는 누구나 흉내 낼 수 있으므로, 이 필터는 로그 양을 줄이는 데만 씁니다. WAF 요청 제한의 예외는 별도의 비밀 헤더로 겁니다([Edge](aws-edge)).

### 받았는지 확실하지 않을 때만 다시 보냅니다

네트워크 오류, 타임아웃, 5xx, 429가 나면 1초, 2초, 4초를 쉬면서 함수 안에서 다시 보냅니다. 그 밖의 4xx는 다시 보내도 결과가 같으므로 바로 실패로 처리합니다. 응답이 200이면서 일부 레코드를 거절했다고 알려 오면, 다시 보내지 않고 거절된 수만 기록합니다. 이미 받아들인 레코드가 중복되기 때문입니다. 함수 안의 재시도까지 실패하면 예외를 던져 Lambda의 비동기 재시도에 맡깁니다.

Lambda 재시도는 파일 단위로 일어납니다. 그래서 파일 중간에서 실패하면 앞 묶음이 두 번 들어갈 수 있습니다. 줄마다 멱등 키를 두는 대신 이 중복을 받아들였습니다.

## 운영할 때 주의할 점

- 파일 하나를 처리할 때마다 실행 로그에 보낸 레코드 수(`records`), 게이트웨이가 거절한 수(`rejected`), 버린 부하 시험 줄 수(`loadtest_skipped`)가 JSON 한 줄로 남습니다.
- 테스트는 저장소 루트에서 `python -m unittest discover -s functions/edge-logs/tests`로 실행합니다. 이 테스트를 돌리는 CI가 없으므로 코드를 고치면 직접 돌려야 합니다.
- 메모리, 제한 시간, 묶음 크기는 [`edge_logs.tf`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/lambda/nova_apnortheast2/edge_logs.tf)에서 바꿉니다. 묶음을 키우면 요청 수는 줄지만 중간에 실패했을 때 중복되는 양이 늘어납니다.
- 레코드 속성은 Loki에서 structured metadata가 됩니다. 새 필드를 더하기 전에 개인정보가 섞이지 않는지 확인하고, 게이트웨이의 마스킹 규칙([LGTM](monitoring-lgtm))도 함께 봅니다.
- 실패 큐에 쌓인 이벤트를 다시 보내는 방법은 [Lambda](aws-lambda#실패한-이벤트-다시-보내기)에 있습니다.
