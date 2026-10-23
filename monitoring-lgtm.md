# LGTM 관측 스택

`terraform/aws/monitoring/lgtm/nova_apnortheast2` 는 nova 의 로그, 트레이스, 지표, 프로파일을 모으는 Grafana LGTM 스택을 직접 띄운다. 세 덩어리로 나뉜다. 앱이 보낸 데이터를 받아 가공하는 **OTel 게이트웨이**(Fargate), 브라우저에서 오는 데이터를 받는 **브라우저 수집기**(Fargate), 그리고 Loki · Tempo · Mimir · Pyroscope · Grafana 를 한 태스크로 묶어 EC2 한 대에서 돌리는 **obs** 다. 셋 다 관측 전용 ECS 클러스터 `nova-prod-observability` 에서 돈다. 대시보드와 경보 규칙도 이 스택의 `config/` 에 파일로 들어 있다.

## 한눈에 보기

| 항목 | 값 |
|---|---|
| obs 호스트 | EC2 `t4g.large` 1대(ARM, ASG 1대, CPU 크레딧 unlimited). 평소 크기는 `t4g.medium` 이고, 부하 시험 기간이라 키워 두었다. 인스턴스는 [ECS](aws-ecs) 스택이 만든다 |
| obs 데이터 디스크 | EBS gp3 100 GiB, 인스턴스와 따로 산다. `/data/obs` 아래 저장소마다 디렉터리 하나 |
| obs 태스크 | 2 vCPU, 메모리 7,168 MiB(평소 3,584), `desired_count = 1` |
| obs 컨테이너 | config-init, otel-collector(긁기 전용), loki 3.7.8, tempo 2.10.8, mimir 3.2.2, grafana 12.4.12, mysqld-exporter, pyroscope 2.4.0, pyroscope-ingest(nginx) |
| OTel 게이트웨이 | Fargate ARM 1 vCPU · 4 GiB(평소 0.5 vCPU · 2 GiB), 1개, 롤링 배포 |
| 브라우저 수집기 | Fargate ARM 0.25 vCPU · 512 MiB, 1~3개(CPU 60% 대상 추적) |
| 보존 | 로그 90일 · 트레이스 14일 · 지표 90일(S3), 프로파일 7일(EBS) |
| S3 만료(안전망) | loki 버킷 100일, tempo 버킷 30일, mimir 버킷 만료 없음 |
| 수집 한도 | Mimir 활성 시계열 150,000 · 초당 샘플 10,000(버스트 200,000), Loki 스트림 5,000 · 4 MB/s(버스트 6) |
| 접속 | `https://grafana.<도메인>`, CloudFront → ALB(Cognito 로그인) → Grafana(같은 풀로 OAuth) |
| 경보 | Grafana 관리 경보 23개(일반 17, SLO 6), 기록 규칙 12개. SNS → Chatbot → Slack |

## 데이터 흐름

```mermaid
flowchart LR
  app["앱 태스크<br/>OTel Java 에이전트"] -- "OTLP 4317/4318<br/>otel-gateway" --> gw
  lambda["엣지 로그 Lambda"] -- "OTLP HTTP<br/>otel-ingest:4318" --> gw
  browser["브라우저 (Faro)"] -- "rum.도메인/collect" --> rum["브라우저 수집기<br/>Fargate"]
  rum -- "OTLP HTTP" --> gw
  subgraph gw["OTel 게이트웨이 (Fargate)"]
    direction TB
    p1["memory_limiter<br/>리소스 허용 목록<br/>마스킹"]
    p2["spanmetrics · servicegraph<br/>(샘플링 전 모든 스팬)"]
    p3["tail sampling"]
  end
  subgraph obs["obs 태스크 (EC2 1대)"]
    loki["Loki"]
    tempo["Tempo"]
    mimir["Mimir"]
    ingest["pyroscope-ingest<br/>(POST /ingest 만)"] --> pyro["Pyroscope"]
    col["Collector<br/>(LGTM · MySQL · 호스트 긁기)"] --> mimir
    graf["Grafana"]
  end
  app -- "프로파일<br/>pyroscope:4040" --> ingest
  gw -- "로그" --> loki
  gw -- "트레이스" --> tempo
  gw -- "지표" --> mimir
  loki & tempo & mimir --> s3[("S3")]
  pyro --> ebs[("데이터 EBS")]
  graf -. "조회" .-> loki & tempo & mimir & pyro
  graf -. "조회" .-> cw["CloudWatch"]
  graf -- "경보" --> sns["SNS → Chatbot → Slack"]
```

게이트웨이와 obs 사이, 앱과 게이트웨이 사이는 모두 ECS Service Connect 이름(`otel-gateway`, `loki`, `tempo-otlp`, `mimir`, `pyroscope`)으로 잇는다. obs 보안 그룹은 Loki 3100 · Tempo 14317 · Mimir 9009 를 게이트웨이 보안 그룹에만 열고, 앱에는 프로파일 수신 포트 4041 만 연다. 예외로 Mimir 9009 는 [부하 시험](aws-loadtest) 컨트롤러에도 열려 있다.

## 설계 결정

