# RDS (MySQL)

운영 쓰기 DB 로 쓰는 RDS for MySQL 인스턴스 한 대를 만듭니다. 파라미터 그룹과 서브넷 그룹, 로그 그룹이 함께 붙고, 서비스와 운영 계정의 DB 비밀도 이 스택이 관리합니다.

코드는 [`terraform/aws/rds/nova_apnortheast2`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/rds/nova_apnortheast2)에 있습니다.

| 항목 | 값 |
| --- | --- |
| 식별자 | `nova-prod-mysql` |
| 엔진 | MySQL 8.4.11, 자동 마이너 업그레이드 끔 |
| 인스턴스 클래스 | `db.t4g.large` (2 vCPU, 8 GiB) |
| 배치 | 단일 AZ, db 서브넷, 공개 접근 끔 |
| 스토리지 | gp3 20 GiB, 100 GiB 까지 자동 확장, 암호화 |
| 자동 백업 | 7일 보관, KST 01:00~01:30 |
| 유지 보수 시간 | KST 월요일 03:00~04:00 |
| `max_connections` | 1200 |
| 로그 | error, slowquery(1초 이상), CloudWatch Logs 14일 |
| 삭제 보호 | 켬, 최종 스냅샷 `nova-prod-mysql-final` |

## 설계 결정

### 대기 인스턴스 없이 단일 AZ 로 운영합니다

Multi-AZ 를 끄면 한 달에 약 120달러를 아낍니다. 전체 비용 절감 항목 가운데 큰 편에 속합니다. 그 대가로 AZ 장애가 나거나 재부팅(엔진 패치, 정적 파라미터 변경)하는 동안에는 DB 가 멈추고 모든 서비스의 쓰기가 실패합니다. 인스턴스가 망가지면 7일치 자동 백업으로 시점 복구를 해서 새 인스턴스를 띄워야 합니다. 되돌리려면 `main.tf` 에 직접 적힌 `multi_az` 를 `true` 로 바꿉니다.

같은 이유로 마이너 버전 자동 업그레이드도 껐습니다. 업그레이드에는 재부팅이 따르고, 단일 AZ 에서는 그 시간이 곧 장애이기 때문입니다. 버전은 사람이 시간을 골라 올립니다.

### NCP 에서 쓰던 사양과 파라미터를 그대로 옮겼습니다

NCP Cloud DB 에서 옮겨 올 때 같은 사양(2 vCPU, 8 GiB)과 같은 엔진 버전을 골랐습니다. 파라미터도 NCP 에서 쓰던 값을 점검해서 맞췄습니다. 옮긴 뒤에 달라지는 것이 DB 의 위치뿐이게 하려는 것입니다. 격리 수준을 `READ-COMMITTED` 로 맞추고, `sql_mode` 에는 RDS 기본값에 없는 `STRICT_TRANS_TABLES` 를 넣어 잘못된 값이 경고만 남기고 들어가지 않게 했습니다.

NCP 에 없던 설정도 몇 가지 더했습니다. `require_secure_transport` 로 VPC 안에서도 TLS 연결만 받고, `sql_require_primary_key` 로 기본 키가 없는 테이블을 막습니다. 운영 쓰기 DB 가 실수로 읽기 전용이 되면 모든 쓰기가 멈추므로, `read_only` 는 precondition 으로 `false` 만 받습니다.

T 계열 인스턴스는 크레딧이 바닥나도 느려지지 않는 Unlimited 모드로 실행됩니다. 같은 크기의 m 계열보다 싸지만, 몰림이 길게 이어지면 초과 크레딧만큼 요금이 붙습니다.

### 스토리지는 최솟값에서 시작해 자동으로 늘립니다

데이터가 몇 MiB 수준이라 RDS MySQL 의 최소 크기인 20 GiB 로 충분합니다. 자동 확장 상한을 100 GiB 로 열어 두어 디스크가 갑자기 가득 차서 멈추는 일은 막습니다. 자동 확장은 늘리기만 하고 줄이지는 않습니다.

### max_connections 를 출력으로 내보내 ECS 가 plan 에서 검사하게 합니다

[ECS](aws-ecs) 스택은 이 값을 읽어, 서비스의 최대 태스크 수와 Hikari 풀 크기로 계산한 연결 예산이 한도를 넘는지 확인합니다. 지금 예산은 770 입니다. 증설 상한을 올렸는데 연결이 모자라면 늘어난 태스크가 DB 에 붙지 못해 증설이 오히려 장애가 되므로, plan 단계에서 미리 막습니다.

프록시(RDS Proxy 나 ProxySQL)는 두지 않고 각 서비스가 Hikari 풀로 직접 연결합니다. 3306 포트는 DB 를 쓰는 서비스와 Flyway 마이그레이션 태스크, 관측 호스트의 mysqld_exporter, [bastion](aws-bastion)에만 열려 있습니다.

### 서비스마다 DB 계정을 따로 쓰고, 이 스택은 비밀만 관리합니다

서비스별 MySQL 계정과 그 비밀 `nova-prod/db/app/<서비스>` 는 이미 있고, 이 스택은 `imported_app_secrets` 로 그 비밀을 가져와 관리합니다. 운영 계정(`admin`, `migrator`)과 exporter 계정의 비밀도 같은 방식으로 가져왔습니다. Terraform 은 MySQL 계정을 만들지 않고, 비밀의 값도 쓰지 않습니다. 비밀번호를 바꾸려면 DB 계정과 비밀 값을 함께 바꾸는 별도 작업이 필요합니다.

마스터 비밀번호는 RDS 가 Secrets Manager 에 직접 만들고 교체하므로 Terraform 상태 파일에 남지 않습니다. 계정을 서비스마다 나눈 덕분에 권한을 서비스 단위로 줄 수 있습니다. 다만 be 와 mock 의 마이그레이션이 같은 `migrator` 계정을 쓰므로, mock 저장소의 마이그레이션도 `shop` 스키마를 바꿀 수 있습니다.

## 다른 스택과의 관계

[VPC](aws-vpc)에서 db 서브넷을, [보안 그룹](aws-securitygroup)에서 RDS 보안 그룹을 읽습니다. [ECS](aws-ecs)는 이 스택의 주소와 계정 비밀, `max_connections` 를 읽어 JDBC URL 과 태스크 정의를 만듭니다. [LGTM](monitoring-lgtm)은 주소와 exporter 비밀을 읽어 엔진 지표를 수집하고, 연결 사용률과 오래 걸리는 쿼리에 Grafana 경보를 겁니다.

## 운영할 때 주의할 점

- 정적 파라미터를 바꾸면 apply 가 끝나도 값은 다음 재부팅 때 반영됩니다. 재부팅은 곧 쓰기 중단이므로 시간을 골라 직접 재부팅합니다.
- `apply_immediately = false` 라서 인스턴스 클래스나 스토리지 변경도 유지 보수 시간에 적용됩니다. 바로 적용하려면 그 apply 에서만 켭니다.
- [CloudWatch 모니터링](monitoring-cloudwatch) 스택의 `rds_instance_ids` 가 비어 있어서, 지금은 CPU나 여유 메모리, 남은 스토리지에 대한 RDS 인스턴스 경보가 없습니다. 이 스택의 `rds_instance_id` 출력값을 그 변수에 넣어야 경보가 생깁니다.
- 서비스의 `scaling.max` 나 Hikari 풀을 키우기 전에 `max_connections` 여유를 확인합니다. 이 스택을 먼저 적용해야 ECS plan 의 검사가 새 값을 봅니다.
