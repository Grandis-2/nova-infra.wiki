# ElastiCache (Valkey)

모든 서비스가 같이 쓰는 Valkey 복제 그룹 하나를 만든다. 대기열 상태, 토큰 폐기 표식, 상품 캐시가 모두 여기 있다. 경로는 [`terraform/aws/elasticache/nova_apnortheast2`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/elasticache/nova_apnortheast2)다.

## 한눈에 보기

| 항목 | 값 |
| --- | --- |
| 복제 그룹 | `nova-prod-valkey` (클러스터 키 `main`) |
| 엔진 | Valkey 9.1, 자동 마이너 업그레이드 켬 |
| 노드 타입 | `cache.t4g.small` |
| 노드 수 | 1 (`multi_az = false`, 복제본과 자동 장애조치 없음) |
| 클러스터 모드 | 끔 |
| 포트 | 6379 |
| 파라미터 | `maxmemory-policy = volatile-lru` (그 밖은 기본값) |
| 암호화 | 저장 시, 전송 구간 모두 켬. AUTH 토큰 없음 |
| 스냅샷 | 1일 보관, KST 02:00 |
| 유지 보수 시간 | KST 화요일 04:00~05:00 |
| 슬로 로그 | CloudWatch Logs `/aws/elasticache/nova-prod-valkey/slow-log`, 7일 |

## 무엇을 담나

`application/<서비스>/service.yml` 에 `redis: main` 이 있는 서비스가 붙는다. catalog, member, mock, order, payment, preorder, waitingroom 이다. 앱 설정에서 확인되는 용도는 다음과 같다.

| 서비스 | 용도 |
| --- | --- |
| waitingroom | 대기열과 입장 배분. 배분은 1초 단위로 돌고, 리더 리스(2초)로 한 태스크만 배분한다. 명령 시간 초과를 500ms 로 짧게 둔 이유가 이것이다 |
| preorder | 태스크마다 버틸 수 있는 초당 접수 수를 하트비트로 올리고, waitingroom 이 이를 읽어 입장 속도를 정한다 |
| member, order, payment | 로그아웃한 토큰의 폐기 표식. 조회가 실패하면 관리자 API, 토큰 갱신, 결제 같은 경로는 401 로 닫는다 |
| catalog | 상품 정보(10분)와 가격(1분) 캐시, 사전예약 회차 조회 캐시(30분)와 그 세대 키. 재고는 캐시하지 않는다 |
| mock | 여러 대가 지연과 결함 설정을 나눠 갖는 공유 상태 |

## 설계 결정

### 단일 노드 하나를 모두가 같이 쓴다