### 저장소는 EC2 한 대에 한 태스크로 둔다

다른 서비스는 모두 Fargate 인데 obs 만 EC2 에 둔다. Loki · Tempo 의 WAL, Mimir 의 TSDB head, Grafana DB, Pyroscope 메타스토어(raft)는 재시작해도 남는 디스크에 있어야 한다. Fargate 디스크는 태스크와 함께 사라진다. 그래서 EC2 한 대에 EBS 를 따로 붙이고, 인스턴스가 죽으면 ASG 가 새로 띄워 같은 볼륨을 다시 붙인다. 볼륨은 `prevent_destroy` 이고 스냅샷은 두지 않는다. 디스크를 잃어도 사라지는 것은 아직 S3 로 올라가지 않은 최근 데이터와 Grafana 화면에서 손으로 만든 것뿐이기 때문이다.

다섯 저장소를 모두 단일 바이너리로 띄우고, 링(ring)은 모두 메모리에 둔다. 한 대뿐이라 memberlist 로 다른 노드를 찾을 일이 없다. 한 태스크라 컨테이너들이 localhost 를 같이 쓰므로, 포트가 겹치지 않게 `obs_ports` 한곳에서 정한다. Tempo 의 OTLP 수신을 기본값 4317 이 아니라 14317 로 둔 것도 Collector 와 헷갈리지 않게 하려는 것이다.

대가는 배포할 때마다 obs 가 몇 분 멈춘다는 점이다. 한 호스트의 디렉터리를 두 태스크가 같이 쓰면 안 되므로 `minimum_healthy_percent = 0`, `maximum_percent = 100` 으로 옛 태스크를 먼저 내린다. 이 공백은 아래 게이트웨이가 메운다.

메모리는 컨테이너마다 한도를 정하고, Go 프로세스에는 한도의 90% 를 `GOMEMLIMIT` 로 준다. 한도에 다가가면 OOM 으로 죽는 대신 GC 를 더 자주 돌려 버틴다. 평소 한도(합계 3,376 MiB)는 7일 동안 잰 최대 RSS 의 1.4~2.5배로 잡았다. 부하 시험 기간에는 부하에 따라 커지는 Tempo · Loki · Mimir 에 더 줘서 합계 6,256 MiB 를 쓴다. 태스크 메모리가 인스턴스보다 크면 새 태스크를 놓을 곳이 없어 obs 가 멈추므로, 작업 정의의 `precondition` 이 "인스턴스 메모리 − 512 MiB" 안에 드는지 확인한다.

컨테이너는 모두 리눅스 권한을 버리고(`drop = ["ALL"]`), 죽으면 태스크 전체를 내리지 않고 그 컨테이너만 다시 띄운다(`restartPolicy`). Loki, Tempo, Mimir 는 정상 종료 때 메모리에 든 데이터를 S3 로 올리고 내려가도록 `stopTimeout` 을 120초 준다.

### 받는 쪽은 게이트웨이로 따로 뺀다

데이터를 받는 Collector 가 obs 안에 있으면, obs 를 재배포하는 몇 분 동안 앱이 보낸 데이터를 모두 잃는다. 그래서 앱의 OTLP 는 별도 Fargate 서비스인 게이트웨이가 받는다. 게이트웨이는 obs 가 멈춘 동안 내보낼 곳마다 128 MiB 짜리 메모리 전송 큐에 쌓아 두고, 5초에서 30초 간격으로 최대 15분까지 다시 보낸다. Mimir 는 이렇게 늦게, 순서가 섞여 도착하는 샘플을 버리지 않도록 `out_of_order_time_window: 30m` 을 둔다.

디스크 큐(`file_storage`)는 쓰지 않는다. Fargate 디스크는 게이트웨이 태스크가 교체될 때 같이 사라지므로, 디스크 큐가 지켜 주는 것은 결국 obs 재배포 동안뿐이다. 그 정도는 메모리 큐로 충분하다. Spot 도 쓰지 않는다. 회수되면 다음 태스크가 뜰 때까지 모든 수집이 멈추기 때문이다.

게이트웨이는 대수를 늘려 키울 수 없다. tail sampling 은 한 트레이스의 스팬이 모두 같은 Collector 에 와야 제대로 고르는데, 여러 대로 나누면 스팬이 갈라진다. 그래서 크기(vCPU, 메모리)로만 키우고, 메모리를 바꾸면 `memory_limiter`(한도의 75%, 그 4분의 1 을 순간 여유)도 같은 비율로 바꾼다. 롤링 배포 중 두 태스크가 겹치는 1~2분은 한 트레이스가 둘로 나뉘어 샘플링 결정이 어긋날 수 있는데, 이것은 받아들였다.

ECS 밖의 송신자(엣지 로그 Lambda)는 Service Connect 이름을 풀 수 없다. 그래서 같은 네임스페이스에 게이트웨이 태스크 IP 를 가리키는 A 레코드 `otel-ingest`(TTL 10초)를 따로 등록한다.

설정은 `gateway/collector.yaml` 내용을 그대로 환경 변수 `COLLECTOR_CONFIG` 로 넣는다(`--config=env:COLLECTOR_CONFIG`). S3 에서 받아 올 필요도, 그 권한을 줄 태스크 역할도 없고, 설정이 바뀌면 작업 정의가 바뀌어 재배포된다.

