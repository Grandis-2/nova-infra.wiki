### [홈](Home)

처음이라면 [홈](Home), [저장소 구조와 배포](repo-layout), [서비스 정의](application) 순서로 읽으면 됩니다.

#### terraform/aws

적용 순서대로 나열했습니다.

| 층 | 스택 |
| :-: | --- |
| 0 | [init](aws-init) 상태 버킷<br>[kms](aws-kms) 암호화 키 |
| 1 | [vpc](aws-vpc) 네트워크 |
| 2 | [securitygroup](aws-securitygroup) 보안 그룹<br>[s3](aws-s3) 버킷<br>[sqs](aws-sqs) 큐<br>[ecr](aws-ecr) 이미지 저장소<br>[acm](aws-acm) 인증서<br>[cognito](aws-cognito) Grafana 로그인<br>[secretsmanager](aws-secretsmanager) 비밀 |
| 3 | [cdn](aws-cdn) 이미지 CDN<br>[elasticache](aws-elasticache) Valkey |
| 4 | [iam](aws-iam) 역할과 권한<br>[rds](aws-rds) MySQL |
| 5 | [ecs](aws-ecs) 클러스터와 서비스<br>[bastion](aws-bastion) DB 접속 |
| 6 | [edge](aws-edge) CloudFront와 WAF<br>[scheduler](aws-scheduler) 배치 일정<br>[monitoring/cloudwatch](monitoring-cloudwatch) 경보<br>[monitoring/lgtm](monitoring-lgtm) 관측 스택 |
| 7 | [lambda](aws-lambda) 엣지 로그 함수<br>[loadtest](aws-loadtest) 부하 시험 |

#### 그 밖의 폴더

- [terraform/application](application): 서비스 정의
- [terraform/variables, scripts](repo-layout): 공용 변수와 스크립트
- [functions/edge-logs](functions-edge-logs): Lambda 코드

#### 운영

- [대시보드 읽는 법](monitoring-dashboards)
