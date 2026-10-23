# Edge

ALB 앞에 서는 CloudFront 배포 세 개와 WAF 두 개, 그리고 Route 53 레코드를 만든다. API(`api.grandis-nova.link`), Grafana(`grafana.…`), 브라우저 RUM 수집(`rum.…`)이 모두 이 스택의 CloudFront 를 거쳐 같은 ALB 로 들어간다.

경로: [`terraform/aws/edge/grandis-nova`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/edge/grandis-nova)

## 한눈에 보기

| 배포 | 파일 | 원본 요청 정책 | WAF | 뷰어 프로토콜 | 접근 로그 접두사 |
| --- | --- | --- | --- | --- | --- |
| API `api.grandis-nova.link` | `main.tf` | `Managed-AllViewerExceptHostHeader` | `nova-prod-cloudfront` | HTTPS 만 | `cloudfront/` |
| Grafana `grafana.grandis-nova.link` | `grafana.tf` | `Managed-AllViewer` (Host 포함) | 없음 | HTTP → HTTPS 이동 | `cloudfront-grafana/` |
| RUM `rum.grandis-nova.link` | `rum.tf` | `Managed-AllViewer` (Host 포함) | `nova-prod-rum` | HTTPS 만 | `cloudfront-rum/` |

세 배포의 공통 값은 다음과 같다.

| 항목 | 값 |
| --- | --- |
| 원본 | `origin.api.grandis-nova.link` (ALB 별칭 레코드), HTTPS 만, TLS 1.2 |
| 원본 확인 헤더 | `X-Origin-Verify` (값은 [ECS](aws-ecs) 스택이 만든 40자 난수) |
| 캐시 정책 | `Managed-CachingDisabled` |
| 응답 헤더 정책 | `Managed-SecurityHeadersPolicy` |
| 원본 읽기 시간 초과 | 60초 (ALB idle timeout 은 65초) |
| 가격 범위 | `PriceClass_200` |
| 프로토콜 | HTTP/2 · HTTP/3, IPv6 (A · AAAA 레코드) |
| 접근 로그 | S3 로그 버킷, 쿠키 제외 |

CloudFront 함수나 Lambda@Edge 는 쓰지 않는다.

[CDN](aws-cdn) 스택과의 경계는 원본이다. ALB 로 가는 배포는 모두 이 스택에, S3 업로드 버킷을 원본으로 하는 이미지 배포는 CDN 스택에 있다. 이 스택은 ALB 를 읽으므로 ECS 가 바뀔 때마다 다시 plan 되는데, 이미지 주소는 그 영향을 받지 않게 떼어 놓았다.

## 요청 경로

```mermaid
flowchart LR
  U[브라우저] --> API[CloudFront api<br/>WAF]
  U --> GF[CloudFront grafana]
  U --> RUMCF[CloudFront rum<br/>RUM WAF]
  API -->|X-Origin-Verify| ALB
  GF -->|X-Origin-Verify, Host| ALB
  RUMCF -->|X-Origin-Verify, Host| ALB
  ALB -->|경로 규칙| SVC[서비스 태스크]
  ALB -->|Host + Cognito 로그인| G[Grafana]
  ALB -->|Host + /collect| C[RUM 수집기]
```

## 설계 결정

### ALB 에는 CloudFront 를 거쳐야만 닿는다

막는 장치는 두 겹이다. [보안 그룹](aws-securitygroup) 이 ALB 443 을 CloudFront origin-facing prefix list 에만 열고, ALB 리스너 규칙은 `X-Origin-Verify` 헤더 값이 맞는 요청만 서비스로 넘긴다(나머지는 기본 동작 404). prefix list 는 남의 CloudFront 배포도 포함하므로 헤더가 두 번째 벽이 된다.

헤더 값은 ECS 스택 상태에서 원격 상태로 읽는다. 원격 상태로 읽은 값은 sensitive 표시가 풀리는데, 이 저장소는 공개이고 Atlantis 가 plan 결과를 PR 댓글로 단다. 그래서 `locals.tf` 에서 `sensitive()` 로 다시 감싼다.

CloudFront → ALB 도 HTTPS 다. ALB 의 기본 DNS 이름에는 맞는 인증서가 없으므로 `origin.api.grandis-nova.link` 라는 원본 전용 이름을 만들어 ALB 를 가리키게 하고(`dns.tf`), [ACM](aws-acm) 의 ALB 인증서에 그 이름을 넣었다. 사용자가 쓰는 주소가 아니다.