### 지표는 샘플링하기 전에, 저장은 샘플링한 뒤에

트레이스는 일부만 저장한다. 저장된 트레이스로 요청 수와 지연을 세면 오류와 느린 요청이 실제보다 많게 나온다. 그래서 게이트웨이는 트레이스를 두 갈래로 나눈다.

- **APM 갈래**(`traces/apm`): 샘플링 전 모든 스팬으로 `spanmetrics`(경로별 호출 수 · 지연 히스토그램)와 `servicegraph`(서비스, DB, 큐, 외부 호출 사이 간선)를 만든다. INTERNAL 스팬, `/actuator` 헬스체크 서버 스팬, 오류 없이 끝난 SQS 롱폴링(`ReceiveMessage`)은 여기서 뺀다. 롱폴링 스팬의 길이는 메시지를 기다린 시간이라 나가는 호출 시간을 부풀린다.
- **저장 갈래**(`traces/sampled`): tail sampling 을 거쳐 Tempo 에 저장한다.

tail sampling 은 트레이스가 끝나기를 10초 기다린 뒤 정한다. 헬스체크와 빈 롱폴링이 든 트레이스는 먼저 버린다. 몇 초마다 생겨 저장량의 대부분을 차지하는데 볼 일이 없다. 그 뒤 오류(ERROR)가 있는 트레이스와 1초 넘은 트레이스는 모두 남기고, 나머지는 10% 만 남긴다. 앱은 모두 보낸다(`parentbased_always_on`). 앱에서 10% 로 자르면 버려진 90% 안의 오류 트레이스를 다시 찾을 방법이 없어서다. 결정을 기다리는 트레이스는 메모리에 최대 5만 건까지 두고, 넘으면 오래된 것부터 결정 없이 버린다.

Tempo 쪽에는 `local-blocks` 프로세서를 켜서 TraceQL 지표 쿼리(`{...} | rate()`)를 쓸 수 있게 했다. 샘플링 뒤의 스팬으로 계산한 값이라 비율과 모양을 비교하는 데만 쓰고, 정확한 수는 span metrics 로 본다. 한 번에 조회할 수 있는 구간(`query_frontend.metrics.max_duration`)은 48시간이다. 기본값 3시간은 대시보드 기본 범위(6시간)보다 짧아 패널이 실패하고, 더 길게 열면 한 태스크가 읽어야 하는 S3 블록이 너무 많아진다.

### 카디널리티는 남길 것을 고르는 방식으로 지킨다

시계열과 Loki 스트림 수가 곧 메모리와 비용이다. 게이트웨이에 몇 겹의 장치를 둔다.

- **리소스 속성 허용 목록**(`transform/resource-allowlist`): 버릴 것을 적지 않고 남길 것만 적는다. `service.name`, `service.version`, `service.namespace`, `service.instance.id`, `deployment.environment(.name)`, `host.name` 과 k8s 몇 개다. `process.pid` 나 `process.command_args` 는 재시작마다 바뀌고 조회에 쓰지 않는다. `aws.ecs.*` 는 태스크 ARN 에 계정 ID 가 들어 있어 넣지 않았다. 로그, 트레이스, 지표에 같은 목록을 쓴다.
- **Loki 인덱스 라벨**: Loki 는 기본 승격 목록을 끄고(`ignore_defaults: true`) 서비스와 환경 속성 6개만 인덱스 라벨로 올린다. 나머지 리소스 속성과 로그 속성(`trace_id` 포함)은 structured metadata 로 들어간다. 조회는 그대로 되면서 스트림은 늘지 않는다.
- **`uri` 쿼리 떼기**(`transform/metric-uri`): Spring HTTP 인터페이스는 목록 쿼리 파라미터를 원소 수만큼 펼친 템플릿을 `uri` 태그에 넣는다. 원소 수마다 시계열이 생기고, 2,048자를 넘으면 Mimir 가 그 시계열을 거부한다. 경로만 남기고, 같은 라벨이 된 데이터 포인트는 하나로 합친다(카운터 · 히스토그램은 더하고 `.max` 는 큰 쪽). 합치지 않으면 따로 쌓인 누적값들이 한 시계열에 번갈아 들어가 `rate()` 가 틀어진다.
- **안 쓰는 지표 버리기**: HTTP 요청 · 응답 본문 크기 히스토그램은 지연 히스토그램만큼 시계열이 늘어 버린다. [부하 시험](aws-loadtest)의 k6 지표는 판정에 쓰지 않는 내장 Trend 를 버리고, 데이터 포인트 속성을 정해진 10개로 줄이며, `tags.name` 을 빠뜨려 URL 원문이 들어오면 `(unnamed)` 하나로 모은다. 시계열 수를 지키는 1차 책임은 k6 스크립트에 있고, 이것은 실수했을 때의 안전망이다.
- **span metrics 상한**: 태스크(`service.instance.id`)가 아니라 서비스 단위로 묶고, 라벨 조합이 2,000 개를 넘으면 넘친 몫은 `otel_metric_overflow="true"` 시계열 하나로 모은다. 차원에는 HTTP 상태, DB 종류, 메시징 종류만 더한다.
- **Mimir 라벨 승격**: OTLP 리소스 속성 중 `service.namespace`, `deployment.environment` 만 시계열 라벨로 올리고 나머지는 `target_info` 에만 남긴다.