노드를 하나만 두고 모든 서비스가 공유한다. [비용 절감 기록](https://github.com/Grandis-2/nova-infra/blob/main/COST-SAVINGS.md)에 따르면 복제본과 자동 장애조치를 켠 구성보다 한 달에 약 20달러 싸다.

대가는 노드가 재시작하거나 유지 보수를 받는 동안 캐시와 대기열 상태가 함께 끊긴다는 것이다. 데이터는 마지막 스냅샷(하루 한 번)으로 돌아가므로 그 사이의 대기 순번은 잃는다. 폐기 표식 조회가 실패하는 동안에는 민감한 경로가 401 로 닫히고, 나머지 경로는 통과시킨다.

되돌릴 때는 `multi_az = true` 로 바꾼다. 그러면 다른 AZ 에 복제본이 생기고 자동 장애조치가 켜진다(`num_cache_clusters = 2`).

대기열 부하가 다른 서비스의 캐시 지연으로 번지면 클러스터를 나눌 수 있게 만들어 두었다. `main.tf` 의 `clusters` 에 `waitingroom` 키를 더하고 `application/waitingroom/service.yml` 의 `redis` 를 `waitingroom` 으로 바꾸면 된다. 보안 그룹, 엔드포인트 주입, 경보는 이 맵을 따라 같이 늘어난다.

### Valkey 를 고른 이유

Redis 프로토콜과 호환되므로 앱(Spring Data Redis, Lettuce)은 코드를 바꾸지 않고 쓴다. ElastiCache 에서 같은 노드 타입이면 Valkey 가 Redis OSS 보다 20% 싸다.

### maxmemory-policy 는 volatile-lru

메모리가 차면 TTL 이 있는 키 중 오래 안 쓴 것부터 지우고, TTL 이 없는 키는 건드리지 않는다. 캐시 키와 대기열 항목에는 TTL 이 있어 이쪽이 먼저 정리된다. 다시 말해 메모리가 모자라면 대기 순번도 밀려날 수 있다. TTL 없는 키만으로 메모리가 차면 그때부터는 쓰기가 OOM 오류로 실패한다. 그래서 메모리 80% 경보와 eviction 경보를 같이 둔다.

### 암호화는 켜고 AUTH 는 끈다

저장 시 암호화와 전송 구간 암호화(TLS)를 켰다. 앱에는 ECS 스택이 `spring.data.redis.ssl.enabled = true` 를 넣는다. AUTH 토큰은 두지 않고 VPC 와 보안 그룹으로만 접근을 막는다. 6379 는 `redis` 를 쓰는 서비스의 보안 그룹에서만 열린다([보안 그룹](aws-securitygroup)의 서비스 모듈). 토큰 순환과 비밀 주입을 하지 않는 대신, 같은 VPC 안에서 그 보안 그룹을 얻은 것은 모두 읽고 쓸 수 있다.

### 마이너 업그레이드는 자동

RDS 와 달리 `auto_minor_version_upgrade = true` 다. 업그레이드는 유지 보수 시간(KST 화요일 04시)에 들어가고, 그동안 노드가 재시작되며 위에서 말한 상태를 잃는다.

## 경보

[CloudWatch 모니터링](monitoring-cloudwatch) 스택이 노드마다 세 가지를 건다. 노드 목록은 이 스택의 엔드포인트에서 복제 그룹 ID 를 뽑아 데이터 소스로 읽으므로, 복제본을 켜거나 클러스터를 나누면 경보도 따라 늘어난다.

| 경보 | 지표 | 조건 |
| --- | --- | --- |
| `<노드>-cpu` | `EngineCPUUtilization` 평균 | 80% 초과 15분 (Valkey 명령 처리는 단일 스레드라 엔진 CPU 를 본다) |
| `<노드>-memory` | `DatabaseMemoryUsagePercentage` 최대 | 80% 초과 10분 |
| `<노드>-evictions` | `Evictions` 합 | 5분에 1건이라도 |

eviction 은 한 건이라도 알린다. 밀려난 키가 대기 순번이나 폐기 표식이면 사용자가 순번을 잃거나 로그아웃한 토큰이 다시 통하기 때문이다. Grafana 에는 [Valkey 대시보드](monitoring-dashboards)가 있다.

## 다른 스택과의 연결

읽는 것
- [VPC](aws-vpc): `db_subnet_ids` (DB 와 같은 서브넷)
- [보안 그룹](aws-securitygroup): `redis_security_group_id`

내보내는 것
- `redis_endpoints`: 클러스터 키별 쓰기 엔드포인트. [ECS](aws-ecs)가 `spring.data.redis.host` 로 넣고, CloudWatch 모니터링이 노드 목록을 찾는다
- `redis_reader_endpoints`: 읽기 엔드포인트. 지금은 쓰는 곳이 없다
- `redis_ports`: ECS 가 `spring.data.redis.port` 로 넣는다

## 운영 메모

- `apply_immediately = false` 라 노드 타입이나 엔진 버전 변경은 유지 보수 시간에 들어간다. 바로 바꾸면 노드가 재시작되고 대기열 상태를 잃으므로 판매 회차가 없는 시간에 한다.
- 파라미터 그룹 이름에 family(`valkey9`)가 들어 있고 `create_before_destroy` 가 걸려 있다. 메이저 버전을 올리면 새 그룹을 먼저 만든다.
- catalog 의 회차 캐시 세대를 손으로 올릴 때는 `application/catalog/application.yml` 주석에 있는 EVAL 스크립트를 쓴다. 키가 없을 때도 맞게 동작하도록 만든 것이라 생 `INCR` 은 쓰지 않는다.
- Valkey 보안 그룹은 `redis` 를 쓰는 서비스에서만 6379 를 받는다. bastion 규칙은 없으므로 사람이 직접 붙으려면 규칙을 따로 열어야 한다.
