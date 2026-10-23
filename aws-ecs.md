# ECS

앱이 실행되는 곳입니다. 이 스택 하나가 앱 클러스터와 관측 클러스터, 인터넷용 ALB, Service Connect 네임스페이스를 만들고, 서비스마다 태스크 정의와 ECS 서비스, 오토스케일링을 만듭니다. 서비스 목록은 이 스택에 적혀 있지 않습니다. [application](application) 폴더의 `service.yml` 을 읽어 서비스마다 서비스 모듈을 한 번씩 호출합니다.

코드는 [`terraform/aws/ecs/nova_apnortheast2`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/ecs/nova_apnortheast2)와 [`terraform/aws/ecs/_modules/service`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/ecs/_modules/service)에 있습니다.

| 항목 | 값 |
| --- | --- |
| 앱 클러스터 | `nova-prod`, 기본 용량 공급자는 `FARGATE` |
| 관측 클러스터 | `nova-prod-observability` |
| 앱 서비스 | 9개, 그리고 Scheduler 가 띄우는 단발 태스크 정의 1개 |
| ALB | 인터넷용 1개, HTTPS 443, idle timeout 65초, 삭제 방지 켬 |
| 규칙에 맞지 않는 요청 | 404 JSON 응답 |
| 서비스 디스커버리 | Service Connect, 네임스페이스 `nova.local` |
| 로그 | 서비스마다 `/ecs/nova-prod-<서비스>`, 14일 보존 |
| Container Insights | 끔 |
| obs 호스트 | EC2 `t4g.large` 1대, 데이터 EBS gp3 100 GiB |
| 마이그레이션 | Flyway 태스크 정의 2개(be, mock), Spot |

## 설계 결정

### 운영 설정은 SPRING_APPLICATION_JSON 하나로 넣습니다

이미지에는 운영 설정 파일이 들어 있지 않습니다. 이 스택이 `application/<서비스>/application.yml` 을 읽고, DB 주소나 Redis 주소, 호출할 서비스의 주소처럼 인프라만 아는 값을 덧붙여 JSON 하나로 만든 뒤 `SPRING_APPLICATION_JSON` 환경변수로 넣습니다. 설정을 인프라와 같은 PR 에서 바꾸고 plan 에서 미리 검사하기 위해서입니다. 설정이 바뀌면 apply 가 새 태스크 정의 리비전을 만들어 배포하므로 이미지를 다시 빌드할 필요가 없습니다.

인프라가 넣는 값은 점이 들어간 키(`"spring.datasource.url"`)로 최상위에 둡니다. 키가 사전순으로 기록되면서 yml 의 `spring` 블록보다 뒤에 오기 때문에, yml 에 같은 키를 잘못 적더라도 인프라 값이 적용됩니다.

이 방식을 쓰면 태스크 정의에 설정 전체가 평문으로 남습니다. 그래서 비밀은 이 경로로 넣지 않고 Secrets Manager ARN 을 `secrets` 로 넘겨 참조만 남깁니다. `application.yml` 에서 비밀처럼 보이는 키에 `${ENV}` 자리표시가 아닌 실제 값이 있으면 plan 이 멈춥니다. `SPRING_APPLICATION_JSON` 이 환경변수보다 우선하므로, 실제 값을 적으면 Secrets Manager 값을 덮어쓰기 때문입니다.

### 배포한 뒤에야 드러날 실수는 plan 에서 막습니다

precondition 으로 몇 가지 실수를 plan 단계에서 막습니다. 설정 파일이 비어 있는 경우, 아직 만들지 않은 비밀을 참조하는 경우, DB 주소가 비어 있는 경우, 고정한 `image_tag` 에 맞는 이미지가 정확히 한 개가 아닌 경우가 여기에 해당합니다.

그중 가장 중요한 검사는 DB 연결 예산입니다. 서비스마다 최대 태스크 수에 Hikari 풀 크기를 곱해 더하고, 배포 중에는 옛 태스크와 새 태스크가 함께 붙으므로 2를 곱한 다음 사람과 마이그레이션 몫으로 50을 더합니다. 지금 이 값은 770 이고 RDS `max_connections` 는 1200 입니다. 예산이 한도를 넘으면 증설이 오히려 장애가 됩니다. 늘어난 태스크가 DB 에 연결하지 못하기 때문입니다.

preorder 가 회차 증설을 켜 둔 경우에는 입장 속도도 확인합니다. 회차가 열릴 때 띄우는 preorder 대수(지금 3)가 waitingroom 의 최대 입장 속도를 받아 낼 수 있어야 하고, preorder 의 `scaling.max` 를 넘지 않아야 합니다.

### 회수되면 안 되는 서비스만 온디맨드로 띄웁니다

`service.yml` 의 `spot` 은 기본값이 `true` 이고, Spot 서비스는 태스크 전부가 `FARGATE_SPOT` 에서 실행됩니다. 사용자 요청을 받는 서비스까지 Spot 에 둔 것은 비용 때문입니다. 대신 회수되는 동안 그 서비스의 대수가 줄어들기 때문에, catalog 는 최소 대수를 2로 유지합니다.

