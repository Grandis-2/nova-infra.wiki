# RDS (MySQL)

운영 쓰기 DB 하나를 만든다. RDS for MySQL 인스턴스 한 대에 파라미터 그룹, 서브넷 그룹, 로그 그룹이 붙고, 서비스와 운영 계정의 비밀(Secrets Manager 항목)도 이 스택이 소유한다. 경로는 [`terraform/aws/rds/nova_apnortheast2`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/rds/nova_apnortheast2)다.

## 한눈에 보기

| 항목 | 값 |
| --- | --- |
| 식별자 | `nova-prod-mysql` |
| 엔진 | MySQL 8.4.11, 자동 마이너 업그레이드 끔 |
| 인스턴스 클래스 | `db.t4g.large` (2 vCPU, 8 GiB) |
| 배치 | 단일 AZ, db 서브넷, 공개 접근 끔 |
| 스토리지 | gp3 20 GiB, 자동 확장 상한 100 GiB, 암호화(AWS 관리 키) |
| 자동 백업 | 7일, KST 01:00~01:30 |
| 유지 보수 시간 | KST 월요일 03:00~04:00 |
| max_connections | 1200 |
| 로그 | error, slowquery(1초 이상) → CloudWatch Logs 14일 |
| 삭제 보호 | `deletion_protection`, `prevent_destroy`, 최종 스냅샷 `nova-prod-mysql-final` |
| 계정 | 마스터 `nova_master`(RDS 관리 비밀), 서비스 계정 8개, 운영 계정 2개(admin, migrator), exporter 1개 |

## 설계 결정

### 단일 AZ, 백업으로 복구한다

