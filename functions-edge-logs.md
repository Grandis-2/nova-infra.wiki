# edge-logs 함수

ALB와 CloudFront 접근 로그 파일을 읽어 줄마다 OTLP 로그 레코드로 바꾸고 OTel 게이트웨이로 보내는 Lambda 코드다. 게이트웨이가 마스킹을 거쳐 Loki 에 넣으므로, 엣지에서 생긴 503 이나 캐시 결과를 Grafana 에서 앱 로그와 같은 화면으로 볼 수 있다. 코드는 [`functions/edge-logs/handler.py`](https://github.com/Grandis-2/nova-infra/blob/main/functions/edge-logs/handler.py)이고, 함수 리소스와 트리거는 [Lambda](aws-lambda) 스택이 만든다.

## 한눈에 보기

| 항목 | 값 |
|---|---|
| 입력 | S3 `ObjectCreated` 이벤트 (로그 버킷 `alb/`, `cloudfront/`) |
| 출력 | OTLP HTTP(JSON) `POST <OTLP_ENDPOINT>/v1/logs` |
| Loki 에서 | `service_name` = `alb` 또는 `cloudfront`, `service.namespace` = `edge` |
| 묶음 크기 | 500줄 (`BATCH_SIZE`) |
| 읽기 단위 | 압축을 1 MiB 씩 풀어 줄 단위로 처리 |
| 전송 재시도 | 3번 (1초, 2초, 4초 대기), 요청당 10초 제한 |
| 버리는 줄 | User-Agent 가 `nova-loadtest/` 로 시작하는 부하 시험 요청 |
| 환경 변수 | `OTLP_ENDPOINT`, `DEPLOYMENT_ENVIRONMENT`, `BATCH_SIZE` |
| 의존성 | 표준 라이브러리 + boto3 |

## 흐름

```mermaid
flowchart LR
  ALB[ALB] -->|5분마다 .gz| B[(로그 버킷<br/>alb/ · cloudfront/)]
  CF[CloudFront] -->|표준 로그| B
  B -->|ObjectCreated| L[edge-logs Lambda]
  L -->|OTLP HTTP 4318<br/>otel-ingest| G[OTel 게이트웨이]
  G -->|마스킹| Loki[(Loki)]
  L -. 재시도 2회 뒤 실패 .-> Q[(edge-logs-failed SQS)]
```

## 설계 결정

### 한 줄을 레코드 하나로, 필드는 OTel 이름으로

ALB 로그는 공백 구분에 따옴표 필드가 섞여 있어 `shlex.split` 으로 나누고, CloudFront 표준 로그는 탭 구분이라 `#Fields:` 헤더를 읽어 열 이름을 정한다. 필드는 OTel 의미 규약 이름(`http.request.method`, `url.path`, `http.response.status_code`)과 `aws.alb.*`, `aws.cloudfront.*` 로 옮긴다. 레코드 본문은 사람이 훑어보기 좋게 `GET /api/v1/items/42 503 0.005s` 처럼 짧게 만들고, 상태 코드로 심각도를 정한다(5xx ERROR, 4xx WARN, 나머지 INFO).

엣지 로그와 앱 트레이스를 이어 볼 수 있도록 두 값을 남긴다.

- ALB `aws.xray.trace_id`: `Root=1-…` 부분만. 앱 스팬의 `x-amzn-trace-id` 헤더와 같은 값이다.
- CloudFront `aws.cloudfront.request_id`: 앱 스팬의 `x-amz-cf-id` 헤더와 같은 값이다.

ALB 가 대상에 닿지 못하면 처리 시간 필드에 `-1` 을 쓰는데, 이 값은 비워 둔다. `-` 로 찍힌 필드도 속성에서 뺀다. 시각은 float 를 거치지 않고 정수로만 나노초를 계산한다. float 로 곱하면 마이크로초 아래가 어긋난다.

### 개인정보가 될 만한 것은 보내지 않는다

쿼리 문자열, 쿠키, User-Agent, Referer 는 보내지 않는다. 토큰이나 개인정보가 섞일 수 있고 지연과 오류를 분석하는 데 필요 없다. 경로는 `urlsplit` 으로 쿼리를 잘라 낸 것만 쓴다. 사용자 IP 는 CloudFront 로그에서만 IPv4 /24, IPv6 /48 대역으로 줄여 보낸다. ALB 로그의 클라이언트 IP 는 CloudFront 엣지 주소라 아예 보내지 않는다. 대상 그룹은 ARN 대신 이름만 남겨 계정 ID 가 로그에 들어가지 않게 한다.

### 파일을 통째로 풀지 않는다

평소 파일은 수백 KB 지만 부하 시험 중에는 ALB 노드 하나의 5분 파일이 수십만 줄, 풀면 100 MB 를 넘는다. 이걸 메모리에 다 풀면 256 MiB 함수가 죽고, 같은 파일에 섞인 실제 사용자 로그까지 잃는다. 그래서 압축을 1 MiB 씩 풀어 줄 단위로 생성기로 흘리고, 레코드는 500줄씩 보낸다. 메모리는 파일 크기가 아니라 읽기 단위와 묶음 크기로 정해진다.

대가로 시간이 걸린다. 버리는 줄도 압축은 풀고 읽어야 하므로 함수 제한 시간을 300초로 넉넉히 둔다. 로컬에서 30만 줄이 1.4초였지만 256 MiB Lambda 는 CPU 가 작다.

### 보내기 전에 압축이 성한지 먼저 본다

압축된 원본(수십 MB 이하)은 먼저 다 받아 두고, 끝까지 한 번 풀어 CRC 와 길이를 검사한 뒤에 보내기 시작한다(`check_gzip`). 읽다가 중간에 깨진 것을 발견하면 이미 보낸 묶음이 재시도 때 다시 들어가 중복되기 때문이다. 같은 파일을 두 번 푸는 비용을 내고 중복을 피한다.

### 부하 시험 줄은 파싱 전에 버린다

부하 시험 도구(nova-loadtest)는 모든 요청의 User-Agent 를 `nova-loadtest/<시험 ID>` 로 고정한다. 이 정보는 k6 결과와 겹치고, 시험 중에는 로그 대부분이 이 줄이라 그대로 보내면 Loki 수집 한도를 넘긴다. 그래서 파싱하기 전에 버리고 버린 줄 수(`loadtest_skipped`)만 실행 로그에 남긴다.

ALB 는 `shlex` 가 무거워서 그 전에 `' "nova-loadtest/'` 문자열이 줄에 있는지로 거른다. URL 안의 따옴표와 공백은 인코딩되어 있어서 이 패턴은 User-Agent 필드에서만 나온다. 경로에 `nova-loadtest/` 가 들어간 실제 요청은 남는지 단위 시험이 확인한다. CloudFront 는 User-Agent 를 URL 인코딩하지만 이 문자열에는 인코딩되는 글자가 없어 그대로 비교한다.

User-Agent 는 누구나 흉내 낼 수 있으므로 이 필터는 로그 양을 줄이는 용도일 뿐이다. WAF 예외는 별도의 비밀 헤더로 건다([edge](aws-edge)).

### 실패를 어디까지 다시 보내나

| 상황 | 처리 |
|---|---|
| 네트워크 오류, 타임아웃, 5xx, 429 | 함수 안에서 3번까지 다시 보낸다 |
| 그 밖의 4xx | 다시 보내도 같으므로 바로 예외 |
| 200 이지만 `partialSuccess.rejectedLogRecords` 가 있음 | 다시 보내지 않고 거절 수만 기록 |
| 응답 본문이 비었거나 JSON 이 아님, 4 MiB 초과 | 받았는지 알 수 없으므로 실패로 본다 |
| 함수 안 재시도까지 실패 | 예외를 던져 Lambda 비동기 재시도(2회)에 맡기고, 그것도 실패하면 실패 큐로 |

부분 거절을 다시 보내지 않는 이유는 이미 받아들인 레코드가 중복되기 때문이다. 다 받았을 때 게이트웨이는 `{"partialSuccess":{}}` 를 돌려주므로, 빈 본문은 정상으로 취급하지 않는다.

Lambda 재시도는 파일 단위다. 파일 중간 묶음에서 실패하면 앞 묶음은 이미 Loki 에 있어서 재시도나 수동 재전송 때 그 부분이 두 번 들어갈 수 있다. 줄마다 멱등 키를 두는 대신 이 중복을 받아들였다.

### 알 수 없는 줄은 조용히 건너뛴다

ALB 는 접근 로그를 켤 때 `ELBAccessLogTestFile` 같은 시험 파일을 쓰므로 `type` 이 `http`, `https`, `h2`, `grpcs`, `ws`, `wss` 가 아닌 줄은 건너뛴다. 따옴표가 맞지 않아 나눌 수 없는 줄, `#Fields:` 헤더가 나오기 전의 CloudFront 줄도 버린다. `alb/`, `cloudfront/` 가 아닌 키가 들어오면 `{"skip": key}` 만 찍고 넘어간다.

## 실행 로그 읽기

파일 하나를 처리할 때마다 CloudWatch Logs 에 JSON 한 줄을 남긴다.

```json
{"key": "alb/AWSLogs/.../x.log.gz", "source": "alb", "records": 1200, "rejected": 0, "loadtest_skipped": 3000}
```

`records` 는 보낸 레코드, `rejected` 는 게이트웨이가 거절한 수, `loadtest_skipped` 는 버린 부하 시험 줄 수다. 부분 거절이 있으면 `{"rejected": n, "message": ...}` 줄이 따로 나온다.

## 테스트

저장소 루트에서 표준 라이브러리만으로 돈다. boto3 와 `OTLP_ENDPOINT` 는 테스트 파일이 가짜로 채운다.

```bash
python -m unittest discover -s functions/edge-logs/tests
```

[`tests/test_handler.py`](https://github.com/Grandis-2/nova-infra/blob/main/functions/edge-logs/tests/test_handler.py) 가 확인하는 것:

- ALB, CloudFront 필드 변환과 쿼리 제거, 대상에 닿지 못한 줄, 요청이 아닌 줄 건너뛰기
- 나노초 시각과 속성 타입, 키 접두사로 출처 고르기
- 부분 거절 수 세기와 형식이 다른 응답을 실패로 보기
- 부하 시험 User-Agent 줄 버리기(경로에 같은 글자가 있는 줄은 남기기)
- 큰 압축 파일 스트리밍, 1 MiB 경계에 걸친 줄, 깨진 gzip 이면 아무것도 보내지 않기

로그 줄은 형식만 실제와 같고 값은 지어낸 것이다. 테스트를 돌리는 CI 는 이 저장소에 없으므로 코드를 고치면 직접 돌린다. 코드를 바꾼 PR 은 Atlantis 가 lambda 스택을 plan 하고, apply 하면 새 zip 이 올라간다.

## 운영 메모

- 함수 메모리와 제한 시간, 묶음 크기는 [`edge_logs.tf`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/lambda/nova_apnortheast2/edge_logs.tf)에서 바꾼다. 묶음을 키우면 요청 수는 줄지만 중간 실패 때 중복되는 양이 는다.
- 실패 큐에 쌓인 이벤트를 다시 보내는 방법은 [Lambda](aws-lambda#실패한-이벤트-다시-보내기)에 있다. 한 시간이 넘은 로그는 Loki 가 받지 않는다.
- 레코드 속성은 Loki 에서 structured metadata 가 된다. 새 필드를 더하기 전에 개인정보가 섞이지 않는지 보고, 게이트웨이 마스킹 규칙([LGTM](monitoring-lgtm))도 함께 확인한다.
