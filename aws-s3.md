# S3

서비스가 쓰는 S3 버킷 여섯 개를 만든다. 사용자 업로드 이미지, 엣지 액세스 로그, 그리고 관측 스택(Loki, Tempo, Mimir)의 저장소와 설정 파일이다. 경로는 [`terraform/aws/s3/grandis-nova`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/s3/grandis-nova)다. 프런트는 Vercel 이 호스팅하므로 정적 사이트 버킷은 없다.

## 한눈에 보기

버킷 이름은 `nova-prod-<역할>-<접미사>` 다. 접미사는 `bucket_suffix` 변수이고 비우면 계정 ID 를 쓴다.

| 역할 | 용도 | 수명 주기 | 버전 관리 | 버킷 정책 |
| --- | --- | --- | --- | --- |
| `upload` | 상품, 홍보, 배너 사진 (`products/`, `promotions/`, `banners/`) | 미완료 멀티파트 1일 뒤 삭제 | 없음 | [CDN](aws-cdn) 스택이 붙인다: CloudFront 배포만 읽기, 비TLS 거부 |
| `log` | ALB(`alb/`), CloudFront(`cloudfront/`, `cloudfront-rum/`, `cloudfront-grafana/`) 액세스 로그 | 30일 뒤 만료, 미완료 멀티파트 7일 | 없음 | ELB 계정의 `alb/` 쓰기 허용, 비TLS 거부 |
| `loki` | Loki 청크와 인덱스 | 100일 뒤 만료(안전망), 미완료 멀티파트 7일 | 끔 | obs 역할 외 객체 작업 거부, 비TLS 거부 |
| `tempo` | Tempo 트레이스 블록 | 30일 뒤 만료(안전망), 미완료 멀티파트 7일 | 끔 | 위와 같음 |
| `mimir` | Mimir 지표 블록, 경보 규칙, Alertmanager 설정 | 만료 없음, 미완료 멀티파트 7일 | 끔 | 위와 같음 |
| `obs-config` | 관측 스택 설정 파일 | 지난 버전 30일 뒤 삭제, 미완료 멀티파트 7일 | 켬 | 읽기는 obs 역할과 Terraform 실행 역할만, 쓰기는 Terraform 실행 역할만, 비TLS 거부 |

모든 버킷에 공통으로 붙는 것
- 퍼블릭 액세스 차단 네 항목을 모두 켠다
- 기본 암호화 SSE-S3(AES256)와 버킷 키
- 교차 리전 복제는 어느 버킷에도 없다

## 설계 결정

### upload: 비공개 버킷, 읽기는 CloudFront 로만

catalog 가 이미지를 받아 서버에서 버킷에 올린다. 브라우저가 미리 서명된 URL 로 직접 PUT 하지 않으므로 CORS 설정이 없다. 조회는 CloudFront OAC 로만 하고, 버킷 정책은 그 배포의 ARN 을 조건으로 `s3:GetObject` 만 허용한다.

이 정책을 s3 스택이 아니라 [CDN](aws-cdn) 스택이 붙이는 것은 의존 방향 때문이다. 정책 조건에 배포 ARN 이 필요한데 cdn 이 s3 의 출력을 읽으므로 s3 에서는 그 ARN 을 알 수 없다. 버킷 정책은 버킷마다 하나라서 두 스택이 나눠 붙이면 서로 덮어쓴다. 그래서 비TLS 거부까지 cdn 쪽 정책에 함께 넣는다.

cdn 이 apply 되기 전에는 이 버킷에 정책이 없다. 그래도 퍼블릭 차단이 켜져 있고, [IAM](aws-iam) 스택은 업로드 권한(catalog 의 `uploads`, batch-imagecleanup 의 `upload_cleanup`)을 주기 전에 실제 버킷 정책을 읽어 비TLS 거부 구문이 있는지 `postcondition` 으로 확인한다. 순서를 잘못 apply 해도 TLS 강제 없이 쓰기 권한이 나가지는 않는다.

버전 관리가 없으므로 지운 사진은 되돌릴 수 없다. 사진 정리 배치가 잘못 지워도 복구 수단이 없다. 대신 지운 객체가 이전 버전으로 쌓이지 않는다.

### log: ACL 을 켜 둔다

CloudFront 표준 로그는 버킷 ACL 로 기록된다. 새 버킷의 기본값(`BucketOwnerEnforced`)은 ACL 이 꺼져 있어 CloudFront 로그 설정이 실패하므로, 이 버킷만 `BucketOwnerPreferred` 로 둔다.

ALB 로그는 서비스 주체가 아니라 리전별 ELB 계정이 쓴다. 2022년 8월 이전에 열린 리전(서울 포함)의 방식이다. 정책은 그 계정에 `alb/AWSLogs/<계정>/` 아래 `PutObject` 만 허용한다.

로그는 30일 보관한다. `alb/` 와 `cloudfront/` 에 새 객체가 생기면 [엣지 로그 Lambda](functions-edge-logs)가 받아 Loki 로 넘긴다. 이 S3 알림 설정은 [Lambda](aws-lambda) 스택이 소유한다.

### 관측 저장소: compactor 가 지우고 수명 주기는 안전망

Loki, Tempo, Mimir 는 각자의 compactor 가 보존 기간에 맞춰 객체를 지운다. 수명 주기 만료는 compactor 가 멈췄을 때 버킷이 끝없이 커지지 않게 하는 안전망이라 보존 기간보다 길게 잡는다.

