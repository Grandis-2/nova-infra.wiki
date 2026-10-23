# Grafana 대시보드

Grafana 대시보드는 모두 `terraform/aws/monitoring/lgtm/nova_apnortheast2/config/grafana/dashboards/<폴더>/*.json` 파일이다. [LGTM 스택](monitoring-lgtm)이 이 파일을 S3 로 올리고 Grafana 가 읽어 들인다. 화면에서 고쳐도 저장되지 않으므로 고칠 때는 JSON 을 고친다. 이 페이지는 대시보드마다 무엇을 보려고 만들었는지, 장애 때 어떤 순서로 읽는지를 설명한다.

## 한눈에 보기

폴더 이름 앞의 번호는 목록 순서다. 위에서 아래로 갈수록 사용자에게서 멀어진다.

| 폴더 | 대시보드 | 묻는 질문 | 데이터소스 | 새로고침 · 기본 범위 |
|---|---|---|---|---|
| 01 Overview | 개요 (`nova-overview`) | 지금 문제가 있나, 있다면 어느 서비스인가 | Mimir | 1분 · 6시간 |
| | SLO (`nova-slo`) | 오류 예산이 얼마나 남았고 얼마나 빨리 쓰고 있나 | Mimir | 1분 · 24시간 |
| 05 Business | 업무 (`nova-business`) | 예약 접수가 실제로 되고 있나 | Mimir | 1분 · 24시간 |
| | 오픈 상황판 (`nova-open`) | 오픈 · 부하 시험 때 사용자 오류의 원인이 무엇인가 | Mimir, Loki, CloudWatch | 1분 · 1시간 |
| 10 Services | 서비스 상세 (`nova-service`) | 이 서비스는 왜 느리거나 실패하나 | Mimir, Loki, Tempo | 1분 · 6시간 |
| 20 Data | MySQL (`nova-mysql`) | DB 가 바쁜가, 무엇이 느린가 | Mimir, CloudWatch | 1분 · 6시간 |
| | SQS · 비동기 흐름 (`nova-sqs`) | 메시지가 밀리거나 실패하고 있나 | Mimir, Tempo, CloudWatch | 5분 · 6시간 |
| | Valkey (`nova-valkey`) | 캐시 서버가 바쁘거나 차고 있나 | CloudWatch | 5분 · 6시간 |
| 30 Platform | 컴퓨팅 · 계정 (`nova-compute`) | 태스크, NAT, obs EC2 가 버티고 있나, 계정 한도와 비용은 | CloudWatch, Mimir | 5분 · 6시간 |
| | 엣지 · 보안 (`nova-edge`) | 요청이 CloudFront → WAF → ALB 를 잘 지나오나 | CloudWatch, Loki | 5분 · 6시간 |
| 40 API | API 상세 (`nova-api`) | 이 API 하나는 왜 느리거나 실패하나 | Mimir, Loki, Tempo | 1분 · 6시간 |
| 60 Frontend | 프런트 (`nova-frontend`) | 실제 사용자 브라우저에서 어떻게 보이나 | Loki, Mimir | 5분 · 6시간 |
| 90 Observability | LGTM 스택 · obs 호스트 (`nova-lgtm`) | 관측 스택 자신이 데이터를 잃고 있지 않나 | Mimir | 1분 · 6시간 |

AWS 관리형 서비스(SQS, Valkey, ECS, ALB, CloudFront, WAF)의 지표는 CloudWatch 데이터소스로 읽고, 앱과 MySQL, 관측 스택은 Mimir 로 읽는다. CloudWatch 조회는 `GetMetricData` 요금이 붙어서, CloudWatch 를 주로 읽는 대시보드는 새로고침을 5분으로 길게 둔다.

## 장애를 따라가는 순서

경보를 받으면 개요에서 시작해 서비스, API, 트레이스, 로그 순서로 범위를 좁힌다. 각 단계에서 이름이나 점을 누르면 다음 화면으로 넘어가고, 시간 범위도 같이 넘어간다.

```mermaid
flowchart LR
  alert(["Slack 경보"]) --> ov["개요<br/>어느 서비스인가"]
  ov -- "서비스 이름" --> svc["서비스 상세<br/>오류 코드, CPU, Redis, DB 풀"]
  ov -. "오픈 · 부하 시험" .-> open["오픈 상황판"]
  ov -. "예산" .-> slo["SLO"]
  svc -- "API 표의 경로" --> api["API 상세<br/>응답 코드 · 느린 · 오류 요청"]
  svc -- "exemplar · 오류 트레이스" --> trace["트레이스 (Tempo)"]
  api -- "trace ID" --> trace
  trace -- "같은 trace_id" --> log["로그 (Loki)"]
  trace -. "프로파일을 켠 서비스" .-> prof["플레임 그래프 (Pyroscope)"]
  api -. "DB 시간이 크면" .-> data["MySQL 상위 SQL"]
```