마지막 안전망은 저장소 한도다. Mimir 시계열 150,000, Loki 스트림 5,000 을 넘으면 새 데이터를 버린다. 버리기 전에 알 수 있도록 사용률이 70% 를 넘으면 경보(`obs-cardinality-limit`)가 울리고, 실제로 버리면 `obs-storage-rejects` 가 울린다. 이 경보 식에 한도 숫자가 그대로 들어 있어서, 한도를 바꾸면 `rules.yaml` 도 같이 고쳐야 한다.

### 개인정보는 저장하기 전에 지운다

Grafana 든 Loki API 든, 어떤 경로로 읽어도 원문이 없게 하려고 게이트웨이에서 저장 전에 지운다. 되돌릴 수 없다. 1차 방어는 앱이 애초에 남기지 않는 것이고, 이것은 안전망이다.

| 대상 | 지우는 것 |
|---|---|
| 로그 본문, 로그 속성 | MySQL `Duplicate entry '<값>' for key` 의 값, 이메일(URL 인코딩 포함), `+82` · `0082` 국제 형식과 010 · 011 · 016~019 국내 휴대전화 번호 |
| 스팬 속성, 스팬 이벤트, 상태 메시지 | 위와 같은 패턴 |
| URL 쿼리 | `url.query`, `url.full`, `http.url`, `http.target` 의 값만 통째로 지우고 이름은 남긴다 |
| 엣지 요청 ID 헤더 | `x-amz-cf-id` 는 CloudFront 형식일 때만, `x-amzn-trace-id` 는 `Root=1-...` 부분만 남긴다. 클라이언트가 같은 이름의 헤더를 보내면 그대로 들어올 수 있기 때문이다 |

전화번호 패턴은 앞뒤가 16진수 문자가 아니어야 걸리게 했다. UUID 나 trace ID 의 일부가 전화번호로 지워지지 않게 하려는 것이다. 대가로 `phone010...` 처럼 16진수 글자(a~f) 바로 옆에 붙은 번호는 걸리지 않는다. 맵이나 목록 속성 안에 중첩된 값도 보지 않는다(`replace_all_patterns` 는 한 단계만 본다). SQL 리터럴은 에이전트가 이미 `?` 로 바꿔 보낸다.

브라우저 수집기는 공개 입구라서 한 겹 더 거른다. Faro 의 앱 이름이 프런트 것이 아니면 버리고(누구나 보낼 수 있어 Loki 의 서비스 라벨을 지킨다), URL 의 쿼리와 해시를 지운다. 결제 콜백의 `paymentKey` 나 카카오 로그인 `code` 가 여기 들어 있다. 허용 출처에는 Vercel 미리보기(`*.vercel.app`)를 넣지 않았다. 누구나 띄울 수 있는 주소이기 때문이다.

### 프로파일은 EBS 에 7일만, 앱에는 올리기만 연다

Pyroscope 는 진단용 단기 보존이라 S3 를 쓰지 않고 데이터 EBS 에 7일 둔다. v2 메타스토어(raft)가 어차피 디스크에 있어야 한다.

Pyroscope 의 4040 포트는 수신과 조회 API 를 함께 낸다. 앱이 여기에 직접 닿으면 Grafana 인증 없이 다른 서비스의 프로파일을 읽을 수 있다. 그래서 같은 태스크에 nginx(`pyroscope-ingest`, 4041)를 두고 `POST /ingest` 만 넘기며 나머지는 403 으로 막는다. Service Connect 별칭 `pyroscope:4040` 은 이 4041 로 이어지고, obs 보안 그룹도 앱에는 4041 만 연다.

### 설정은 S3 로 배포하고, 파일 해시로 재배포한다

`config/` 아래 파일(Loki, Tempo, Mimir, Pyroscope, obs Collector, nginx 설정과 Grafana 프로비저닝, 대시보드 JSON)을 `aws_s3_object` 로 `obs-config` 버킷의 `lgtm/` 접두사에 올린다. `.md` 파일은 올리지 않는다. 태스크가 시작하면 `config-init` 컨테이너(aws-cli)가 이 접두사를 태스크 볼륨으로 받아 오고, 나머지 컨테이너는 이것이 성공해야 뜬다.

모든 파일 내용의 해시를 `OBS_CONFIG_HASH` 환경 변수로 작업 정의에 넣는다. 값 자체는 아무도 쓰지 않는다. 설정이 바뀌면 작업 정의가 바뀌고, 그래서 apply 가 곧 재배포가 된다. 서비스는 `depends_on` 으로 S3 업로드를 기다리므로 새 태스크는 언제나 새 설정을 받는다.

