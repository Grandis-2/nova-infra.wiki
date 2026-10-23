# 보안 그룹

VPC 안에서 쓰는 보안 그룹을 이 스택 한곳에서 모두 만듭니다. 서비스 보안 그룹은 `service.yml`을 읽어 서비스마다 하나씩 생기고, ALB와 DB와 관측 구성 요소의 보안 그룹은 파일마다 직접 정의합니다. 규칙은 IP 대역 대신 상대 보안 그룹을 가리키므로, 태스크 IP가 바뀌어도 고칠 것이 없습니다.

코드는 [`terraform/aws/securitygroup/nova_apnortheast2`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/securitygroup/nova_apnortheast2)에 있습니다.

| 보안 그룹 | 들어오는 연결 | 나가는 연결 |
| --- | --- | --- |
| `nova-prod-alb-sg` | CloudFront 대역에서 443 | 서비스, Grafana 3000, RUM 수집기, Cognito 443 |
| `nova-prod-<서비스>-sg` | ALB, 자신을 부르는 서비스 | 전부 |
| `nova-prod-rds-sg` | DB를 쓰는 서비스, migration, obs, bastion에서 3306 | 없음 |
| `nova-prod-redis-sg` | Valkey를 쓰는 서비스에서 6379 | 없음 |
| `nova-prod-otel-gateway-sg` | 서비스, RUM 수집기, 엣지 로그 Lambda | obs의 저장소 포트, 443 |
| `nova-prod-obs-sg` | 게이트웨이, ALB의 3000, 프로파일을 켠 서비스의 4041 | 443, RDS 3306 |
| `nova-prod-bastion-sg` | 없음 | 전부 |

이 밖에 migration, obs 인스턴스, RUM 수집기, 엣지 로그 Lambda의 보안 그룹이 있습니다.

## 설계 결정

### 서비스 보안 그룹은 service.yml에서 만듭니다

서비스를 하나 더해도 이 스택의 코드는 바뀌지 않습니다. 모듈이 서비스 목록을 돌면서, `routes`가 있으면 ALB에서 들어오는 포트를 열고, `db`나 `redis`가 있으면 RDS나 Valkey 쪽 포트를 열고, `calls`에 적힌 서비스를 부를 수 있게 합니다. 서비스끼리 부르는 규칙은 양쪽 보안 그룹을 함께 참조하기 때문에, 모듈 인스턴스끼리 순환이 생기지 않도록 모듈 밖에 두었습니다.

`service_access` 출력은 서비스마다 열린 포트와 자신을 부를 수 있는 서비스를 요약합니다. PR의 plan에서 이 값이 바뀐 것을 보면 누가 새로 접근할 수 있게 되었는지 바로 알 수 있습니다.

### ALB는 CloudFront 대역에서 오는 443 하나만 받습니다

ALB의 인바운드 규칙은 AWS 관리형 prefix list인 CloudFront origin-facing 대역 하나뿐이므로, 사용자는 CloudFront를 거치지 않고 ALB에 닿을 수 없습니다. 이 대역은 다른 사람의 CloudFront 배포도 함께 쓰기 때문에, [ECS](aws-ecs) 스택의 리스너 규칙이 원본 확인 헤더로 한 번 더 거릅니다.

포트를 443 하나만 여는 이유는 규칙 한도 때문입니다. 관리형 prefix list는 항목 수(약 55개)만큼 보안 그룹 규칙 한도를 차지하므로, 80과 443을 모두 열면 기본 한도인 60을 넘어 apply가 실패합니다. 이 포트는 `alb_origin_port`로 내보내고, [Edge](aws-edge) 스택이 자신의 원본 프로토콜과 같은지 precondition으로 확인합니다.

### 앱의 아웃바운드는 열고, 인프라 구성 요소의 아웃바운드는 좁힙니다

서비스 태스크는 카카오 로그인 같은 외부 API를 부르는데, 그 주소는 고정되어 있지 않고 서비스마다 다릅니다. 이것까지 보안 그룹으로 관리하면 서비스가 바뀔 때마다 이 스택을 고쳐야 하므로, 서비스와 bastion의 아웃바운드는 모두 열어 두었습니다. 대신 들어오는 쪽을 보안 그룹 단위로 묶었습니다.

migration, obs, OTel 게이트웨이, RUM 수집기처럼 역할이 정해진 구성 요소는 실제로 쓰는 포트와 443만 엽니다. 443을 `0.0.0.0/0`으로 여는 것은 인터페이스 엔드포인트를 꺼 둔 지금 AWS API만 따로 좁힐 방법이 없기 때문입니다. 그래도 443이 아닌 포트로 데이터를 빼내는 길은 막힙니다.

ALB에서 Cognito로 나가는 443도 필요합니다. Grafana 리스너의 `authenticate-cognito`는 ALB가 직접 Cognito의 토큰 엔드포인트를 부르기 때문에, 이 규칙이 없으면 로그인 직후 `/oauth2/idpresponse`가 500으로 끝납니다.

### 관측 데이터는 게이트웨이 한곳으로만 들어갑니다

서비스는 OTLP를 게이트웨이(4317, 4318)로만 보내고, obs의 저장소 포트에는 게이트웨이만 닿습니다. 그래서 샘플링이나 마스킹을 건너뛰고 저장소에 바로 쓰는 경로가 없습니다. 예외는 프로파일을 켠 서비스가 Pyroscope 수신 포트 4041로 보내는 경로와, [부하 시험](aws-loadtest) 컨트롤러가 Mimir 9009를 조회하는 경로뿐입니다.

## 다른 스택과의 관계

[VPC](aws-vpc) 스택에서 VPC ID와 엔드포인트 보안 그룹을 읽고, 엔드포인트 보안 그룹으로 들어오는 443 규칙은 이 스택이 만듭니다. 보안 그룹을 쓰는 ALB, 태스크, RDS, Valkey는 각자의 스택이 만들고 이 스택은 보안 그룹과 규칙만 가집니다. [부하 시험](aws-loadtest) 스택은 이 스택의 보안 그룹에 자기 규칙을 더합니다.

## 운영할 때 주의할 점

- `alb_origin_https`는 [Edge](aws-edge)의 도메인 설정과 맞아야 합니다. 둘이 어긋나면 오류 없이 모든 요청이 시간 초과로 끝나므로, 바꿀 때는 이 스택을 먼저 apply하고 Edge를 다시 plan합니다.
- 보안 그룹의 `description`을 바꾸면 보안 그룹이 다시 만들어집니다. 그래서 obs 보안 그룹의 설명은 지금 구성과 맞지 않지만 처음 값을 그대로 둡니다.
- 이 스택에서 보안 그룹이 다시 만들어지면 부하 시험 스택이 더한 규칙도 사라지므로, 부하 시험 스택을 다시 apply해야 합니다.