### API 응답은 캐시하지 않는다

API 배포의 모든 경로가 ALB 로 가고 캐시는 꺼 둔다. 재고나 대기 순번이 지난 값으로 보이면 안 되기 때문이다. 헤더, 쿠키, 쿼리는 Host 만 빼고 모두 넘긴다. Host 를 넘기지 않는 이유는 원본 이름(`origin.…`)으로 TLS 검증을 해야 해서다. CloudFront 는 Host 를 넘기면 그 이름으로 SNI 와 인증서 검증을 한다.

프런트는 Vercel 이 호스팅하고 업로드 이미지는 [CDN](aws-cdn) 스택이 내려주므로, 이 배포에는 정적 원본이 없다.

### Grafana 와 RUM 은 배포를 따로 둔다

**Grafana**: ALB 의 `authenticate-cognito` 는 로그인 뒤 돌아올 주소를 Host 헤더로 만든다. API 배포는 Host 를 넘기지 않으므로 Grafana 용 배포를 따로 만들고 Host, 쿠키, 쿼리를 모두 넘긴다(`Managed-AllViewer`). ALB 는 그 Host 로 SNI 를 받아 Grafana 인증서를 내주고, Host 와 원본 확인 헤더가 모두 맞는 리스너 규칙에서 Cognito 로그인을 거쳐 Grafana 로 보낸다([Cognito](aws-cognito), [LGTM](monitoring-lgtm)). 이 배포에는 WAF 를 붙이지 않았다. 앞에서 Cognito 가 막고 있고, 관리형 규칙은 PromQL 이나 LogQL 이 담긴 요청 본문을 공격으로 오인한다.

**RUM**: 프런트의 Grafana Faro SDK 가 브라우저에서 바로 `POST /collect` 로 보낸다. API 배포와 나눈 이유는 셋이다.

- API WAF 의 CommonRuleSet 은 오류 스택이나 HTML 조각이 든 본문을 공격으로 보고, 본문 8KB 상한에도 걸린다.
- 누구나 보낼 수 있는 공개 수집 경로라 규칙을 이 용도에 맞게 좁게 둬야 한다.
- 수집을 끄거나 바꿔도 API 에 영향이 없다.

### WAF 는 CloudFront 에만 건다

ALB 는 CloudFront 를 거친 요청만 받으므로 ALB 에 WAF 를 또 걸면 같은 요청을 두 번 검사하고 오탐도 두 번 난다. Web ACL 은 `CLOUDFRONT` 범위라 us-east-1 에 만든다. `waf_block_mode` 하나로 모든 규칙을 차단과 집계(Count) 사이에서 바꿀 수 있고, 지금은 `true`(차단)다.

### API WAF: 관리형 규칙을 "표시만" 하고 막는 것은 따로 한다

관리형 규칙 그룹은 세 개다.

| 우선순위 | 그룹 |
| --- | --- |
| 10 | `AWSManagedRulesCommonRuleSet` |
| 20 | `AWSManagedRulesKnownBadInputsRuleSet` |
| 30 | `AWSManagedRulesAmazonIpReputationList` |

알려진 규칙은 모두 규칙 단위로 count 로 바꾸고(`rule_action_override`), 그 라벨을 모아 우선순위 35 의 `ManagedRuleBlock` 하나가 막는다. 이렇게 돌려 가는 이유가 둘 있다.

- 그룹 전체를 count 로 두면, 그룹 안의 차단 규칙에 걸리는 순간 그룹 평가가 멈춰 뒤 규칙의 라벨이 붙지 않는다. 규칙마다 count 여야 모든 라벨이 붙고, 예외 규칙이 그 라벨을 볼 수 있다.
- 차단 응답을 앱의 실패 봉투(`{"success":false,"error":{...,"details":{"source":"edge"}}}`)와 CORS 헤더로 돌려주고 싶었다. 규칙마다 사용자 지정 응답을 달면 응답 헤더 수가 Web ACL 한도(100개)를 넘는다. 막는 규칙을 하나로 모으면 헤더 묶음도 한 벌이면 된다.

목록에 없는 규칙, 즉 AWS 가 새로 더한 규칙은 그룹이 그대로 막는다(WAF 기본 403). 새 규칙이 생기면 `managed_count_rules` 와 `managed_block_labels` 두 목록에 더한다. `AWSManagedIPDDoSList` 는 AWS 기본값대로 표시만 한다.

### API WAF 예외: 다섯 규칙은 경로에 따라 다르게 다룬다