설정 버킷을 loki 버킷의 접두사로 두지 않은 이유는 수명주기 때문이다. loki 버킷은 100일 만료가 있어서, 100일 동안 안 바뀐 설정 파일이 지워진다. 게이트웨이와 브라우저 수집기 설정은 `config/` 밖(`gateway/`, `rum/`)에 두고 환경 변수로 넣으므로 obs 의 해시에 들지 않는다. 게이트웨이 설정을 고쳐도 obs 는 재배포되지 않는다.

### Grafana 는 모두 파일로 프로비저닝한다

`GF_PATHS_PROVISIONING=/config/grafana/provisioning` 으로 S3 에서 받은 디렉터리를 읽는다.

- **대시보드**(`dashboards/nova.yaml`): `config/grafana/dashboards/<폴더>/*.json` 을 60초마다 읽는다. 하위 디렉터리 이름이 Grafana 폴더가 된다(`foldersFromFilesStructure`). `allowUiUpdates: false` 라 화면에서 고쳐도 저장되지 않고, 파일을 지우면 대시보드도 지워진다. 파일 목록이 곧 대시보드 목록이다. 로그인하면 개요 대시보드가 첫 화면이다. 각 대시보드를 읽는 법은 [Grafana 대시보드](monitoring-dashboards)에 있다.
- **데이터소스**: Loki(기본), Mimir, Tempo, Pyroscope, CloudWatch 다섯 개이고 모두 `editable: false` 다. 주소는 컨테이너 환경 변수(`LOKI_URL` 등, 모두 localhost)로 넣는다. AWS 관리형 서비스(SQS, ElastiCache, ECS, ALB, CloudFront)의 지표는 exporter 로 다시 긁지 않고 CloudWatch 데이터소스로 바로 읽는다. 자격 증명은 태스크 역할이다.
- **신호 사이 이동**: 데이터소스 설정에 서로 넘어가는 길을 넣었다.
  - 로그 → 트레이스: structured metadata `trace_id` 로 Tempo 링크를 만든다. 엣지 접근 로그에는 trace ID 가 없어서 CloudFront 요청 ID, ALB 트레이스 ID 로 같은 값을 가진 앱 스팬을 TraceQL 로 찾는다. 브라우저 로그는 본문의 `traceID=` 를 쓴다.
  - 트레이스 → 로그: 같은 `service_name` 스트림에서 같은 `trace_id` 를 앞뒤 5분 안에서 찾는다.
  - 트레이스 → 프로파일: 스팬이 돌던 동안의 CPU 플레임 그래프로 간다. 프로파일을 켠 서비스에만 데이터가 있다.
  - 지표 → 트레이스: 히스토그램의 exemplar 를 누르면 Tempo 로 간다.
  - 서비스 맵: Tempo 데이터소스의 `serviceMap` 이 Mimir 의 `traces_service_graph_*` 를 읽는다.
- **플러그인**: Drilldown 앱 네 개(트레이스, 로그, 지표, 프로파일)는 기동 때 grafana.com 에서 받는다. 재배포마다 버전이 바뀌지 않게 `GF_PLUGINS_PREINSTALL` 에 버전을 고정한다. 플러그인 관리 화면, 사용 통계 전송, 업데이트 확인, 뉴스 피드는 끈다.
- **경보**: `alerting/` 의 `notify.yaml`(알림 경로), `rules.yaml`(일반 경보), `slo.yaml`(SLO 기록 규칙과 경보).

### 경보

경보 규칙은 Grafana 관리 경보다. 질의는 대부분 Mimir(PromQL)이고 프런트 경보 둘만 Loki(LogQL)다. 1분마다 평가한다. 트래픽이 없어 질의가 비면(NoData) 정상으로 보고, 질의 자체가 실패하면 Error 상태로 따로 알린다. 모든 경보에 `runbook_url` 로 README 의 "경보 대응" 항목을 걸어 둔다.

| 경보 | 기준 | 등급 |
|---|---|---|
| 서비스 지표 끊김 | 지난 1시간 안에 지표를 보내던 서비스가 5분 넘게 조용함 | critical |
| JVM 힙 사용률 | 힙이 한도의 90% 초과 10분 | warning |
| 메시지 처리 오류율 | 큐별 컨슈머 스팬 오류율 > 5% 10분 | warning |
| 포기한 예약 동기화 작업 | `preorder_sync_dead_letter` > 0 | warning |
| 회차 증설 실패 | 10분 동안 최소 대수 변경 실패 3번 이상 | warning |
| 프런트 JS 오류 급증 | 15분 30건 초과이면서 지난주 같은 시각의 3배 초과 | warning |
| 프런트 LCP 악화 | 30분 LCP p75 > 4초(측정 30건 이상) | warning |
| MySQL 수집 끊김 | `mysql_up` < 1 5분 | critical |
| MySQL 연결 사용률 | `max_connections` 의 80% 초과 10분 | warning |
| MySQL 오래 도는 쿼리 | 같은 상태 쿼리의 실행 시간 합 > 60초 2분 | warning |
| obs 수집 실패 | Collector 의 거부 · 전송 실패 > 0 10분 | warning |
| obs 저장소 거부 | Loki · Tempo · Mimir 가 버린 데이터 > 0 10분 | warning |
| obs 저장 한도 근접 | Mimir 시계열 · Loki 스트림이 한도의 70% 초과 15분 | warning |
| obs 디스크 사용률 | obs 호스트 루트 · 데이터 디스크 80% 초과 15분 | warning |
| Loki 수집량 급증 | 1시간 수집량이 지난주 같은 시각의 3배 초과(10 KB/s 이상일 때) 30분 | warning |
| APM 지표 라벨 조합 넘침 | overflow 시계열이 생김 | warning |
| 게이트웨이 전송 큐 적체 | 전송 큐가 50% 넘게 참 10분 | warning |

