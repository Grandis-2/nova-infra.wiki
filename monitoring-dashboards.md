# Grafana 대시보드

Grafana 대시보드는 모두 [`config/grafana/dashboards/<폴더>/*.json`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/monitoring/lgtm/nova_apnortheast2/config/grafana/dashboards) 파일이고, [LGTM 스택](monitoring-lgtm)이 Grafana에 프로비저닝합니다. 화면에서 고친 내용은 저장되지 않으므로, 대시보드를 고칠 때는 JSON 파일을 고칩니다. 이 페이지에는 대시보드마다 무엇을 보려고 만들었는지와 장애가 났을 때 어떤 순서로 읽는지를 적었습니다.

폴더 이름 앞의 번호는 목록 순서이며, 번호가 클수록 사용자에게서 멀어집니다.

| 폴더 | 대시보드 | 답하려는 질문 |
| --- | --- | --- |
| 01 Overview | 개요 | 지금 문제가 있는가, 있다면 어느 서비스인가 |
| 01 Overview | SLO | 오류 예산이 얼마나 남았고 얼마나 빨리 쓰고 있는가 |
| 05 Business | 업무 | 예약 접수가 실제로 되고 있는가 |
| 05 Business | 오픈 상황판 | 오픈이나 부하 시험 때 사용자 오류의 원인은 무엇인가 |
| 10 Services | 서비스 상세 | 이 서비스는 왜 느리거나 실패하는가 |
| 20 Data | MySQL, SQS, Valkey | DB와 큐와 캐시가 버티고 있는가 |
| 30 Platform | 컴퓨팅, 엣지 | 태스크와 NAT, 앞단 경로가 정상인가 |
| 40 API | API 상세 | 이 API 하나는 왜 느리거나 실패하는가 |
| 60 Frontend | 프런트 | 실제 사용자의 브라우저에서는 어떻게 보이는가 |
| 90 Observability | LGTM 스택 | 관측 스택이 데이터를 잃고 있지 않은가 |

AWS 관리형 서비스(SQS, Valkey, ECS, ALB, CloudFront, WAF)의 지표는 CloudWatch에서 읽고, 앱과 MySQL, 관측 스택의 지표는 Mimir에서 읽습니다. CloudWatch 조회에는 요금이 붙기 때문에, CloudWatch를 주로 읽는 대시보드는 새로고침 간격을 5분으로 길게 잡았습니다.

## 장애를 따라가는 순서

경보를 받으면 개요에서 시작해서 서비스, API, 트레이스, 로그 순서로 범위를 좁힙니다. 각 화면에서 이름이나 점을 누르면 다음 화면으로 넘어가며, 시간 범위도 함께 넘어갑니다.

```mermaid
flowchart LR
  alert(["Slack 경보"]) --> ov["개요"]
  ov -- "서비스 이름" --> svc["서비스 상세"]
  svc -- "API 경로" --> api["API 상세"]
  svc -- "exemplar" --> trace["트레이스"]
  api -- "trace ID" --> trace
  trace -- "같은 trace_id" --> log["로그"]
  trace -. "프로파일" .-> prof["플레임 그래프"]
```

먼저 개요에서 지금 5xx를 내는 서비스가 있는지 보고, 있다면 서비스 현황 표에서 그 이름을 누릅니다. 서비스 상세에서는 오류 코드, CPU, 인스턴스 수, Redis, DB 커넥션 대기를 같은 시간축에 놓고 무엇이 먼저 움직였는지 봅니다. 그다음 API 표에서 문제가 된 경로를 눌러 API 상세로 가고, 느린 요청이나 오류 요청 표의 trace ID를 눌러 트레이스로 갑니다. 트레이스에서는 어느 스팬이 시간을 썼는지 본 뒤 같은 trace_id의 로그로 넘어갑니다. DB 시간이 크면 MySQL, 큐가 의심되면 SQS, 앞단이 의심되면 엣지 대시보드로 갑니다.

오류 트레이스와 1초 넘은 트레이스는 샘플링 규칙상 모두 남기지만, 요청이 몰려 결정을 기다리는 트레이스가 5만 건을 넘으면 결정 없이 버려집니다. 그래서 표에서 찾는 요청이 없을 수도 있으며, 정확한 건수는 트레이스가 아니라 지표로 확인합니다.

## 대시보드별 읽는 법

### 개요

