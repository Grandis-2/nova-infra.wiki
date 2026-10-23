# 보안 그룹

VPC 안의 모든 보안 그룹을 한곳에서 만든다. 앱 서비스의 SG 는 `terraform/application/<서비스>/service.yml` 을 읽어 서비스마다 하나씩 생기고, ALB, DB, 관측 구성 요소의 SG 는 파일별로 직접 정의한다. 규칙은 IP 대역이 아니라 상대 SG 를 가리키므로 태스크 IP 가 바뀌어도 고칠 것이 없다.

경로: [`terraform/aws/securitygroup/nova_apnortheast2`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/securitygroup/nova_apnortheast2)

## 한눈에 보기

| SG | 파일 | 들어오는 것 | 나가는 것 |
| --- | --- | --- | --- |
| `nova-prod-alb-sg` | `alb.tf` | CloudFront origin-facing prefix list 에서 443 | 서비스 앱 · 헬스체크 포트, Grafana 3000, RUM 수집기 12347 · 13133, Cognito 443 |
| `nova-prod-<서비스>-sg` | `main.tf` + `_modules/service` | ALB(routes 가 있을 때), 자신을 부르는 서비스 | 전부 |
| `nova-prod-redis-sg` | `cache.tf` | `redis` 를 쓰는 서비스에서 6379 | 없음 |
| `nova-prod-rds-sg` | `rds.tf` | `db` 를 쓰는 서비스, migration, obs, bastion 에서 3306 | 없음 |
| `nova-prod-migration-sg` | `migration.tf` | 없음 | RDS 3306, 443 |
| `nova-prod-otel-gateway-sg` | `otel_gateway.tf` | 서비스에서 4317 · 4318, RUM 수집기 · 엣지 로그 Lambda 에서 4318 | obs 3100 · 14317 · 9009, 443 |
| `nova-prod-obs-sg` | `obs.tf` | 게이트웨이에서 3100 · 14317 · 9009, ALB 에서 3000, 프로파일을 켠 서비스에서 4041 | 443, RDS 3306 |
| `nova-prod-obs-instance-sg` | `obs.tf` | 없음 | 443 |
| `nova-prod-rum-collector-sg` | `rum_collector.tf` | ALB 에서 12347 · 13133 | 게이트웨이 4318, 443 |
| `nova-prod-edge-logs-sg` | `edge_logs.tf` | 없음 | 게이트웨이 4318, 443 |
| `nova-prod-bastion-sg` | `bastion.tf` | 없음 (`admin_cidrs` 를 채우면 22) | 전부 |

엔드포인트 SG(`nova-prod-vpce-sg`)는 [VPC](aws-vpc) 스택이 만들고, 이 스택은 위 SG 들에서 그 SG 로 들어오는 443 규칙만 더한다.

## 누가 누구에게 가나

```mermaid
flowchart LR
  CF[CloudFront] -->|443| ALB
  ALB -->|앱 · 헬스체크 포트| SVC[서비스 태스크]
  ALB -->|3000| OBS[obs<br/>Loki · Tempo · Mimir · Grafana]
  ALB -->|12347 · 13133| RUM[RUM 수집기]
  SVC -->|calls 포트| SVC
  SVC -->|6379| REDIS[(Valkey)]
  SVC -->|3306| RDS[(RDS)]
  SVC -->|4317 · 4318| GW[OTel 게이트웨이]
  SVC -->|4041 profiling| OBS
  RUM -->|4318| GW
  EL[엣지 로그 Lambda] -->|4318| GW
  GW -->|3100 · 14317 · 9009| OBS
  MIG[migration] -->|3306| RDS
  OBS -->|3306 mysqld_exporter| RDS
  BAS[bastion] -->|3306| RDS
```

[부하 시험](aws-loadtest) 스택은 자기 SG 에서 게이트웨이 4318(k6)과 obs 9009(Mimir 조회)로 가는 규칙을 이 스택의 SG 에 더한다.

## 설계 결정