obs 자신의 생존은 Grafana 로 보지 않는다. obs 가 죽으면 Grafana 경보도 같이 죽기 때문이다. obs 태스크 0개(10분, 배포 때 옛 태스크를 먼저 내리므로 길게), obs CPU 크레딧 잔량 < 20(15분), 게이트웨이 0개(5분), 브라우저 수집기 0개는 CloudWatch 경보로 걸어 [CloudWatch 경보](monitoring-cloudwatch)와 같은 토픽으로 보낸다. obs CPU 는 unlimited 모드라 크레딧이 바닥나도 느려지지 않고 초과분이 과금된다. 그래서 크레딧 경보는 "인스턴스 종류를 올릴 때가 됐다" 는 신호다.

### SLO 와 소진 속도 경보

서비스(`job`)마다 30일 창의 SLO 두 개를 둔다. 목표값은 예시로 둔 기본값이고, 서비스별 값은 팀과 정한다.

| SLO | 목표 | 오류 예산 |
|---|---|---|
| 가용성 | 5xx 가 아닌 응답 99.9% | 0.1% |
| 응답 시간 | 요청의 95% 가 0.5초 안 | 5% |

0.5초는 히스토그램 버킷 경계라 근사 없이 셀 수 있다. 헬스체크(`/actuator`)는 둘 다에서 빼고, 응답 시간에서는 SSE 연결(`/api/v1/notifications/stream`)도 뺀다. 연결이 길게 열려 있는 것이 정상이기 때문이다.

**기록 규칙**: 요청 수, 5xx 수, 0.5초 초과 수의 초당 값을 5분, 30분, 1시간, 6시간 창으로 1분마다 미리 계산해 Mimir 에 쓴다(`nova:http_requests:rate5m` 등 12개). Grafana 관리 기록 규칙(`targetDatasourceUid: mimir`)이다. 경보와 SLO 대시보드가 이것을 읽으므로 매번 6시간 창을 다시 계산하지 않는다.

**소진 속도 경보**: 긴 창과 짧은 창이 모두 넘을 때만 울리는 다중 창 방식이다. 긴 창만 보면 문제가 끝난 뒤에도 한참 울려 있고, 짧은 창이 있으면 문제가 끝나는 대로 해소된다.

| 등급 | 창 | 소진 속도 | 의미 | 가용성 기준 | 응답 시간 기준 |
|---|---|---|---|---|---|
| critical | 1시간 & 5분, 2분 지속 | 14.4배 | 이틀 안에 30일 예산을 다 쓴다 | 5xx 비율 > 1.44% | 0.5초 초과 > 72% |
| warning | 6시간 & 30분, 15분 지속 | 6배 | 닷새 안에 다 쓴다 | 5xx 비율 > 0.6% | 0.5초 초과 > 30% |

긴 창의 요청이 1시간에 60건(초당 0.0167)이 안 되면 보지 않는다. 몇 건의 오류로 비율이 튀어 울리는 것을 막는다.

**평소 대비 경보**: SLO 로 잡히지 않는 이상도 두 개 본다. 기준선은 지난 3주 같은 요일 · 같은 시각 값의 가운데 값(`offset 1w · 2w · 3w` 의 quantile 0.5)이다. 평균 대신 가운데 값을 쓰는 것은 한 주에만 튄 값(부하 시험 등)이 평소가 되지 않게 하려는 것이고, 3주치가 모두 있을 때만 본다. 기록 규칙이 쌓이기를 기다리지 않도록 원본 HTTP 지표(90일 보존)로 계산한다.

- **요청 급감**: 최근 30분 요청이 기준선의 30% 아래로 20분. 평소 30분에 300건 넘게 오는 서비스만 본다. 앞단(CloudFront, WAF, ALB) 차단이나 클라이언트 문제를 먼저 의심한다.
- **응답 시간 급증**: 최근 30분 P99 가 기준선의 2배를 넘고 0.5초 이상인 상태가 15분.

### 알림 경로

Grafana 경보도 SNS 토픽 `nova-prod-alerts` 로 보낸다. CloudWatch 경보와 같은 토픽이라 Chatbot 설정을 새로 만들 필요가 없다. 태스크 역할에 `sns:Publish` 를 주고, 접속 정보에는 키를 두지 않는다.