온디맨드로 띄우는 서비스는 두 개입니다. mock 은 판정 부하 시험의 대상이라 대수가 흔들리면 시험 결과도 흔들립니다. batch-reconciliation 은 회수되면 돌던 정합성 검사가 실패로 끝나고 그날은 다시 돌지 않습니다. 스택 변수 `spot_on_demand_base` 를 1로 올리면 Spot 서비스도 서비스마다 온디맨드 태스크 한 대를 남깁니다.

### 사용자 트래픽을 받는 서비스는 ECS Blue/Green 으로 배포합니다

waitingroom, preorder, catalog, order, member 는 Blue/Green 으로 배포합니다. 새 버전을 green 대상 그룹에 모두 띄운 뒤 헬스체크가 통과하면 리스너 규칙의 가중치를 한 번에 옮기고, 옛 버전은 5분 동안 남겨 두어 바로 되돌릴 수 있게 합니다. CodeDeploy 대신 ECS 서비스의 `BLUE_GREEN` 전략을 써서, 별도의 배포 그룹 없이 서비스 리소스 하나로 관리합니다. payment, mock, worker 는 롤링으로 배포하고, batch-reconciliation 은 같은 검사가 동시에 두 번 돌지 않도록 옛 태스크를 먼저 내립니다.

배포할 때 ECS 가 규칙의 가중치와 대상 그룹을 바꾸므로 Terraform 은 그 값을 무시합니다. 그 대가로 배포 방식이나 규칙 개수가 바뀌면 서비스를 지우고 다시 만들어야 하고, 그동안 서비스가 잠깐 멈춥니다. 드물게 일어나는 구조 변경이라 이 비용을 감수했습니다. 모든 서비스에 배포 서킷 브레이커를 켜서, 망가진 이미지가 재시작만 반복하는 배포는 자동으로 되돌립니다.

이미지는 `image_tag` 로 고릅니다. 기본값 `latest` 를 쓰면 be release 가 새 이미지를 올린 뒤 force-new-deployment 를 실행하는 것으로 배포됩니다. 커밋 해시나 버전 태그를 적으면 ECR 에서 그 이미지를 찾아 다이제스트로 고정하므로, 되돌리기는 이 값 하나를 바꾸는 PR 로 끝납니다.

### 대상 그룹에 넣을 때는 빠르게, 뺄 때는 신중하게 판단합니다

헬스체크는 5초 간격으로 readiness 경로를 확인합니다. 새로 등록된 태스크는 첫 검사 한 번만 통과하면 요청을 받기 시작하므로, 간격을 ALB 최솟값으로 줄여 증설이 빠르게 반영되게 했습니다. 반대로 태스크를 빼려면 다섯 번 연속으로 실패해야 합니다. 부하가 몰리면 정상 태스크도 응답이 몇 초씩 늦어지는데, 이때 성급하게 빼면 남은 태스크에 부하가 몰려 연달아 빠지기 때문입니다. readiness 는 DB 와 Redis 를 확인하지 않습니다. DB 장애가 났을 때 멀쩡한 태스크까지 교체하지 않기 위해서입니다.

### 원본 확인 헤더가 없는 요청은 404 로 끝냅니다

ALB 보안 그룹은 CloudFront IP 대역만 받지만, 이 대역은 모든 CloudFront 배포가 함께 씁니다. 그래서 다른 사람의 배포를 거쳐서도 ALB 에 닿을 수 있습니다. 이를 막으려고 모든 서비스 규칙에 `X-Origin-Verify` 헤더 조건을 넣었습니다. 헤더 값은 이 스택이 만든 무작위 문자열이고, [edge](aws-edge) 스택이 CloudFront 원본 요청에 붙입니다.

기본 서비스를 두지 않고 404 로 끝내는 것도 의도한 동작입니다. 새 API 의 경로를 빠뜨렸을 때 그 요청이 다른 서비스의 401 이나 404 로 숨지 않고 바로 드러납니다.

### 오토스케일링은 세 겹으로 겁니다

평소에는 CPU 60% 를 목표로 하는 대상 추적이 대수를 맞춥니다. worker 는 CPU 로는 밀린 일이 보이지 않아서, 세 큐의 적체를 태스크 수로 나눈 값도 50에 맞춥니다.

대상 추적은 1분 지표가 세 번 연속으로 넘어야 반응하므로, 사전예약 오픈처럼 1~2분 안에 몰리는 트래픽에는 늦습니다. 그래서 따로 단계 조정 경보를 둡니다. CPU 70% 가 두 번 연속으로 넘거나, 태스크당 분당 요청이 서비스별 기준(waitingroom 3500, preorder 1500, catalog 1400)을 한 번 넘으면 지금 대수의 100~200% 를 한꺼번에 늘립니다. 요청 기준은 부하 시험에서 잰 태스크 한 대의 한계보다 낮게 잡았습니다. 최대 대수까지 늘렸는데도 CPU 가 70% 를 넘는 상태가 3분 이어지면 `-at-max` 경보가 사람을 부릅니다.