`ManagedRuleBlock` 에서 빠진 다섯 규칙은 아래처럼 처리한다. 예외 규칙은 모두 CommonRuleSet(10) 뒤에 평가되도록 우선순위 15~21 에 있다.

| 관리형 규칙 | 오탐 원인 | 처리 |
| --- | --- | --- |
| `EC2MetaDataSSRF_BODY` | 카카오 콜백 본문의 `redirectUri`(로컬 개발이면 `http://localhost:5173/…`) | `SsrfBodyExceptKakaoCallback`(15): `/api/v1/auth/kakao/callback` 밖에서만 403 |
| `EC2MetaDataSSRF_COOKIE` | 프런트(Auth.js) 쿠키에 URL 이 들어 있음 | 표시만 한다. API 는 받은 URL 로 서버 요청을 하지 않는다 |
| `SizeRestrictions_BODY` (8KB) | 관리자 API(사진, 긴 상품 설명, 일괄 요청), 주문 생성(항목 50개 + 배송지, 약 10KB) | `SizeBodyExceptAllowed`(16): `/api/v1/admin/` 과 `/api/v1/orders` 밖에서 413. 관리자 로그인(`/api/v1/admin/session`)은 토큰 없이 부를 수 있어 8KB 를 그대로 둔다 |
| `GenericLFI_BODY` | 압축된 이미지 바이트에 우연히 `../` 가 생김 | `BodyPatternExceptImageUpload`(18): `POST /api/v1/admin/images` 밖에서 403 |
| `CrossSiteScripting_BODY` | 사진 바이트, XMP 메타데이터의 `xmlns` | 위와 같은 규칙 |

8KB 검사에서 뺀 경로는 Content-Length 헤더로 따로 상한을 둔다. WAF 는 본문 앞 16KB 만 보므로 크기는 헤더로 판단하고, 헤더가 없으면(chunked) 막는다.

| 규칙 | 대상 | 상한 |
| --- | --- | --- |
| `UploadContentLengthLimit`(17) | `POST /api/v1/admin/images` | 10,599,999바이트. 사진 한 장 10MiB + 멀티파트 머리 몫 약 110KB |
| `AdminBodyContentLength`(19) | 그 밖의 `/api/v1/admin/` 중 8KB 를 넘은 요청 | 512KB |
| `OrderBodyContentLength`(21) | `/api/v1/orders` 중 8KB 를 넘은 요청 | 64KB |

이 예외들은 관리자 API 에는 ADMIN 토큰, 주문에는 회원 토큰이 있어야 닿고 필드별 상한은 앱이 지킨다는 전제 위에 있다. 사진 예외는 앱이 JPEG 와 PNG 만 받아 다시 인코딩한 결과만 저장한다는 전제도 깔고 있다. SVG 나 원본 저장이 생기면 이 예외를 다시 봐야 한다.

### 요청 수 제한은 두 개로 나눈다

| 규칙 | 범위 | 한도 (IP 하나, 5분) |
| --- | --- | --- |
| `ApiRateLimit`(100) | `/api/` 아래, 대기열 경로 제외 | 3,000 |
| `QueueRateLimit`(110) | `/api/v1/preorders/queue` | 300,000 |

대기열을 따로 센 이유는 오픈 순간 때문이다. 줄 서기가 한꺼번에 몰리고 대기자는 2~4초마다 순번을 조회하므로, 대기자 한 명이 5분에 100건쯤 보낸다. 회사, 학교, 통신사 CGNAT 처럼 공인 IP 하나 뒤에 사람이 많으면 3,000 에 금방 닿는다. 그래서 대기열은 약 3,000명분인 300,000 으로 넉넉히 잡고, 한 사람의 과다 조회는 앱이 인증과 `Retry-After` 로 다룬다.

부하 시험 요청(헤더 `x-nova-loadtest` 값이 맞는 것)은 두 요청 수 제한에서만 빠진다. 관리형 규칙, 본문 상한, 패턴 규칙은 그대로 받는다. k6 는 공인 IP 몇 개에서 초당 수백~수천 건을 보내므로 이 예외가 없으면 바로 막힌다. 헤더 값은 Secrets Manager(`nova-prod/ops/loadtest/header`)에서 읽는다.

### WAF 가 직접 끝낸 응답도 앱과 같은 모양으로 돌려준다

