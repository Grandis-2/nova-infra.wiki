# nova-infra 위키

nova는 판매가 열리자마자 짧은 시간에 예약이 몰리는 사전예약 커머스 서비스다. 이 위키는 그 서비스를 받치는 AWS 인프라([Grandis-2/nova-infra](https://github.com/Grandis-2/nova-infra))를 저장소 폴더 순서대로 설명한다. 페이지마다 그 스택이 무엇을 만드는지보다 왜 그렇게 골랐고 무엇을 포기했는지에 무게를 두었다.

모든 인프라는 Terraform으로 정의하고, 변경은 PR을 올린 뒤 Atlantis가 plan과 apply를 맡는다. 사람은 로컬에서 읽기 전용 역할로 plan까지만 한다.

## 요청이 지나는 길

```mermaid
flowchart LR
  user(["사용자"]) --> cf["CloudFront + WAF"]
  cf --> alb["ALB<br/>CloudFront 비밀 헤더만 통과"]
  alb --> svc["ECS Fargate 서비스<br/>waitingroom, preorder, order,<br/>catalog, member, payment"]
  svc <--> sc["Service Connect<br/>서비스끼리 직접 호출"]
  svc --> rds[("RDS MySQL")]
  svc --> valkey[("ElastiCache Valkey")]
  svc --> sqs["SQS 큐 10개"] --> worker["worker"] --> ext["외부 예약 시스템"]
  svc -. "OTLP" .-> gw["OTel 게이트웨이"] --> obs["obs: Loki, Tempo,<br/>Mimir, Pyroscope, Grafana"]
```

판매 오픈의 몰림은 두 군데서 흡수한다. 대기열(waitingroom)이 입장 속도를 제한해 preorder가 감당할 만큼만 들여보내고, 느리고 가끔 실패하는 외부 예약 등록은 SQS에 넣어 worker가 따로 처리한다. 회차가 열리기 15분 전에는 앱이 waitingroom과 preorder의 최소 대수를 직접 올려, 오토스케일링이 반응하기 전에 대수를 확보한다.

## 스택과 적용 순서

스택은 `terraform/aws/<서비스>/<계정 또는 리전>/` 폴더 하나가 state 하나다. 여러 스택이 한 PR에서 바뀌면 Atlantis가 아래 순서(같은 단계는 동시에)로 apply한다. 위 단계의 출력을 아래 단계가 `terraform_remote_state`로 읽기 때문이다.

| 단계 | 스택 | 하는 일 |
|---|---|---|
| 0 | [init](aws-init), [kms](aws-kms) | state 버킷, sops 암호화 키 |
| 1 | [vpc](aws-vpc) | 서브넷, NAT, VPC 엔드포인트 |
| 2 | [securitygroup](aws-securitygroup), [s3](aws-s3), [sqs](aws-sqs), [ecr](aws-ecr), [acm](aws-acm), [cognito](aws-cognito), [secretsmanager](aws-secretsmanager) | 서로 의존하지 않는 기본 리소스 |
| 3 | [cdn](aws-cdn), [elasticache](aws-elasticache) | 업로드 CDN, Valkey |
| 4 | [iam](aws-iam), [rds](aws-rds) | 역할과 권한, MySQL |
| 5 | [ecs](aws-ecs), [bastion](aws-bastion) | 클러스터, ALB, 서비스 전부 |
| 6 | [edge](aws-edge), [scheduler](aws-scheduler), [monitoring/cloudwatch](monitoring-cloudwatch), [monitoring/lgtm](monitoring-lgtm) | ALB 앞단, 배치 일정, 경보와 관측 |
| 7 | [lambda](aws-lambda), [loadtest](aws-loadtest) | 엣지 로그 함수, 부하 시험 |

서비스 하나에 필요한 설정은 [application](application) 폴더의 `service.yml` 한 파일에 모은다. securitygroup, iam, ecs 같은 여러 스택이 이 파일을 읽어 각자 맡은 리소스를 만든다.

## 저장소의 다른 폴더

| 폴더 | 내용 |
|---|---|
| [`terraform/variables`](repo-layout) | 모든 스택이 함께 쓰는 변수와 서비스 목록. 각 스택에 심볼릭 링크로 들어간다 |
| [`functions/edge-logs`](functions-edge-logs) | CloudFront와 ALB 접근 로그를 Loki로 보내는 Lambda 코드 |
| [`scripts`](repo-layout) | 로컬 plan, 전체 검사, 새 스택 연결, 외부 비밀 암호화 |
| `docs/architecture` | README와 위키에 쓰는 아키텍처 그림, Grafana 화면 |

## 운영 원칙

- **apply는 Atlantis만 한다.** 로컬 자격 증명은 읽기 전용이다. 인프라를 바꾸는 권한은 Atlantis 역할에만 있고, 비상용 관리자 역할은 MFA를 거쳐 1시간만 쓴다.
- **비밀은 state에 남기지 않는다.** Terraform이 만드는 비밀은 state에 저장되지 않는 쓰기 전용 속성으로 넣고, 외부에서 받은 키는 sops로 암호화한 파일만 커밋한다.
- **비용을 줄인 곳은 따로 적는다.** 운영 환경은 목표 구조보다 싸게 돌린다(NAT 인스턴스, 단일 AZ DB, 전부 Spot 등). 항목과 되돌리는 방법은 저장소의 [COST-SAVINGS.md](https://github.com/Grandis-2/nova-infra/blob/main/COST-SAVINGS.md)에 있다.
