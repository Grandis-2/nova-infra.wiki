**[홈](Home)**

**1. 저장소**
- [1.1 저장소 구조와 배포](1.1-저장소-구조와-배포)
- [1.2 서비스 정의](1.2-서비스-정의) service.yml

**2. 기반**
- [2.1 init](2.1-init) state 버킷
- [2.2 kms](2.2-kms) sops 키
- [2.3 iam](2.3-iam) 역할과 권한
- [2.4 secretsmanager](2.4-secretsmanager) 비밀

**3. 네트워크와 진입로**
- [3.1 vpc](3.1-vpc) 네트워크
- [3.2 securitygroup](3.2-securitygroup) 보안 그룹
- [3.3 acm](3.3-acm) 인증서
- [3.4 cdn](3.4-cdn) 이미지 배포
- [3.5 edge](3.5-edge) CloudFront와 WAF
- [3.6 cognito](3.6-cognito) Grafana 로그인
- [3.7 bastion](3.7-bastion) DB 접속

**4. 실행**
- [4.1 ecs](4.1-ecs) 클러스터와 서비스
- [4.2 ecr](4.2-ecr) 이미지 저장소
- [4.3 scheduler](4.3-scheduler) 배치 일정

**5. 데이터**
- [5.1 rds](5.1-rds) MySQL
- [5.2 elasticache](5.2-elasticache) Valkey
- [5.3 sqs](5.3-sqs) 메시지 큐
- [5.4 s3](5.4-s3) 버킷

**6. 함수와 부하 시험**
- [6.1 lambda](6.1-lambda) 함수 실행 환경
- [6.2 edge-logs 함수](6.2-edge-logs-함수) 엣지 로그 전송 코드
- [6.3 loadtest](6.3-loadtest) 부하 시험

**7. 관측**
- [7.1 cloudwatch](7.1-cloudwatch) 경보
- [7.2 lgtm](7.2-lgtm) 관측 스택
- [7.3 대시보드 읽는 법](7.3-대시보드-읽는-법)
