# VPC

서울 리전에 VPC 하나를 만들고, AZ 두 개에 public · app · db 서브넷을 하나씩 둔다. 아웃바운드는 AZ마다 하나씩 둔 NAT 인스턴스(fck-nat)로 나가고, VPC 엔드포인트는 무료인 S3 게이트웨이 엔드포인트만 켜 둔다.

경로: [`terraform/aws/vpc/nova_apnortheast2`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/vpc/nova_apnortheast2)

## 한눈에 보기

| 항목 | 값 |
| --- | --- |
| VPC CIDR | `10.0.0.0/16` (DNS 지원 · DNS 호스트 이름 켬) |
| AZ | `ap-northeast-2a`, `ap-northeast-2c` (2개) |
| public 서브넷 | `10.0.0.0/24`, `10.0.1.0/24` — ALB, NAT 만. 자동 공인 IP 끔 |
| app 서브넷 | `10.0.10.0/24`, `10.0.11.0/24` — ECS 태스크, Lambda, bastion |
| db 서브넷 | `10.0.20.0/24`, `10.0.21.0/24` — RDS, ElastiCache. 기본 경로 없음 |
| NAT | `nat_mode = "instance"`, fck-nat `t4g.micro` × 2 (AZ마다 ASG 1대), EIP 2개 |
| 라우팅 테이블 | public 1개(공유), app 2개(AZ별), db 1개(공유) |
| VPC 엔드포인트 | S3 Gateway (app · db 라우팅 테이블에 연결). Interface 엔드포인트는 꺼 둠 |
| Flow Logs | 꺼 둠. 켜면 REJECT 만 기록, 보존 14일 |

## 설계 결정

### 서브넷은 세 층으로 나누고, db 층은 인터넷으로 나갈 길이 없다

public 에는 ALB 와 NAT 만 둔다. 앱 태스크는 app 서브넷에서 NAT 를 거쳐 밖으로 나가고, RDS 와 ElastiCache 가 있는 db 서브넷의 라우팅 테이블에는 `0.0.0.0/0` 경로가 아예 없다. 보안 그룹을 잘못 열더라도 DB 쪽에서 인터넷으로 나가는 경로 자체가 없으니 데이터가 바로 새어 나갈 수 없다.

각 서브넷은 `/24`(251개 주소)다. Fargate 태스크는 태스크마다 ENI 를 하나씩 쓰므로 app 서브넷 두 개를 합쳐 500개 남짓이 태스크 수의 실제 상한이다. 지금 규모에는 넉넉하고, 모자라면 `10.0.12.0/24` 처럼 비어 있는 대역으로 늘릴 수 있게 `/16` 안에 자리를 남겨 두었다.

AZ는 두 개만 쓴다. 세 번째 AZ 를 더하면 NAT, 서브넷, 그리고 Multi-AZ 로 바꿀 때의 DB 대기 인스턴스 비용이 따라 늘어나는데, 지금 트래픽에서는 그만큼 얻는 것이 없다.

### NAT 는 게이트웨이가 아니라 fck-nat 인스턴스를 AZ마다 하나 둔다