Chatbot 은 SNS 메시지가 사용자 정의 알림 형식(JSON)일 때만 그대로 보여 준다. 그래서 Grafana 알림 템플릿이 그 JSON 을 손으로 만든다. 값 안의 `"` `\` 와 줄바꿈, 탭은 `chatbot.clean` 템플릿이 바꿔서 JSON 이 깨지지 않게 한다. 제목은 `[경보]` 또는 `[해소]` 에 경보 이름, job, 건수를 붙이고, 본문에는 경보마다 요약과 "대응 순서" 링크를 넣는다.

알림은 경보 이름과 `job`(서비스)으로 묶어, 같은 서비스에서 같은 경보가 여러 건 울려도 한 메시지로 온다. 첫 알림은 30초 모아서 보내고(`group_wait`), 묶음에 변화가 있으면 5분 간격으로(`group_interval`), 변화가 없으면 4시간마다 다시 보낸다(`repeat_interval`).

등급에 따라 받는 곳을 나눈다. critical 은 해소 알림도 보내고, warning 은 울릴 때만 보낸다(`chatbot-sns-warning`, `disableResolveMessage: true`). warning 마다 할 일 없는 해소 알림이 짝으로 따라와 채널이 시끄러웠기 때문이다.

### 인증은 ALB 의 Cognito 로그인과 Grafana OAuth 를 같은 풀로 잇는다

`grafana.<도메인>` 은 CloudFront → ALB 443 → 리스너 규칙 → Grafana 3000 으로 들어온다. 리스너 규칙(우선순위 1)은 Host 헤더와 원본 확인 헤더가 모두 맞아야 걸린다. 그래야 ALB 를 직접 부르는 요청이 CloudFront 를 우회하지 못한다. 규칙은 먼저 `authenticate-cognito` 로 [Cognito](aws-cognito) 로그인을 시키고(세션 8시간), 통과하면 Grafana 로 넘긴다. 인증서는 API 인증서가 기본인 리스너에 SNI 로 하나 더 붙인다.

Grafana 자체도 같은 풀로 Generic OAuth 로그인을 한다(PKCE, 자동 로그인). ALB 에서 이미 로그인했으므로 Cognito 가 비밀번호를 다시 묻지 않고 돌려보낸다. 사람 입장에서는 한 번 로그인한 것과 같다. 풀에 있는 사람만 오므로 첫 로그인 때 Grafana 사용자를 만들고(OAuth 가입 허용), 일반 가입은 막는다. 익명 접근도 끈다. 역할은 ID 토큰의 `cognito:groups` 로 정하고 로그인할 때마다 다시 맞춘다.

| Cognito 그룹 | Grafana 역할 |
|---|---|
| `grafana-admin` | Admin |
| `grafana-editor` | Editor |
| 그 밖 | Viewer |

비상용 `admin` 계정은 `/login?disableAutoLogin` 에서 로그인한다. 비밀번호는 Secrets Manager 에서 주입하며 최초 기동 때만 쓰인다. ECS Exec 포트 포워딩으로 3000 에 직접 붙는 길도 남아 있다.

Grafana 대상 그룹의 헬스체크는 느슨하게 둔다(30초 간격, 10번 실패, 약 5분). 대상이 unhealthy 가 되면 ECS 가 태스크를 내리는데, 이 태스크는 Loki, Tempo, Mimir 까지 같이 들고 있다. Grafana 가 잠깐 재시작한 것으로 관측 전체가 내려가면 안 된다.

### obs 자신과 DB 는 obs 안의 Collector 가 긁는다

obs 태스크 안의 Collector 는 앱 데이터를 받지 않고 긁기만 한다. 30초마다 LGTM 다섯 개와 자기 자신, mysqld_exporter 를 긁고, `hostmetrics` 로 obs 호스트의 CPU, 메모리, 디스크(루트와 데이터 EBS)를 읽어 Mimir 로 보낸다. 호스트의 `/` 를 읽기 전용으로 `/hostfs` 에 붙인다. LGTM 자체 지표는 전부 받으면 한가할 때도 약 7천 시계열이라, 대시보드와 경보가 쓰는 것만 남긴다. 게이트웨이의 자체 지표는 obs 가 긁을 수 없어서 게이트웨이가 30초마다 Mimir 로 직접 보낸다(`job="otel-gateway"`).

mysqld_exporter 는 [RDS](aws-rds) 원격 상태의 `db_address`, `db_port`, `exporter_username`, `exporter_secret_arn` 네 출력만 있으면 어느 DB 든 붙는다. `SHOW GLOBAL STATUS` 와 `VARIABLES` 외에 `performance_schema` 다이제스트(상위 SQL 100개), 메모리 이벤트, processlist(어느 계정이 연결을 쥐고 있나), InnoDB 지표(교착, 잠금 대기 시간 초과)를 켠다. TLS 는 앱과 같이 암호화만 하고 인증서는 검증하지 않는다.

이 지표들은 obs 를 재배포하는 동안 빈다. 긁을 대상도 같이 내려가기 때문이다.

## 다른 스택과의 연결

읽는 원격 상태:

| 스택 | 읽는 값 |
|---|---|
| [ECS](aws-ecs) | 관측 클러스터, obs 용량 공급자 · 서브넷 · ASG, 데이터 마운트 경로와 디렉터리 소유자, Service Connect 네임스페이스, ALB, 원본 확인 헤더 |
| [S3](aws-s3) | loki, tempo, mimir, obs-config 버킷 |
| [IAM](aws-iam) | obs 실행 · 태스크 역할, 공용 태스크 실행 역할 |
| [보안 그룹](aws-securitygroup) | obs, 게이트웨이, 브라우저 수집기 SG |
| [Secrets Manager](aws-secretsmanager) | Grafana admin 비밀번호 |
| [RDS](aws-rds) | mysqld_exporter 대상 · 계정 · 비밀 |
| [ACM](aws-acm) | Grafana · 수집 주소 도메인과 ALB 인증서 |
| [Cognito](aws-cognito) | 풀, ALB 클라이언트, Grafana 클라이언트 |
| [VPC](aws-vpc) | 앱 서브넷 (게이트웨이) |

원격 상태 말고도 SNS 토픽 `nova-prod-alerts`([CloudWatch 경보](monitoring-cloudwatch))와 obs 시작 템플릿(인스턴스 종류 확인용)을 이름으로 조회한다.

내보내는 값은 `obs_service_name` 과 `gateway_ingest_endpoint`(`http://otel-ingest.<네임스페이스>:4318`) 두 개다. 엣지 로그 Lambda([functions-edge-logs](functions-edge-logs))처럼 ECS 밖에서 보내는 쪽이 이 주소를 쓴다. 송신자 SG 를 게이트웨이 SG 4318 에 열어야 한다.