| 버킷 | 앱 보존 기간 | 버킷 만료 |
| --- | --- | --- |
| loki | 90일 (`2160h`) | 100일 |
| tempo | 14일 (`336h`) | 30일 |
| mimir | 90일 (`2160h`) | 없음 |

`loki_expiration_days` 와 `tempo_expiration_days` 는 `validation` 으로 보존 기간보다 커야만 받는다. 같거나 짧으면 수명 주기가 compactor 보다 먼저 객체를 지운다. mimir 에 만료가 없는 것은 지표 블록과 함께 경보 규칙과 Alertmanager 설정이 들어 있기 때문이다. 날짜로 지우면 바뀌지 않은 설정이 사라진다.

세 버킷은 버전 관리를 일부러 끈다. 켜면 compactor 가 지운 객체가 이전 버전으로 남아 보존 기간이 지켜지지 않는다.

### 관측 저장소는 obs 역할만 읽는다

로그와 트레이스에는 마스킹이 놓친 개인정보가 남을 수 있다. 그래서 loki, tempo, mimir 버킷은 obs 역할이 아닌 모든 주체의 객체 읽기, 쓰기, 삭제를 거부한다. 계정 안의 다른 역할이 IAM 정책만으로 넓은 S3 권한을 갖고 있어도 이 버킷의 객체는 읽지 못한다. 허용은 [IAM](aws-iam) 스택의 obs 역할 정책이 준다.

이 거부는 `Principal: "*"` 에 `aws:PrincipalArn` 이 obs 역할과 다를 때 거부하는 형태로 쓴다. Principal 에 역할 ARN 을 직접 적으면 S3 가 그 역할이 실제로 있는지 검사해서, 아직 iam 스택이 역할을 만들기 전이면 정책 자체가 거절된다. 조건 값은 검사하지 않는 문자열이라 스택 apply 순서에 묶이지 않는다. obs 역할 ARN 도 같은 이유로 remote state 대신 이름 규칙(`role/nova-prod-obs`)으로 만든다. iam 이 s3 를 읽으므로 반대로 읽으면 순환한다.

버킷 설정(수명 주기, 정책) 변경은 객체 작업이 아니라서 Terraform 은 이 거부에 걸리지 않는다.

### obs-config: 따로 두고 버전 관리를 켠다

관측 스택 설정 파일은 [LGTM](monitoring-lgtm) 스택이 `aws_s3_object` 로 올리고, obs 태스크의 init 컨테이너가 시작할 때 받는다. loki 버킷의 한 접두사로 두지 않는 이유는 loki 버킷의 100일 만료 때문이다. 오래 바뀌지 않은 설정 파일이 지워진다.

이 버킷만 버전 관리를 켠다. 설정을 잘못 올렸을 때 이전 버전으로 되돌리기 위해서다. 지난 버전은 30일 뒤 지운다. 쓰기는 Terraform 실행 역할(Atlantis 가 넘기는 `assume_role_arn`)만 할 수 있다. 로컬 plan 처럼 그 값이 비어 있으면 쓰기 거부 구문을 아예 만들지 않는다.

## 다른 스택과의 연결

이 스택은 다른 스택을 읽지 않는다.

내보내는 것
- `upload_bucket` (`id`, `arn`, `bucket_regional_domain_name`): [CDN](aws-cdn)(오리진과 버킷 정책), [IAM](aws-iam)(업로드 권한, 정책 확인), [ECS](aws-ecs)(`nova.upload.bucket` 설정)
- `log_bucket` (`id`, `arn`): ECS(ALB 액세스 로그), [Edge](aws-edge)(CloudFront 로그), [Lambda](aws-lambda)(S3 알림과 읽기 권한)
- `loki_bucket`, `tempo_bucket`, `mimir_bucket`: IAM(obs 역할 권한), LGTM(각 컴포넌트의 버킷 환경 변수)
- `obs_config_bucket`: IAM(obs 역할 읽기 권한), LGTM(설정 파일 업로드)

## 운영 메모

- 처음부터 만들 때는 s3 → cdn → iam 순서로 apply 한다. 업로드를 쓰는 서비스가 있으면 iam 의 버킷 정책 확인은 cdn 이 정책을 붙인 뒤에야 통과한다.
- upload 버킷에 정책을 더해야 하면 이 스택이 아니라 cdn 스택의 정책 문서에 넣는다. 여기서 `aws_s3_bucket_policy` 를 만들면 cdn 의 정책을 덮어쓴다.
- obs 역할 이름이 바뀌면 `obs.tf` 의 이름 규칙도 같이 고친다. 어긋나면 새 역할이 관측 버킷을 읽지 못해 Loki, Tempo, Mimir 가 모두 실패한다.
- 관측 스택의 보존 기간을 늘릴 때는 이 스택의 만료 일수를 먼저 늘린다. `validation` 이 막는 것은 이 스택 안의 기본값뿐이고, LGTM 의 `obs_retention` 과 직접 비교하지는 않는다.
- 로그 버킷 알림은 Lambda 스택의 `aws_s3_bucket_notification` 하나가 전부를 정한다. 다른 곳에서 같은 버킷에 알림을 만들면 서로 덮어쓴다.