1. **개요**에서 "지금 5xx 를 내는 서비스" 가 0 인지 본다. 0 이 아니면 서비스 현황 표에서 어느 서비스인지 찾아 이름을 누른다.
2. **서비스 상세**의 원인 추적 줄에서 오류 코드, CPU, 인스턴스 수, Redis, DB 커넥션 대기, 나가는 호출 오류를 같은 시간축으로 놓고 무엇이 먼저 움직였는지 본다. API 표에서 문제 경로를 누른다.
3. **API 상세**에서 응답 코드가 바뀐 시각과 지난주 같은 시각을 비교하고, 느린 요청과 오류 요청 표에서 trace ID 를 누른다.
4. **트레이스**(Tempo)에서 어느 스팬이 시간을 썼는지 보고, "Logs for this span" 으로 같은 trace_id 의 로그로 간다. 프로파일을 켠 서비스면 그 스팬 동안의 CPU 플레임 그래프도 볼 수 있다.
5. DB 시간이 크면 **MySQL** 의 상위 SQL 과 잠금, 큐가 의심되면 **SQS**, 앞단이 의심되면 **엣지 · 보안**으로 간다.

오류 트레이스와 1초 넘은 트레이스는 샘플링 없이 모두 저장되므로, 3단계 표에서 원하는 요청을 못 찾는 일은 없다. 나머지 요청은 10% 표본이다.

## 대시보드별 읽는 법

### 개요

