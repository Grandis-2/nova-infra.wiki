nova는 판매가 열리는 순간 예약이 몰리는 사전예약 커머스 서비스입니다. 이 위키는 nova를 운영하는 AWS 인프라([Grandis-2/nova-infra](https://github.com/Grandis-2/nova-infra))를 스택별로 설명합니다. 페이지마다 무엇을 만들었는지보다 왜 그렇게 골랐고 무엇을 감수했는지를 중심으로 적었습니다.

인프라는 모두 Terraform으로 정의합니다. 변경은 PR로 올리고, plan과 apply는 Atlantis가 실행합니다. 로컬에서는 읽기 전용 역할로 plan까지만 할 수 있습니다.

## 요청이 지나는 길

```mermaid
flowchart LR
  user(["사용자"]) --> cf["CloudFront + WAF"]
  cf --> alb["ALB"]
  alb --> svc["ECS Fargate 서비스"]
  svc --> rds[("RDS MySQL")]
  svc --> valkey[("Valkey")]
  svc --> sqs["SQS"] --> worker["worker"] --> ext["외부 예약 시스템"]
  svc -. "OTLP" .-> gw["OTel 게이트웨이"] --> obs["Grafana LGTM"]
```

판매가 열릴 때 몰리는 요청은 두 곳에서 받아 냅니다. 대기열(waitingroom)은 preorder가 감당할 수 있는 속도로만 사용자를 들여보냅니다. 느리고 가끔 실패하는 외부 예약 등록은 SQS에 넣어 두고 worker가 따로 처리합니다. 회차가 열리기 15분 전에는 preorder가 waitingroom과 자기 자신의 최소 대수를 미리 올려서, 오토스케일링이 반응하기 전에 필요한 대수를 확보합니다.

## 스택과 적용 순서

`terraform/aws/<서비스>/<리전>/` 폴더 하나가 state 하나입니다. 뒤에 적용되는 스택은 앞선 스택의 출력을 `terraform_remote_state`로 읽기 때문에, 한 PR에서 여러 스택이 바뀌면 Atlantis가 아래 순서대로 apply합니다.

| 순서 | 스택 |
| :-: | --- |
| 0 | [init](10-init-state-버킷), [kms](11-kms-sops-키) |
| 1 | [vpc](20-vpc-네트워크) |
| 2 | [securitygroup](21-securitygroup-보안-그룹), [s3](43-s3-버킷), [sqs](42-sqs-메시지-큐), [ecr](31-ecr-이미지-저장소), [acm](22-acm-인증서), [cognito](25-cognito-Grafana-로그인), [secretsmanager](13-secretsmanager-비밀) |
| 3 | [cdn](23-cdn-이미지-배포), [elasticache](41-elasticache-Valkey) |
| 4 | [iam](12-iam-역할과-권한), [rds](40-rds-MySQL) |
| 5 | [ecs](30-ecs-클러스터와-서비스), [bastion](26-bastion-DB-접속) |
| 6 | [edge](24-edge-CloudFront와-WAF), [scheduler](32-scheduler-배치-일정), [monitoring/cloudwatch](60-cloudwatch-경보), [monitoring/lgtm](61-lgtm-관측-스택) |
| 7 | [lambda](50-lambda-함수-실행-환경), [loadtest](52-loadtest-부하-시험) |

서비스 하나에 필요한 설정은 `terraform/application/<서비스>/service.yml`에 모여 있습니다. 보안 그룹, IAM, ECS 같은 여러 스택이 이 파일을 읽어서 각자 맡은 리소스를 만듭니다. 자세한 내용은 [서비스 정의](02-application-서비스-정의) 페이지에 있습니다.

## 운영 원칙

인프라를 바꾸는 권한은 Atlantis 역할에만 있습니다. Atlantis가 뜨기 전에 있어야 하는 init, kms, vpc를 처음 적용할 때만 예외입니다([저장소 구조와 배포](01-저장소-구조와-배포)).

서비스 비밀은 state에 남기지 않습니다. [secretsmanager](13-secretsmanager-비밀) 스택은 쓰기 전용 속성으로 값을 넣고, 외부에서 받은 키는 sops로 암호화한 파일만 커밋합니다.

운영 환경은 비용을 줄이려고 목표 구조보다 싸게 운영합니다. NAT 인스턴스, 단일 AZ DB, Fargate Spot이 대표적입니다. 항목별로 감수하는 점과 되돌리는 방법은 저장소의 [COST-SAVINGS.md](https://github.com/Grandis-2/nova-infra/blob/main/COST-SAVINGS.md)에 정리했습니다.