`multi_az = false` 로 대기 인스턴스를 두지 않는다. [비용 절감 기록](https://github.com/Grandis-2/nova-infra/blob/main/COST-SAVINGS.md)에 따르면 Multi-AZ 대비 한 달에 약 120달러를 아낀다. 절감 항목 가운데 Fargate Spot, 인터페이스 엔드포인트 다음으로 크다. 지금 전체 운영비가 월 240달러 안팎이다.

대가로 AZ 장애나 재부팅(엔진 패치, 정적 파라미터 변경) 동안 DB 가 멈추고 모든 서비스의 쓰기가 실패한다. 인스턴스가 망가지면 자동 백업(7일, 시점 복구)으로 새 인스턴스를 띄워야 한다. 되돌릴 때는 `main.tf` 의 `multi_az` 를 `true` 로 바꾼다. 변수가 아니라 리소스에 직접 적혀 있다.

### db.t4g.large, 버스트 클래스

NCP Cloud DB 에서 옮겨 올 때 그쪽과 같은 사양(2 vCPU, 8 GiB)을 골랐다. 엔진 버전(8.4.11)과 파라미터도 같게 맞춰, 옮긴 뒤 달라지는 것이 위치뿐이게 했다. 데이터가 수 MiB 수준이라 메모리보다는 회차 오픈 때 몰리는 연결 수와 CPU 가 크기를 정한다.

T4g 는 버스트 클래스다. 크레딧 모드는 코드에서 정하지 않으며 RDS 의 T 계열은 Unlimited 로 돈다. 크레딧이 바닥나도 느려지지 않는 대신 초과분이 과금된다. 같은 크기의 고정 성능 클래스(m 계열)보다 싸지만, 몰림이 길게 이어지면 그만큼 요금이 붙는다.

### 스토리지는 최소값에서 시작

gp3 20 GiB 는 RDS MySQL 의 최소 크기다. 데이터가 3 MiB 안팎이라 대부분은 binlog 와 로그가 쓴다. `max_allocated_storage = 100` 으로 자동 확장을 열어 두어 갑자기 차서 멈추는 일은 막는다. 자동 확장은 늘리기만 하고 줄이지는 않는다.

### 백업 시간과 유지 보수 시간

백업은 UTC 16:00(KST 01:00)에 돈다. KST 04시와 05시에 도는 재고 대조 배치를 피한 시간이다. 유지 보수는 KST 월요일 03:00 으로, 트래픽이 가장 적은 때다. `backup_retention_period` 를 0 과 0 이 아닌 값 사이로 바꾸면 재부팅되므로 처음부터 켜 두었다. binlog 도 이 설정으로 켜진다.

`auto_minor_version_upgrade = false` 로 8.4.11 에 고정했다. 마이너 버전 업그레이드도 재부팅이고, 단일 AZ 에서는 그 시간이 곧 장애다. 올릴 때는 사람이 시간을 골라 한다.

### 파라미터 그룹: 이전 전과 똑같이 동작하게

파라미터는 NCP 에서 쓰던 값을 점검해 맞췄다. RDS 기본값과 달라 앱 동작이 바뀔 수 있는 것만 골라 적는다.

| 파라미터 | 값 | 이유 |
| --- | --- | --- |
| `sql_mode` | `STRICT_TRANS_TABLES,NO_ENGINE_SUBSTITUTION` | RDS 기본값은 `NO_ENGINE_SUBSTITUTION` 뿐이라 잘못된 값이 경고만 남기고 들어간다 |
| `transaction_isolation` | `READ-COMMITTED` | 이전 전과 같게. MySQL 기본(REPEATABLE READ)과 다르다 |
| `time_zone` | `Asia/Seoul` | NCP 는 `+09:00` 이었는데 RDS 는 지역 이름만 받는다 |
| `event_scheduler` | `OFF` | MySQL 8 기본값은 ON. 이벤트를 쓰지 않는다 |
| `sql_require_primary_key` | `1` | 기본 키 없는 테이블을 막는다 |
| `lower_case_table_names` | `0` | 인스턴스를 만들 때만 정할 수 있다 |
| `character_set_server` / `collation_server` | `utf8mb4` / `utf8mb4_0900_ai_ci` | 이전 전과 같게 |
| `innodb_lock_wait_timeout`, `lock_wait_timeout` | 61초 | 이전 전과 같게 |
| `wait_timeout` | 28880초 | 이전 전과 같게 |
| `max_allowed_packet` | 1 GiB | 이전 전과 같게 |
| `gtid-mode`, `enforce_gtid_consistency` | ON | 이전 때 NCP 복제를 받으려고 켰다. 정적 값이라 끄면 재부팅된다 |
| `require_secure_transport` | `1` | VPC 안에서도 TLS 연결만 받는다 |
| `slow_query_log`, `long_query_time` | 1, 1초 | slowquery 로그를 CloudWatch Logs 로 보낸다 |
| `log_bin_trust_function_creators` | 0 | 마이그레이션에 루틴과 트리거가 없다. 생기면 켠다 |
| `read_only`, `local_infile` | 0, 0 | 덤프를 다시 적재할 때만 `local_infile` 을 켠다 |

각 값에 정적인지 표시를 달아 정적 값은 `pending-reboot`, 동적 값은 `immediate` 로 적용한다. `explicit_defaults_for_timestamp` 는 RDS 에서 정적 값이라 `immediate` 를 주면 apply 가 거절된다. 그룹 이름에 `mysql8-4` 같은 family 를 넣고 `create_before_destroy` 를 걸어, 메이저 버전을 올릴 때 새 그룹을 먼저 만들고 바꿔 끼운다.

`read_only` 는 인스턴스의 `precondition` 이 `false` 만 받는다. 이 DB 는 운영 쓰기 DB 이므로 실수로 읽기 전용이 되면 모든 쓰기가 멈춘다.

### max_connections 1200 과 ECS 쪽 검사

`max_connections` 는 출력으로 내보내고, [ECS](aws-ecs) 스택이 plan 때 "서비스별 최대 태스크 수 × Hikari 풀 × 2 + 여유 50" 이 이 값을 넘는지 확인한다. 2를 곱하는 것은 Blue/Green 배포 중에 두 벌의 태스크가 동시에 붙기 때문이고, 여유 50 은 사람, 마이그레이션, exporter, RDS 관리 연결 몫이다. 넘으면 plan 이 멈춘다. 증설 상한을 올렸는데 DB 연결이 모자라면 늘어난 태스크가 DB 에 붙지 못해 증설이 오히려 장애가 되기 때문이다. 상한을 올리는 변경이 이 검사에 걸리면 이 스택의 값을 먼저 올린다.

### 접속 경로

DB 는 db 서브넷에 있고 `publicly_accessible = false` 다. 프록시(RDS Proxy, ProxySQL)는 두지 않고 각 서비스가 Hikari 풀로 직접 붙는다. 3306 을 받는 곳은 [보안 그룹](aws-securitygroup) 스택이 정한다.

- `service.yml` 에 `db` 가 있는 서비스(catalog, member, order, payment, preorder, mock, 배치 둘)
- Flyway 마이그레이션 태스크(be 와 mock 저장소의 release 가 RunTask 로 띄운다)
- 관측 호스트의 mysqld_exporter
- [bastion](aws-bastion)

GitHub 러너는 VPC 밖이라 DB 에 닿지 못한다. 그래서 마이그레이션은 클러스터 안 Fargate 태스크로 돈다.

TLS 는 서버(`require_secure_transport`)와 클라이언트 양쪽에서 강제한다. 서비스는 JDBC `sslMode=REQUIRED` 로 붙는다. Flyway 이미지의 드라이버는 MariaDB 2.7 이라 `sslMode` 를 모르므로 ECS 스택이 같은 뜻의 `useSsl=true&trustServerCertificate=true` 로 바꿔 넣는다. 두 경우 모두 암호화는 하지만 인증서는 검증하지 않는다. CA 는 `rds-ca-rsa2048-g1` 이다.

### 계정 분리

| 계정 | 비밀 이름 | 쓰는 곳 |
| --- | --- | --- |
| `nova_master` | RDS 가 만들고 돌리는 관리 비밀 | 계정 만들기 같은 관리 작업만 |
| 서비스 계정 | `nova-prod/db/app/<서비스>` (batch, catalog, member, mock, order, payment, preorder, worker) | 서비스 태스크. 배치 둘은 `db_account: batch` 로 같은 계정을 쓴다 |
| `migrator` | `nova-prod/db/migrator` | Flyway. DDL 권한 |
| `admin` | `nova-prod/db/admin` | 사람 |
| `nova_exporter` | `nova-prod/db/exporter` | mysqld_exporter. 읽기 전용(PROCESS, REPLICATION CLIENT, SELECT) |

마스터 비밀번호는 `manage_master_user_password = true` 로 RDS 가 Secrets Manager 에 만들고 돌린다. Terraform 상태 파일에 비밀번호가 남지 않는다.

서비스, 운영, exporter 비밀은 NCP 시절 다른 스택이 만든 것을 `import` 블록으로 이 스택에 가져왔다. 이 스택은 비밀 항목(이름, 설명)만 관리하고 값(버전)은 쓰지 않는다. 비밀번호를 바꾸려면 DB 계정과 비밀 값을 함께 바꾸는 별도 작업으로 한다. 값 안의 `host` 는 NCP 시절 그대로 남아 있지만 앱은 `username` 과 `password` 만 읽고 주소는 이 스택의 출력으로 받으므로 문제가 없다.

서비스마다 계정이 따로 있어 권한을 서비스 단위로 줄 수 있다. 다만 be 와 mock 마이그레이션이 같은 `nova_migrator` 를 써서, mock 저장소의 마이그레이션이 `shop` 스키마에도 DDL 을 할 수 있다. `external_mock` 에만 권한이 있는 계정을 따로 두는 것이 해결책으로 남아 있다(ECS 스택 `migration.tf` 주석).

### 경보는 두 곳에서 본다

엔진 안의 지표는 Grafana 경보가 본다. mysqld_exporter 가 수집한 값으로 [LGTM](monitoring-lgtm) 스택에 다음 규칙이 있다.

- MySQL 수집 끊김: `mysql_up` 이 5분 동안 1 미만
- MySQL 연결 사용률: `threads_connected / max_connections` 가 10분 동안 0.8 초과
- MySQL 오래 도는 쿼리: 상태별 실행 시간 합이 2분 동안 60초 초과

인스턴스 지표는 [CloudWatch 모니터링](monitoring-cloudwatch) 스택이 `rds_instance_ids` 변수에 적힌 인스턴스마다 경보를 만든다. CPU 80% 15분, 여유 메모리 256 MiB 미만 15분, 남은 스토리지 10 GiB 미만이다. 그런데 이 변수는 기본값이 빈 목록이고 tfvars 에도 값이 없어서, 지금은 RDS 인스턴스 경보가 하나도 만들어지지 않는다. 이 스택의 `rds_instance_id` 출력값(`nova-prod-mysql`)을 그 변수에 넣어야 켜진다. CPU 크레딧 잔량 경보는 어느 쪽에도 없다.

## 다른 스택과의 연결

읽는 것
- [VPC](aws-vpc): `db_subnet_ids`
- [보안 그룹](aws-securitygroup): `rds_security_group_id`

내보내는 것
- `db_address`, `db_port`: [ECS](aws-ecs)가 서비스 JDBC URL 과 Flyway URL 을 만든다. [LGTM](monitoring-lgtm)이 exporter 대상으로 쓴다
- `app_secret_arns`, `ops_secret_arns`: ECS 가 태스크 정의의 `secrets` 로 넣는다
- `exporter_username`, `exporter_secret_arn`: LGTM 의 mysqld_exporter
- `max_connections`: ECS 의 연결 수 검사
- `rds_instance_id`: CloudWatch 경보 대상
- `rds_master_secret_arn`, `engine_version`

## 운영 메모

- 정적 파라미터를 바꾸면 apply 는 끝나도 값은 다음 재부팅 때 들어간다. 단일 AZ 라 재부팅은 곧 쓰기 중단이므로 시간을 골라 직접 재부팅한다.
- `apply_immediately = false` 다. 인스턴스 클래스나 스토리지 변경도 유지 보수 시간에 적용된다. 바로 적용하려면 그 apply 에서만 켠다.
- 인스턴스와 비밀에 `prevent_destroy` 가 걸려 있다. 식별자처럼 교체를 부르는 값을 바꾸면 plan 이 멈춘다.
- 덤프를 다시 적재할 때만 `terraform.tfvars` 의 `local_infile` 을 `true` 로 바꾸고, 끝나면 되돌린다.
- 서비스의 `scaling.max` 나 Hikari 풀을 키우기 전에 `max_connections` 여유를 먼저 확인한다. 이 스택을 먼저 apply 해야 ECS plan 의 검사가 새 값을 본다.