관리형 NAT 게이트웨이는 두 개만 둬도 시간 요금과 GB당 처리 요금이 붙는다. 이 저장소의 [COST-SAVINGS.md](https://github.com/Grandis-2/nova-infra/blob/main/COST-SAVINGS.md)는 게이트웨이 대신 인스턴스를 쓰는 것으로 한 달 약 70달러와 처리 요금을 아낀다고 추정한다. 그래서 [RaJiska/terraform-aws-fck-nat](https://github.com/RaJiska/terraform-aws-fck-nat) v1.6.1 모듈로 `t4g.micro` 를 AZ마다 한 대씩 띄운다.

- `ha_mode = true` 라서 각 NAT 는 크기 1인 ASG 로 뜬다. 인스턴스가 죽으면 새 인스턴스가 같은 ENI 와 EIP 를 다시 붙인다. 그 몇 분 동안은 그 AZ 의 아웃바운드가 끊기는데, 이것이 게이트웨이 대신 감수한 대가다.
- 크기를 `nano` 가 아니라 `micro` 로 둔 것은 기본 네트워크 대역폭 때문이다. 이미지 pull, 로그 전송, 외부 API 호출이 모두 이 인스턴스를 지난다.
- AZ마다 하나씩 두는 이유는 한 AZ 장애가 다른 AZ 의 아웃바운드로 번지지 않게 하고, AZ 간 전송 요금을 피하려는 것이다. 비용을 더 줄여야 하면 `single_nat_gateway = true` 로 하나만 둘 수 있지만, 그러면 위 두 가지를 잃는다.

트래픽이 커지면 `nat_mode = "gateway"` 한 줄로 관리형 게이트웨이로 바꾼다. 두 모드가 같은 `aws_eip.nat` 를 쓰기 때문에 모드를 바꿔도 공인 IP 가 그대로다. 외부 시스템의 IP 허용 목록에 등록한 값을 다시 고칠 필요가 없다는 뜻이다.

### Interface 엔드포인트는 만들 수 있게만 해 두고 꺼 둔다

S3 Gateway 엔드포인트는 무료라 항상 만든다. ECR 이미지 레이어와 obs 저장소(Loki, Tempo, Mimir)의 S3 트래픽이 NAT 를 지나지 않게 하는 효과가 가장 크다.

Interface 엔드포인트 목록은 `ecr.api`, `ecr.dkr`, `logs`, `secretsmanager`, `ssm`, `ssmmessages`, `ec2messages` 일곱 개다. 태스크가 뜨는 데 필요한 것(이미지 pull, 비밀 조회, 로그 전송)과 SSM 접속(bastion, ECS Exec)에 필요한 것만 골랐다. 그런데 엔드포인트는 AZ마다 ENI 가 생겨 시간 요금이 붙고, 일곱 개 × 2AZ 면 한 달 약 130달러다. NAT 로도 같은 API 에 닿을 수 있으므로 `enable_interface_endpoints = false` 로 둔다.

그 대가로 NAT 가 멈추면 새 태스크가 이미지를 받지 못해 뜨지 못한다. AWS API 호출만 따로 보안 그룹으로 통제할 수도 없다. 엔드포인트를 켤 때를 대비해 엔드포인트 SG(`nova-prod-vpce-sg`)는 지금도 만들어 두고, 각 SG 에서 이 SG 로 443 을 여는 규칙도 [보안 그룹](aws-securitygroup) 스택에 미리 넣어 두었다. 켜는 순간 `private_dns_enabled = true` 덕분에 SDK 가 기본 엔드포인트 주소 그대로 사설 경로로 붙는다.

### Flow Logs 는 꺼 두고, 켜면 거부된 트래픽만 남긴다

Flow Logs 는 트래픽에 비례해 CloudWatch Logs 요금이 붙는다. 평소에는 끄고, 보안 그룹 문제를 추적할 때만 `enable_flow_logs = true` 로 켠다. 켜면 [`_modules/flow_log`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/vpc/_modules/flow_log/main.tf)가 로그 그룹 `/aws/vpc/nova-prod`, 전달 역할, Flow Log 를 함께 만든다. 기본 `traffic_type` 은 `REJECT` 다. "왜 연결이 안 되나"를 볼 때는 거부된 기록만 있으면 충분하다.

전달 역할은 Flow Log 하나만 쓰므로 [IAM](aws-iam) 스택이 아니라 이 모듈 안에 둔다. 신뢰 정책에 `aws:SourceAccount` · `aws:SourceArn` 조건을 걸어 다른 계정의 Flow Log 가 이 역할을 빌려 쓰지 못하게 했다.

## 다른 스택과의 연결

이 스택은 원격 상태를 읽지 않는 가장 아래층이다. 내보내는 값과 읽는 스택은 다음과 같다.

| output | 읽는 스택 |
| --- | --- |
| `vpc_id`, `vpc_cidr` | [보안 그룹](aws-securitygroup) 등 |
| `public_subnet_ids` | [ECS](aws-ecs)(ALB), [부하 시험](aws-loadtest) |
| `app_subnet_ids` | ECS, [Lambda](aws-lambda), [bastion](aws-bastion), [스케줄러](aws-scheduler), [LGTM](monitoring-lgtm), 부하 시험 |
| `db_subnet_ids` | [RDS](aws-rds), [ElastiCache](aws-elasticache) |
| `vpce_security_group_id` | 보안 그룹, 부하 시험 (엔드포인트 SG 에 인바운드 규칙을 더한다) |
| `app_route_table_ids` | 지금 읽는 스택은 없다 |
| `nat_public_ips` | 외부 시스템 IP 허용 목록에 등록할 값 |

## 운영 메모

- Atlantis 실행 순서에서 1층이다. 처음 만들 때는 관리자가 직접 apply 한다([저장소 구조](repo-layout)).
- 엔드포인트 SG 의 인바운드 규칙은 여기서 만들지 않는다. 앱 SG 를 참조해야 하는데, 그러면 vpc 와 securitygroup 이 서로를 읽는 순환이 생긴다.
- NAT 인스턴스 이름은 IAM 역할과 인스턴스 프로파일 이름으로도 쓰인다. Terraform 실행 역할이 `nova-*` 이름의 역할만 만들 수 있으므로 `name` 접두사를 바꾸면 apply 가 권한 오류로 실패한다.
- `nat_mode` 를 바꾸면 한쪽 NAT 를 지우고 다른 쪽을 만들면서 app 서브넷의 기본 경로가 바뀐다. 그 사이 외부 호출이 끊길 수 있으니 트래픽이 적은 시간에 한다.
- NAT 인스턴스가 교체되는 동안 그 AZ 태스크의 외부 API 호출과 이미지 pull 이 실패한다. 새 배포가 그 시간에 겹치면 태스크가 뜨지 못할 수 있다.