마지막으로, 회차 오픈 시각은 미리 알 수 있습니다. preorder 앱이 회차 일정을 보고 오픈 15분 전부터 30분 뒤까지 waitingroom 과 preorder 의 최소 대수를 직접 올립니다. 반응형 증설만으로는 JVM 이 기동하고 예열되는 시간만큼 늦기 때문입니다. Terraform 은 처음 만들 때만 최소 대수를 넣고 그 뒤로는 무시합니다. 그 결과 최소 대수를 정하는 주체가 Terraform 과 앱 둘이 되었습니다.

### 서비스끼리는 Service Connect 로 호출합니다

내부 호출은 ALB 를 거치지 않고 `<서비스>.nova.local:<포트>` 주소로 갑니다. Cloud Map 의 DNS 등록 대신 Service Connect 를 고른 것은 Blue/Green 배포가 DNS 등록 방식을 지원하지 않기 때문입니다. 이 주소는 태스크 안의 프록시가 풀어 주므로, Service Connect 를 켜지 않고 RunTask 로 띄운 배치 태스크는 쓸 수 없습니다.

네임스페이스는 두 클러스터가 함께 씁니다. 그래서 앱은 `otel-gateway.nova.local` 로 관측 클러스터의 게이트웨이에 트레이스와 지표를 보냅니다. OTel Java 에이전트는 이미지 안에 들어 있고, 이 스택은 환경변수만 넣어 에이전트를 켭니다. 사이드카가 없어서 태스크마다 컨테이너가 하나입니다.

### 관측 스택은 별도 클러스터의 EC2 에서 실행합니다

obs 와 OTel 게이트웨이는 `nova-prod-observability` 클러스터에 있습니다. 클러스터를 나눈 것은 권한과 일괄 작업의 범위를 나누기 위해서입니다. 앱 배포 역할은 관측 서비스를 건드리지 못하고, 앱 클러스터를 통째로 멈추더라도 관측은 계속 동작합니다.

obs 만 EC2 에서 실행하는 이유는 디스크입니다. WAL 과 TSDB, Grafana DB 는 재시작해도 남아 있어야 하는데, Fargate 디스크는 태스크와 함께 사라집니다. 그래서 데이터를 별도 EBS 볼륨에 두고, ASG 가 인스턴스를 새로 띄우면 같은 볼륨을 다시 붙입니다. 스냅샷은 만들지 않습니다. 볼륨을 잃더라도 사라지는 것은 아직 S3 로 올라가지 않은 최근 데이터와 Grafana 에서 손으로 만든 것뿐입니다. obs 서비스 자체는 [LGTM](monitoring-lgtm) 스택이 만듭니다.

### 마이그레이션은 클러스터 안에서 실행합니다

RDS 는 db 서브넷에 있어서 GitHub 러너에서 닿지 않습니다. 그래서 Flyway 태스크 정의를 이 스택에 두고, be release 가 배포하기 전에 RunTask 로 실행해 끝나기를 기다립니다. 마이그레이션이 실패하면 배포하지 않습니다. 실행에 필요한 서브넷과 보안 그룹은 SSM 파라미터 `/nova-prod/migration/run-task` 에 적어 둡니다.

## 다른 스택과의 관계

[VPC](aws-vpc), [보안 그룹](aws-securitygroup), [IAM](aws-iam), [ECR](aws-ecr), [RDS](aws-rds), [ElastiCache](aws-elasticache), [SQS](aws-sqs), [S3](aws-s3), [Secrets Manager](aws-secretsmanager), [ACM](aws-acm) 스택의 출력을 읽으므로 이 스택들이 먼저 적용되어 있어야 합니다. 반대로 [edge](aws-edge), [Scheduler](aws-scheduler), [CloudWatch 모니터링](monitoring-cloudwatch), [LGTM](monitoring-lgtm) 스택은 이 스택의 출력을 읽습니다.

경보 토픽은 CloudWatch 모니터링 스택이 만들지만, 그 스택이 이 스택을 읽기 때문에 상태를 읽지 않고 이름 규칙으로 ARN 을 조립합니다. 서로 읽으면 순환이 생기기 때문입니다.

## 운영할 때 주의할 점

- 배포 방식을 바꾸거나 `routes` 개수를 바꾸면 서비스가 다시 만들어지면서 잠깐 멈춥니다. 새 경로는 기존 규칙 안에 추가합니다.
- 원본 확인 헤더를 교체하면 이 스택을 적용한 뒤 edge 스택을 적용하기 전까지 API 가 404 를 반환합니다. 두 스택을 이어서 적용합니다.
- obs 인스턴스를 키울 때는 이 스택을 먼저, 줄일 때는 LGTM 스택을 먼저 적용합니다. 태스크 메모리가 인스턴스보다 크면 obs 가 뜨지 못합니다.
- DB 연결 예산 검사에 걸리면 RDS 스택의 `max_connections` 를 먼저 올리고 이 스택을 적용합니다.
- 앱 태스크가 OTel 게이트웨이보다 먼저 떠 있었다면 게이트웨이 주소를 풀지 못합니다. 이때는 앱을 다시 배포해야 전송이 시작됩니다.