### 서비스 SG 는 service.yml 에서 만든다

서비스를 하나 더해도 이 스택의 코드는 그대로다. `module "service"` 가 `local.services`(공용 파일 `terraform/variables/locals_services.tf` 가 `service.yml` 을 읽어 만든 맵)를 돌며 다음 규칙을 만든다.

- `routes` 가 있으면 ALB 에서 앱 포트와 헬스체크 포트를 연다. ALB 쪽 아웃바운드 규칙도 같은 포트로 같이 만든다.
- `redis` 가 있으면 Valkey SG 에 6379 를, `db` 가 있으면 RDS SG 에 3306 을 연다.
- `calls` 에 적힌 서비스, 그리고 `jwt: verify` 인 서비스는 `member` 를 부를 수 있다. 불리는 쪽 SG 에 부르는 쪽 SG 를 출발지로 한 규칙이 생긴다(`aws_vpc_security_group_ingress_rule.service_to_service`).
- `profiling: true` 면 obs SG 에 Pyroscope 수신 포트 4041 을 연다.

서비스끼리의 호출 규칙만 모듈 밖에 둔 이유는 두 SG 를 동시에 참조해야 하기 때문이다. 모듈 안에 두면 모듈 인스턴스끼리 순환 참조가 생긴다.

`output "service_access"` 는 서비스마다 ALB 에서 열린 포트, 자신을 부를 수 있는 서비스, Valkey 사용 여부를 요약한다. PR 의 plan 결과에서 이 값의 변화를 보면 누가 새로 들어올 수 있게 됐는지 바로 알 수 있다.

### ALB 는 CloudFront 대역의 포트 하나만 받는다

ALB SG 의 인바운드는 AWS 관리형 prefix list `com.amazonaws.global.cloudfront.origin-facing` 하나뿐이다. 사용자는 CloudFront 를 거치지 않고 ALB 에 닿을 수 없다. 이 대역은 모든 CloudFront 배포가 함께 쓰므로, 남의 배포에서 오는 요청은 [ECS](aws-ecs) 스택의 ALB 리스너가 비밀 헤더(`X-Origin-Verify`)로 다시 거른다.

포트는 443 하나만 연다(`alb_origin_https = true`). 관리형 prefix list 는 항목 수(약 55)만큼 SG 규칙 한도를 차지한다. 80 과 443 을 모두 열면 기본 한도 60 을 넘어 apply 가 실패한다. 이 포트는 `alb_origin_port` 로 내보내고, [Edge](aws-edge) 스택이 자기 `origin_protocol_policy` 와 같은지 precondition 으로 확인한다. 둘이 어긋나면 오류 없이 모든 요청이 시간 초과로 끝나기 때문이다.

### 아웃바운드를 좁히는 기준: 앱은 열고, 인프라 구성 요소는 좁힌다

서비스 태스크와 bastion 은 아웃바운드를 전부 연다. 서비스는 카카오 로그인 같은 외부 API, 이미지 pull, AWS API 를 NAT 로 부르는데, 외부 API 의 주소는 고정되지 않고 서비스마다 다르다. 이를 SG 로 관리하면 서비스가 바뀔 때마다 이 스택을 고쳐야 한다. 대신 앱 서브넷은 인바운드 경로가 없고, 들어오는 쪽을 SG 단위로 묶는다.

반대로 역할이 정해진 구성 요소는 실제로 필요한 것만 연다.

- **migration**: Flyway 는 RDS 와 AWS API 만 쓴다. 3306 은 RDS SG 로만, 나머지는 443 이다.
- **obs**: 443 과 RDS 3306(mysqld_exporter)만 연다.
- **OTel 게이트웨이**: obs 의 세 포트(Loki 3100, Tempo OTLP 14317, Mimir 9009)와 443 만 연다.
- **RUM 수집기, 엣지 로그 Lambda**: 게이트웨이 4318 과 443 만 연다.
- **ALB**: 대상 SG 의 정해진 포트, 그리고 Cognito 로 가는 443.