프런트는 `error.message` 를 그대로 보여 준다. 그래서 WAF 응답 본문을 앱의 실패 봉투와 같은 JSON 으로 만들고, 메시지도 한국어로 둔다. 코드는 `REQUEST_BLOCKED`(403), `TOO_MANY_REQUESTS`(429), `VALIDATION_FAILED`(413) 세 가지다. 413 은 앱의 상한 초과와 같은 코드라 프런트가 "파일이 너무 큽니다" 를 한 가지 방법으로 가를 수 있다.

WAF 응답은 앱의 CORS 처리를 거치지 않으므로 `Access-Control-Allow-Origin: https://www.grandis-nova.link` 등을 직접 붙인다. 요청 ID(`X-Amz-Cf-Id`)와 `Retry-After`(60초)도 브라우저 코드에서 읽을 수 있게 노출한다.

### RUM WAF: 경로, 크기, 비율만 본다

| 우선순위 | 규칙 | 내용 |
| --- | --- | --- |
| 0 | `CollectOnly` | `/collect` 의 `POST` 와 `OPTIONS` 만 통과 |
| 10 | `CollectBodySize` | `POST` 의 Content-Length 가 없거나 250,000바이트 이상이면 차단. Faro 는 한 번에 최대 50건을 압축 없이 보내 수십 KB 가 된다 |
| 20 | `AWSManagedRulesKnownBadInputsRuleSet` | 관리형, 예외 없음 |
| 30 | `AWSManagedRulesAmazonIpReputationList` | 관리형, 예외 없음 |
| 100 | `RumRateLimit` | IP 하나 5분 3,000건 |

CommonRuleSet 은 넣지 않았다. 오류 스택이 담긴 본문을 오탐하기 때문이다. RUM 배포는 Vercel 을 거치지 않고 브라우저가 바로 보내므로 요청 수 제한이 실제 사용자 IP 로 센다. 차단 응답은 WAF 기본 403 이다.

## 다른 스택과의 연결

- 읽는 것
  - [S3](aws-s3): `log_bucket` (접근 로그)
  - [ECS](aws-ecs): `alb_dns_name`, `alb_arn`, `origin_verify_header`
  - [보안 그룹](aws-securitygroup): `alb_origin_port` (precondition 비교용)
  - [ACM](aws-acm): CloudFront 인증서 세 장, `grafana_domain_name`, `rum_domain_name`
  - Secrets Manager: 부하 시험 헤더 값
- 내보내는 것: `service_url`, `cloudfront_domain_name`, `cloudfront_distribution_id`, `grafana_url`, `rum_collect_url`(프런트의 `VITE_FARO_URL`)

로그 버킷에 쌓인 CloudFront 접근 로그는 [엣지 로그 Lambda](functions-edge-logs) 가 읽어 OTel 게이트웨이로 보낸다.

## 운영 메모

- Atlantis 실행 순서에서 6층이다. ECS(ALB), ACM, 보안 그룹을 먼저 apply 해야 한다.
- precondition 두 개가 apply 를 막는다. 도메인을 쓰는데 ACM 인증서가 없을 때, 그리고 보안 그룹의 `alb_origin_port` 가 이 배포의 원본 프로토콜과 다를 때다. 포트가 어긋나면 오류 없이 모든 요청이 시간 초과로 끝나기 때문에 미리 막는다.
- 원본 확인 헤더를 바꿀 때는 ECS 의 `random_password.origin_verify` 의 `keepers.rotation` 을 올려 apply 하고, 이 스택과 LGTM 을 다시 plan 해서 apply 한다. 그 사이에는 CloudFront 가 옛 값을 보내 API 가 404 다.
- 부하 시험 헤더 값은 이 스택 상태에 남고 WAF 콘솔의 샘플 요청에도 보인다. 새어 나간 것 같으면 secretsmanager 스택의 `secret_versions["ops/loadtest-header"]` 를 올리고 secretsmanager → edge 순서로 apply 한다. 그 사이에는 k6 가 옛 값을 보내 막히므로 시험을 하지 않는다.
- WAF 로그(`aws_wafv2_web_acl_logging_configuration`)는 켜 두지 않았다. 차단 원인은 CloudWatch 지표와 샘플 요청으로 본다.
- 관리형 그룹에 AWS 가 새 규칙을 더하면 기본 403 으로 막고 봉투 응답이 아니다. 새 라벨은 아래 명령으로 확인해 두 목록에 더한다.

  ```sh
  aws wafv2 describe-managed-rule-group --scope CLOUDFRONT --region us-east-1 \
    --vendor-name AWS --name AWSManagedRulesCommonRuleSet --query AvailableLabels
  ```