![개요](https://raw.githubusercontent.com/Grandis-2/nova-infra/main/docs/architecture/img/grafana/overview.jpg)

로그인하면 처음 뜨는 화면이다. 맨 위 숫자 네 개는 선택 기간의 요청 수, 5xx, 0.5초 넘은 요청, 그리고 최근 5분 동안 5xx 를 한 건이라도 낸 서비스 수다. 그 옆 **서비스 현황** 표는 5xx 비율 순으로 정렬되어 있고, 서비스 이름을 누르면 서비스 상세로 간다. 표의 CPU 최대는 태스크 중 가장 바쁜 JVM 의 CPU 다. 85% 를 넘으면 요청과 Redis 응답을 제때 처리하지 못한다.

아래 "무슨 일인가" 줄은 서비스별 5xx, CPU 최대, 인스턴스 수, 요청, p95 를 같은 시간축에 놓는다. 5xx 와 같은 시각에 CPU 가 85% 를 넘었다면 포화이고, 인스턴스 계단이 오른 시각과 포화가 시작된 시각의 차이가 증설 지연이다. 5xx 없이 p95 만 오르면 포화 직전이다.

**울리고 있는 경보** 목록은 Grafana 경보만 보여 준다. 서비스 5xx, 증설, 큐 같은 CloudWatch 경보는 Slack 에만 온다([CloudWatch 경보](monitoring-cloudwatch)).

### SLO

![SLO](https://raw.githubusercontent.com/Grandis-2/nova-infra/main/docs/architecture/img/grafana/slo.jpg)

서비스별 가용성 SLO(99.9%)와 응답 시간 SLO(95% 가 0.5초 안)의 남은 오류 예산과 소진 속도를 본다. 소진 속도는 예산을 평소의 몇 배로 쓰고 있는지다. 1배면 30일에 딱 맞게 다 쓴다. 경보 기준은 1시간 · 5분 모두 14.4배(critical), 6시간 · 30분 모두 6배(warning)다. 이 화면은 기록 규칙(`nova:http_*:rate*`)을 읽으므로, 기록 규칙이 쌓인 기간만큼만 30일 값이 정확하다. 표의 서비스 이름을 누르면 서비스 상세로 간다. 계산 방식은 [LGTM 스택의 SLO](monitoring-lgtm#slo-와-소진-속도-경보)에 있다.

### 업무

예약 접수가 실제로 되고 있는지 본다. 요청 수, 5xx, 지연이 모두 정상이어도 예약이 들어오지 않는 장애가 있다. 대기열이 멈췄거나 버튼이 API 를 부르지 않는 경우다. 이런 장애는 이 화면에서만 보인다. 접수 중인 회차, 신규 예약(결과별, 경로별), 예약 상태별 수, 결제 기한이 지난 예약, 처리 대기를 본다. 카운터는 인스턴스 값을 더하고, 게이지는 여러 인스턴스가 같은 값을 내므로 큰 값 하나를 쓴다.

### 오픈 상황판

![오픈 상황판](https://raw.githubusercontent.com/Grandis-2/nova-infra/main/docs/architecture/img/grafana/open.jpg)

사전예약 오픈이나 부하 시험 때 사용자 오류에서 원인까지 1분 단위로 따라가는 화면이다. 기본 범위가 1시간이고, 분당 값으로 그린다. 5분 평균은 1~2분짜리 몰림을 지워 버리기 때문이다. 위에서 아래로 다섯 줄을 순서대로 읽는다.

1. **사용자가 겪은 것**: 어느 서비스가 5xx 를 냈고 어떤 오류 코드였나(업무 오류 로그), p95 는 어땠나.
2. **왜**: 그 서비스의 CPU 가 찼나, 태스크는 언제 늘었나, 회차 일정에 맞춰 최소 대수를 미리 올려 두었나.
3. **의존 대상 탓인가**: Valkey 서버의 엔진 CPU와 명령 처리 시간(서버 쪽)을, 앱이 본 Redis 명령 p99 와 실패 · 밀린 명령(앱 쪽)과 나란히 둔다. 서버 쪽 처리 시간은 마이크로초인데 앱 쪽 p99 가 길면, 시간은 앱 안에서 기다리며 쓴 것이다.
4. **대기열 · 접수**: 대기열 진입과 순번 조회 결과, 입장 속도 배율(브레이크), waitingroom 에서 preorder 로의 접수 전달 응답, 상품별 입장 · 대기 인원, 접수 결과와 앞단 거절, preorder 하트비트를 본다. 시스템이 부하에 어떻게 대응했는지가 여기 있다.
5. **캐시**: 읽기 캐시 적중률과 Valkey 적중 · 실패로, 같은 요청을 DB 까지 보내고 있지 않은지 본다.

### 서비스 상세

![서비스 상세](https://raw.githubusercontent.com/Grandis-2/nova-infra/main/docs/architecture/img/grafana/service.jpg)

서비스 하나를 고르고(`service` 변수) 위에서 아래로 내려간다. 맨 위 숫자 여덟 개는 요청 수, 5xx 건수와 비율, 0.5초 초과, p95, 지금 CPU 최대, 인스턴스 수, DB 풀 최대 사용률이다.

- **원인 추적**: 5xx 업무 오류 코드, 태스크별 CPU, 인스턴스 수, 이 서비스가 본 Redis 명령 시간, DB 커넥션을 기다리는 요청, 대상별 나가는 호출 오류율을 같은 시간축에 둔다. `DEPENDENCY_UNAVAILABLE` 은 Redis 나 다른 서비스를 제때 부르지 못했다는 코드다. 바로 옆 CPU 와 Redis 패널로 서버 탓인지 이 서비스 탓인지 가른다. 새 태스크는 뜬 직후 1~2분 동안 JVM 예열로 CPU 가 치솟는다.
- **API**: 경로별 호출 수, 5xx, P50 · P95, 서비스 전체 처리 시간 중 비중을 보여 주는 표다. 비중이 큰 API 를 고치면 효과가 크다. 경로를 누르면 API 상세로 간다. P99 그래프의 점(exemplar)을 누르면 그 요청의 트레이스로 간다.
- **시간 구성 · 의존성**: 요청 처리 시간을 자체 처리, DB, 외부 호출, 메시징으로 나눈다. 샘플링 전 모든 요청으로 만든 span metrics 라 정확하다. 병렬 호출이 있으면 자체 시간이 실제보다 작게 보인다. 서비스 맵과 호출 상대 표, 나가는 호출 Top(테이블 단위 DB 쿼리, 외부 HTTP, 큐)도 여기 있다.
- **오류 · 로그 · 트레이스**: 오류 종류(예외와 업무 오류 코드), WARN · ERROR 로그, 오류 트레이스, 1초 넘은 요청. trace ID 를 누르면 트레이스로, 거기서 다시 로그로 간다.
- 그 아래 외부 HTTP 호출, JVM(힙, GC 시간 비율, 스레드, CPU), HikariCP 커넥션 풀은 원인이 좁혀진 뒤에 본다.

### API 상세

![API 상세](https://raw.githubusercontent.com/Grandis-2/nova-infra/main/docs/architecture/img/grafana/api.jpg)

서비스, 메서드, 경로로 API 하나를 고른다. 보통은 서비스 상세의 API 표에서 눌러 들어온다.

- **언제 · 얼마나**: 응답 코드별 요청과 p50 · p95 · p99 를 본다. 코드가 바뀐 시각이 문제가 시작된 시각이다. "지난주 같은 시각과 비교" 패널은 요청 수와 p95 를 일주일 전 같은 시각 위에 겹쳐서 평소와 다른지 보여 준다.
- **어떤 요청**: 느린 요청(`$slow` 초과)과 5xx 요청의 트레이스 표다.
- **왜**: 이 API 요청 안에서 나가는 호출에 쓴 시간(트레이스 표본), `$slowcall` 을 넘은 호출, 느린 DB 쿼리(쿼리문은 값이 `?` 로 바뀌어 있다)를 본다. 이 줄은 Tempo 에 남은 트레이스로 세므로 오류와 느린 요청 쪽으로 기운다. 비율과 모양만 보고 정확한 수는 위 지표를 본다. Tempo 는 이틀이 넘는 구간을 받지 않아 그보다 길게 고르면 시간 구성 패널만 빈다.
- **로그**: 이 서비스의 5xx 업무 오류 코드와 WARN · ERROR 로그. 로그에는 경로가 없어서 서비스 전체 기준이다.

### MySQL

![MySQL](https://raw.githubusercontent.com/Grandis-2/nova-infra/main/docs/architecture/img/grafana/mysql.jpg)

mysqld_exporter 지표(Mimir)와 RDS 지표(CloudWatch)를 같이 본다. 맨 위 숫자로 exporter 연결, 연결 사용률, 실행 중 스레드, 오래 도는 쿼리, 행 잠금 대기, CPU, 남은 스토리지를 확인한 뒤 세 줄로 내려간다.

- **DB 가 바쁜가**: TPS · QPS, CPU 와 CPU 크레딧, 계정별 연결(어느 서비스 계정이 연결을 쥐고 있나), 쿼리 상태별 스레드.
- **무엇이 느린가**: 선택한 기간의 상위 SQL(총 시간 순, `performance_schema` 다이제스트), 행 잠금 대기, 교착 · 잠금 시간 초과, 버퍼 풀 적중률.
- **디스크 · 메모리**: IOPS, 디스크 지연, 메모리.

### SQS · 비동기 흐름

![SQS · 비동기 흐름](https://raw.githubusercontent.com/Grandis-2/nova-infra/main/docs/architecture/img/grafana/sqs.jpg)

위쪽은 트레이스로 본 메시지 흐름이다. 큐와 서비스별로 보냄 · 처리 수, 처리 오류율, 처리 시간 p99, 처리 실패 트레이스를 본다. 아래쪽은 CloudWatch 로 본 큐 상태다. 적체, 가장 오래된 메시지 나이, 가시성 시간 안에서 처리 중인 메시지, 보냄 · 삭제, 공정 큐에서 메시지가 몰린 상품 그룹 수를 본다. DLQ 는 맨 아래에 따로 모았다. 처리 오류율은 Grafana 경보(메시지 처리 오류율 5%)가, 적체와 DLQ 는 CloudWatch 경보가 지켜본다.

### Valkey

![Valkey](https://raw.githubusercontent.com/Grandis-2/nova-infra/main/docs/architecture/img/grafana/valkey.jpg)

ElastiCache for Valkey 의 CloudWatch 지표를 노드별로 본다. 엔진 CPU(단일 스레드), 메모리 사용률, 연결, 적중률, 명령 수, 응답 지연, 축출 · 만료, 네트워크, CPU 크레딧이다. 축출이 0 이 아니면 대기 순번이나 세션이 사라지고 있다는 뜻이다. 경보는 CloudWatch 스택에 있다.

### 컴퓨팅 · 계정

![컴퓨팅 · 계정](https://raw.githubusercontent.com/Grandis-2/nova-infra/main/docs/architecture/img/grafana/compute.jpg)

앱 클러스터(`nova-prod`)와 관측 클러스터(`nova-prod-observability`)의 서비스, 태스크, 그리고 NAT · obs EC2 를 본다. 서비스별 CPU · 메모리는 할당 대비 가장 바쁜 태스크 기준으로 막대와 추이로 그리고, 활성 태스크와 새로 뜬 태스크 수로 재시작이 잦은지 본다. EC2 줄에는 NAT 인스턴스의 CPU, 네트워크, 패킷, CPU 크레딧, 상태 검사 실패와 obs EC2 의 CPU · 크레딧이 있다. 맨 아래 접힌 줄은 계정 한도와 비용이다. Fargate vCPU 한도 사용률, SNS 알림 전달 실패(경보가 Slack 에 못 간 경우), 로그 그룹별 수집량, S3 버킷 크기와 객체 수를 본다.

### 엣지 · 보안

![엣지 · 보안](https://raw.githubusercontent.com/Grandis-2/nova-infra/main/docs/architecture/img/grafana/edge.jpg)

사용자 요청이 들어오는 길을 순서대로 본다. CloudFront 의 요청, 오류율, 캐시 적중률, 오리진 지연, 오류 코드별 비율(추가 지표를 켠 배포만) 다음에, 접근 로그(Loki)로 본 구간별 시간 p95, 캐시 결과별 요청, 엣지 위치별 응답 시간, 1초 넘은 요청과 엣지 5xx 로그가 온다. 로그 줄의 CloudFront 요청 ID 나 ALB 트레이스 ID 를 누르면 같은 요청의 앱 트레이스로 간다. 그 아래 ALB 대상 그룹별 요청 · p99 · 5xx · 비정상 대상, CloudFront WAF 와 ALB WAF 의 허용 · 차단(규칙, 국가, 공격 유형별), 인증서 만료까지 남은 날이 있다.

### 프런트 (실사용자)

![프런트](https://raw.githubusercontent.com/Grandis-2/nova-infra/main/docs/architecture/img/grafana/frontend.jpg)

브라우저에서 Grafana Faro SDK 가 보낸 데이터다. 세션 샘플링을 거친 뒤라 숫자는 전체가 아니라 표본이다. 맨 위에서 세션, JS 오류, LCP · INP · CLS p75, API 체감 p95 를 보고, 페이지별 웹 바이탈, 오류 메시지 Top, 최근 오류 로그로 내려간다. "브라우저 vs 서버" 패널은 같은 시간대의 API p95 를 브라우저가 잰 값과 서버가 잰 값으로 나란히 둔다. 브라우저 값에는 네트워크, Vercel, CloudFront, ALB 가 들어 있으므로 둘의 차이가 서버 밖에서 쓴 시간이다. 맨 아래 핵심 동작 표는 버튼에 이름(`data-faro-user-action-name`)을 단 동작만 세어, 누른 뒤 화면이 끝날 때까지의 시간과 그 동작에서 나간 호출의 5xx 비율을 보여 준다.

### LGTM 스택 · obs 호스트

![LGTM 스택](https://raw.githubusercontent.com/Grandis-2/nova-infra/main/docs/architecture/img/grafana/lgtm.jpg)

관측 스택이 데이터를 잃고 있지 않은지 본다. 맨 위 숫자 여섯 개(Collector 거부 · 전송 실패, Loki 가 버린 로그, Tempo 가 버린 스팬, Mimir 가 버린 샘플, Mimir S3 작업 실패, 경보 평가 실패)가 모두 0 이어야 정상이다. 그 아래로 obs 호스트의 CPU, 메모리, 디스크, 저장소별 수집량, 거부 · 실패 원인, 카디널리티 · 한도(Mimir 시계열 · Loki 스트림 사용률, span metrics overflow, 게이트웨이 전송 큐)가 이어진다. "시계열 많은 지표 · job" 줄은 펼칠 때만 조회한다. 시계열이 갑자기 늘었을 때 어느 지표에 붙은 라벨 값(URL, ID 등)이 늘었는지 찾는 데 쓴다. 마지막으로 Mimir 쿼리 대기열, Grafana 데이터소스 요청, 컨테이너별 메모리 · CPU 가 있다. 여기 나오는 대부분의 값에 경보가 걸려 있다([LGTM 스택의 경보](monitoring-lgtm#경보)).

## 운영 메모

- **대시보드 추가 · 수정**: `config/grafana/dashboards/<폴더>/` 에 JSON 을 넣거나 고치고 lgtm 스택을 apply 한다. 설정 해시가 바뀌므로 obs 가 재배포된다. 새 폴더는 디렉터리를 만들면 그대로 Grafana 폴더가 된다.
- **화면에서 만든 것은 남지 않는다**: 화면에서 고치거나 새로 만든 대시보드를 남기려면 JSON 으로 내보내 파일로 넣는다.
- **대시보드끼리 링크**: 대시보드 사이 이동은 uid(`/d/nova-service?var-service=...`)로 한다. uid 를 바꾸면 개요, SLO, 서비스 상세의 링크도 같이 고친다.
- **지표 이름**: 대시보드와 경보 규칙은 같은 지표 이름과 라벨을 쓴다. 게이트웨이에서 지표를 걸러내거나 이름을 바꿀 때는 `dashboards/**/*.json` 과 `provisioning/alerting/*.yaml` 을 `rg` 로 함께 찾아본다.