![개요](https://raw.githubusercontent.com/Grandis-2/nova-infra/main/docs/architecture/img/grafana/overview.jpg)

로그인하면 처음 뜨는 화면입니다. 맨 위 숫자 네 개는 선택한 기간의 요청 수, 5xx, 0.5초를 넘은 요청, 최근 5분 동안 5xx를 낸 서비스 수입니다. 서비스 현황 표는 5xx 비율 순으로 정렬되어 있고, 표의 CPU 최대는 태스크 중 가장 바쁜 JVM의 CPU입니다. 85%를 넘으면 요청과 Redis 응답을 제때 처리하지 못하는 구간입니다.

아래 줄은 서비스별 5xx, CPU, 인스턴스 수, 요청, p95를 같은 시간축에 놓습니다. 5xx가 난 시각에 CPU가 85%를 넘었다면 포화이고, 인스턴스가 늘어난 시각과 포화가 시작된 시각의 차이가 증설 지연입니다. 울리고 있는 경보 목록은 Grafana 경보만 보여 주며, CloudWatch 경보는 Slack에만 옵니다.

### SLO

![SLO](https://raw.githubusercontent.com/Grandis-2/nova-infra/main/docs/architecture/img/grafana/slo.jpg)

서비스별 가용성 SLO(99.9%)와 응답 시간 SLO(95%가 0.5초 안)의 남은 오류 예산과 소진 속도를 봅니다. 소진 속도가 1배라면 30일 동안 예산을 정확히 다 쓰는 빠르기입니다. 이 화면은 기록 규칙을 읽으므로, 기록 규칙이 쌓인 기간만큼만 30일 값이 정확합니다. 경보 기준과 계산 방식은 [LGTM 스택의 SLO](monitoring-lgtm#응답-시간과-가용성은-slo-소진-속도로-경보합니다)에 있습니다.

### 업무와 오픈 상황판

![오픈 상황판](https://raw.githubusercontent.com/Grandis-2/nova-infra/main/docs/architecture/img/grafana/open.jpg)

대기열이 멈췄거나 버튼이 API를 부르지 않으면, 요청 수와 5xx와 지연이 모두 정상인데도 예약이 들어오지 않습니다. 업무 대시보드는 접수 중인 회차, 신규 예약, 예약 상태별 수, 결제 기한이 지난 예약을 보여 주어 이런 장애를 잡습니다.

오픈 상황판은 사전예약 오픈이나 부하 시험 때 사용자 오류에서 원인까지 1분 단위로 따라가는 화면입니다. 5분 평균은 1~2분짜리 몰림을 지워 버리므로 기본 범위를 1시간으로 두고 분당 값으로 그립니다. 위에서부터 사용자가 겪은 오류, 그 서비스의 CPU와 증설, Valkey 서버와 앱이 본 Redis 지연, 대기열과 접수 결과, 캐시 적중률 순서로 읽습니다. Valkey 서버의 처리 시간은 마이크로초 수준인데 앱이 본 p99가 길다면, 그 시간은 앱 안에서 기다리며 쓴 것입니다.

### 서비스 상세

![서비스 상세](https://raw.githubusercontent.com/Grandis-2/nova-infra/main/docs/architecture/img/grafana/service.jpg)

서비스 하나를 고르고 위에서 아래로 내려갑니다. 원인 추적 줄은 업무 오류 코드, 태스크별 CPU, 인스턴스 수, Redis 명령 시간, DB 커넥션 대기, 나가는 호출 오류율을 같은 시간축에 둡니다. `DEPENDENCY_UNAVAILABLE` 코드는 Redis나 다른 서비스를 제때 부르지 못했을 때 나오므로, 바로 옆의 CPU와 Redis 패널로 서버 탓인지 이 서비스 탓인지 가립니다. 새 태스크는 뜬 직후 1~2분 동안 JVM 예열로 CPU가 치솟습니다.

API 표는 경로별 호출 수, 5xx, 지연과 함께 서비스 전체 처리 시간에서 차지하는 비중을 보여 줍니다. 비중이 큰 API를 고치면 효과도 큽니다. 시간 구성 줄은 요청 처리 시간을 자체 처리, DB, 외부 호출, 메시징으로 나누어 보여 주며, 샘플링 전 모든 요청으로 만든 지표라서 수가 정확합니다. 그 아래 JVM과 커넥션 풀 패널은 원인이 좁혀진 뒤에 봅니다.

### API 상세

![API 상세](https://raw.githubusercontent.com/Grandis-2/nova-infra/main/docs/architecture/img/grafana/api.jpg)

서비스, 메서드, 경로로 API 하나를 고릅니다. 응답 코드가 바뀐 시각이 문제가 시작된 시각이며, 지난주 같은 시각과 겹쳐 그린 패널로 평소와 다른지 봅니다. 그 아래에는 느린 요청과 5xx 요청의 트레이스 표, 나가는 호출과 느린 DB 쿼리가 있습니다. 이 아래쪽 패널은 Tempo에 남은 트레이스로 세므로 오류와 느린 요청 쪽으로 치우쳐 있습니다. 비율과 모양만 보고, 정확한 수는 위쪽 지표 패널에서 봅니다.

### MySQL, SQS, Valkey

![MySQL](https://raw.githubusercontent.com/Grandis-2/nova-infra/main/docs/architecture/img/grafana/mysql.jpg)

MySQL 대시보드는 mysqld_exporter 지표와 RDS 지표를 함께 봅니다. DB가 바쁜지는 TPS와 CPU, 계정별 연결 수로 보고, 무엇이 느린지는 총 시간 순으로 정렬한 상위 SQL과 행 잠금 대기로 봅니다. 계정별 연결 수를 보면 어느 서비스가 연결을 쥐고 있는지 알 수 있습니다.

SQS 대시보드의 위쪽은 트레이스로 본 메시지 흐름(보냄, 처리, 오류율, 처리 시간)이고, 아래쪽은 CloudWatch로 본 큐 상태(적체, 가장 오래된 메시지 나이)입니다. DLQ는 맨 아래에 모았습니다. Valkey 대시보드는 노드별 엔진 CPU, 메모리, 적중률, 축출을 보여 주며, 축출이 0이 아니면 대기 순번이나 세션이 사라지고 있는 것입니다.

### 컴퓨팅과 엣지

![엣지](https://raw.githubusercontent.com/Grandis-2/nova-infra/main/docs/architecture/img/grafana/edge.jpg)

컴퓨팅 대시보드는 앱 클러스터와 관측 클러스터의 서비스별 CPU와 메모리, 태스크 재시작, NAT와 obs EC2의 CPU 크레딧을 봅니다. 맨 아래 접힌 줄에는 Fargate vCPU 한도 사용률과 SNS 전달 실패, 로그 수집량 같은 계정 한도와 비용이 있습니다.

엣지 대시보드는 요청이 들어오는 길을 순서대로 보여 줍니다. CloudFront의 오류율과 캐시 적중률, 접근 로그로 본 구간별 시간, ALB 대상 그룹 상태, WAF 차단, 인증서 만료까지 남은 날이 이어집니다. 접근 로그 줄의 요청 ID를 누르면 같은 요청의 앱 트레이스로 넘어갑니다.

### 프런트

![프런트](https://raw.githubusercontent.com/Grandis-2/nova-infra/main/docs/architecture/img/grafana/frontend.jpg)

브라우저에서 Grafana Faro SDK가 보낸 데이터이며, 세션 샘플링을 거친 표본입니다. 세션, JS 오류, LCP와 INP의 p75, 페이지별 웹 바이탈을 봅니다. "브라우저 대 서버" 패널은 같은 API의 p95를 브라우저가 잰 값과 서버가 잰 값으로 나란히 보여 주며, 그 차이가 서버 밖(네트워크, Vercel, CloudFront, ALB)에서 쓴 시간입니다.

### LGTM 스택

![LGTM 스택](https://raw.githubusercontent.com/Grandis-2/nova-infra/main/docs/architecture/img/grafana/lgtm.jpg)

관측 스택이 데이터를 잃고 있지 않은지 봅니다. 맨 위 숫자 여섯 개(수집 실패, 저장소별로 버린 데이터, S3 작업 실패, 경보 평가 실패)가 모두 0이어야 정상입니다. 그 아래에는 obs 호스트의 자원, 저장소별 수집량, Mimir 시계열과 Loki 스트림의 한도 사용률이 있습니다. 시계열이 갑자기 늘었다면 접힌 "시계열 많은 지표" 줄을 펼쳐 어느 지표의 라벨이 늘었는지 찾습니다. 여기 나오는 값 대부분에는 경보가 걸려 있습니다([LGTM 스택의 경보](monitoring-lgtm#앱-경보는-grafana가-맡고-obs-자신은-cloudwatch가-봅니다)).

## 운영할 때 주의할 점

- 대시보드를 추가하거나 고치면 LGTM 스택을 apply해야 하고, 설정 해시가 바뀌어 obs가 몇 분 동안 재배포됩니다. 새 디렉터리를 만들면 그 이름이 그대로 Grafana 폴더가 됩니다.
- 화면에서 만든 대시보드를 남기려면 JSON으로 내보내 파일로 넣어야 합니다.
- 대시보드끼리는 uid로 링크합니다. uid를 바꾸면 개요, SLO, 서비스 상세에 있는 링크도 함께 고칩니다.
- 게이트웨이에서 지표를 거르거나 이름을 바꿀 때는, 대시보드 JSON과 경보 규칙 YAML에서 그 지표를 쓰는 곳을 `rg`로 함께 찾아봅니다.