443 을 `0.0.0.0/0` 으로 여는 것은 대상(ECR, CloudWatch Logs, S3 게이트웨이 엔드포인트, Docker Hub)의 주소가 고정되지 않아서다. Interface 엔드포인트를 꺼 둔 지금은 AWS API 만 따로 좁힐 방법이 없다. 그래도 443 외 포트로 데이터를 빼내는 길은 막힌다.

ALB 의 Cognito 규칙이 특이하다. Grafana 리스너 규칙의 `authenticate-cognito` 는 ALB 가 직접 Cognito 토큰 · userInfo 엔드포인트를 부른다. 이 규칙이 없으면 로그인 직후 `/oauth2/idpresponse` 가 500(`AuthTokenEpRequestTimeout`)으로 끝난다.

### 관측 경로는 게이트웨이 하나로 모은다

앱은 obs 로 직접 보내지 않는다. OTLP 는 게이트웨이(4317 · 4318)로만 보내고, 게이트웨이만 obs 의 저장소 포트에 닿는다. 저장소 포트를 연 SG 가 하나뿐이니 샘플링, 마스킹 같은 처리를 우회해 저장소에 바로 쓰는 경로가 없다.

예외는 두 가지다. Pyroscope 는 수신 전용 프록시 포트 4041 을 `profiling: true` 인 서비스에만 연다. 조회 API 도 내는 4040 은 열지 않는다. Grafana 3000 은 ALB 에서만 열고, ALB 리스너 규칙이 Cognito 로그인을 거친 요청만 넘긴다.

브라우저가 보내는 RUM 데이터는 누구나 보낼 수 있는 공개 경로라, 수집기를 게이트웨이와 분리했다. 요청이 몰려도 수집기에서 버려지고 게이트웨이는 영향을 받지 않는다.

### SSH 는 열지 않는다

bastion SG 의 인바운드는 기본적으로 없다. 접속은 Session Manager 포트포워딩으로 한다([bastion](aws-bastion)). `admin_cidrs` 를 채우면 비상용 22 를 열 수 있지만 지금은 비어 있다. obs 컨테이너 인스턴스(`obs-instance-sg`)도 인바운드가 없고, 사람은 ECS Exec 이나 Session Manager 로 들어간다.

## 다른 스택과의 연결

- 읽는 것: [VPC](aws-vpc) 의 `vpc_id`, `vpc_cidr`, `vpce_security_group_id`
- 내보내는 것: `alb_security_group_id`, `app_security_group_ids`(서비스 키 → SG ID), `redis_security_group_id`, `rds_security_group_id`, `bastion_security_group_id`, `migration_security_group_id`, `obs_security_group_id`, `obs_instance_security_group_id`, `otel_gateway_security_group_id`, `rum_collector_security_group_id`, `edge_logs_security_group_id`, `alb_origin_port`, `service_access`
- SG 를 쓰는 리소스(ALB, 태스크, Lambda, RDS, Valkey)는 각 스택이 만든다. 여기에는 SG 와 규칙만 있다. 관측 구성 요소의 SG 를 여기 두는 것도 서비스 SG 를 참조해야 하기 때문이다.

## 운영 메모

- Atlantis 실행 순서에서 2층이다. `service.yml` 이 바뀌면 이 스택도 plan 된다.
- `alb_origin_https` 는 [Edge](aws-edge) 의 도메인 설정과 같아야 한다. 바꿀 때는 이 스택을 먼저 apply 하고 edge 를 다시 plan 한다.
- SG 의 `description` 은 바꾸면 SG 가 다시 만들어진다. 그래서 obs SG 의 설명은 지금 구성과 맞지 않아도("OTLP from service tasks only") 처음 값 그대로 둔다.
- 다른 스택(loadtest)이 이 스택의 SG 에 규칙을 더한다. 여기서 SG 를 다시 만들면 그 규칙들도 사라지므로 loadtest 를 다시 apply 해야 한다.