## 운영 메모

- **apply 순서**: securitygroup(게이트웨이 · 수집기 SG), ecs(obs 인스턴스, 데이터 디렉터리), [CloudWatch 경보](monitoring-cloudwatch)(SNS 토픽)가 먼저다. 게이트웨이와 브라우저 수집기는 SG 출력이 비어 있으면 만들지 않고, Pyroscope 는 ecs 의 데이터 디렉터리 목록에 `pyroscope` 가 있어야 띄운다.
- **설정을 고치면 obs 가 재배포된다**: `config/` 아래 어떤 파일을 고쳐도 해시가 바뀌어 obs 가 몇 분 멈춘다. 그동안 게이트웨이가 받아 둔다. obs 가 긁는 LGTM · MySQL · 호스트 지표는 그 구간이 빈다.
- **obs 크기 바꾸기**: 키울 때는 ecs 의 `obs_instance_type` 을 먼저, 줄일 때는 이 스택의 `obs_task_memory` 와 `obs_memory` 를 먼저 적용한다. 순서가 틀리면 precondition 이 막는다. 부하 시험이 끝나면 `t4g.medium`, 3,584 MiB, 평소 컨테이너 한도로 되돌린다.
- **게이트웨이 크기 바꾸기**: 메모리를 바꾸면 `gateway/collector.yaml` 의 `memory_limiter`(한도 75%, 순간 여유 그 4분의 1)를 같은 비율로 바꾼다. 평소 값은 1536 / 384 다. 게이트웨이를 다른 클러스터로 옮기면 서비스가 새로 만들어지고, 그동안 수집이 멈추며 앱 태스크를 다시 띄워야 이름이 풀릴 수 있다.
- **한도와 경보 식은 같이 바꾼다**: Loki `max_global_streams_per_user`(5000), Mimir `max_global_series_per_user`(150000)를 바꾸면 `rules.yaml` 의 `obs-cardinality-limit` 식에 들어 있는 숫자도 고친다. Loki 수집량 급증 경보 요약의 "4 MB/s" 도 마찬가지다.
- **대시보드는 JSON 을 고친다**: 화면에서 고친 것은 저장되지 않는다. 대시보드를 지우려면 파일을 지운다.
- **경보 규칙 템플릿**: 프로비저닝 파일은 환경 변수로 펼쳐지므로, `summary` 템플릿에 달러 기호를 쓰면 빈 값이 된다. `.Values`, `.Labels` 로 쓰고, 값은 식(reduce → threshold)의 B 를 찍는다.
- **Loki 삭제 API 는 꺼 둔다**: Loki 에는 인증이 없어서, 켜면 같은 망의 누구든 로그를 지울 수 있다. 보존 기간에 따른 삭제는 compactor 가 따로 한다.
- **보존 기간과 S3 만료**: `obs_retention` 은 S3 수명주기보다 짧아야 한다. 실제로 지우는 것은 Loki · Tempo · Mimir 의 compactor 이고 S3 만료는 안전망이다. mimir 버킷에 만료가 없는 것은 같은 버킷에 경보 규칙과 Alertmanager 상태가 있어서다.
- **admin 비밀번호 교체**: `GF_SECURITY_ADMIN_PASSWORD` 는 최초 기동 때만 쓰이므로, 이미 있는 admin 의 비밀번호를 바꾸는 절차는 `config/README.md` 를 따른다.

코드: [monitoring/lgtm/nova_apnortheast2](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/monitoring/lgtm/nova_apnortheast2/main.tf), [게이트웨이 설정](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/monitoring/lgtm/nova_apnortheast2/gateway/collector.yaml), [경보 규칙](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/monitoring/lgtm/nova_apnortheast2/config/grafana/provisioning/alerting/rules.yaml)
