# CDN

관리자가 올린 상품 이미지를 내려주는 CloudFront 배포 하나를 만든다. `cdn.grandis-nova.link` 로 들어온 요청을 비공개 S3 업로드 버킷에서 읽어 오래 캐시한다. API 앞단은 [Edge](aws-edge) 스택이 따로 맡는다.

경로: [`terraform/aws/cdn/grandis-nova`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/cdn/grandis-nova)

## 한눈에 보기

| 항목 | 값 |
| --- | --- |
| 주소 | `cdn.grandis-nova.link` (A · AAAA 별칭) |
| 원본 | [S3](aws-s3) 업로드 버킷, OAC(SigV4 서명)로 접근 |
| 허용 메서드 | `GET`, `HEAD` |
| 캐시 정책 | `nova-prod-images`: 기본 TTL 30일(2,592,000초), 최대 1년, 쿼리 · 쿠키 · 헤더를 캐시 키에서 뺌, gzip · brotli |
| 응답 헤더 | `X-Content-Type-Options: nosniff` |
| 인증서 | [ACM](aws-acm) 의 us-east-1 CloudFront 인증서 (API 와 같은 장), TLS 1.2 이상 |
| 가격 범위 | `PriceClass_200` (한국 · 일본 포함) |
| 프로토콜 | HTTP/2 · HTTP/3, IPv6 |
| WAF | 없음 |

## 설계 결정

### 업로드와 조회는 길을 나눈다

올리기는 브라우저 → API(catalog) → 버킷으로 간다. catalog 태스크 역할이 `PutObject` 를 한다. 조회는 브라우저 → CloudFront → 버킷으로 가고, 앱을 거치지 않는다. 이미지 요청이 아무리 많아도 catalog 태스크나 ALB 에는 부하가 가지 않는다.

버킷은 공개하지 않는다. 버킷 정책(`aws_s3_bucket_policy.upload`, 이 스택이 만든다)은 이 배포 하나(`AWS:SourceArn` 조건)에만 `s3:GetObject` 를 허용하고, TLS 가 아닌 요청은 모두 거부한다. 버킷 주소를 알아도 S3 에서 직접 읽을 수 없다.

### 캐시 키를 최소로 하고 오래 둔다

이미지를 바꿀 때는 같은 키에 덮어쓰지 않고 새 키로 올린다. 그래서 한 번 올린 객체는 내용이 바뀌지 않는다고 보고 기본 TTL 을 30일로 둔다. 쿼리 문자열, 쿠키, 헤더를 캐시 키에 넣지 않으므로 `?v=…` 같은 꼬리가 붙어도 같은 이미지는 엣지에 한 벌만 남는다. 같은 키로 다시 올렸다면 `distribution_id` 로 무효화한다.

### nosniff 를 붙인다

업로드 버킷에는 사용자가 아니라 관리자가 올린 파일만 있지만, 브라우저가 Content-Type 을 추측해 사진을 HTML 이나 스크립트로 해석하는 일을 막으려고 응답 헤더 정책으로 `nosniff` 를 덮어쓴다. 객체의 Content-Type 은 catalog 가 올릴 때 형식에 맞게 적는다.

### WAF 를 붙이지 않는다

읽기 전용 정적 객체라 WAF 가 막아 줄 앱 로직이 없다. 반면 Web ACL 은 요청이 없어도 한 달에 5달러, 규칙마다 1달러씩 고정비가 든다. DDoS 는 CloudFront 기본인 Shield Standard 가 막는다. 남는 위험은 핫링크와 대량 다운로드로 생기는 전송 요금이다. 코드 주석은 이것을 예산 경보로 본다고 적고 있지만, 예산 리소스는 이 저장소에 없다.

### Edge 와 스택을 나눈다

Edge 스택은 ALB 와 엮여 있어 ECS 가 바뀔 때마다 다시 plan 되고 apply 된다. 이미지 주소는 그와 상관없이 늘 떠 있어야 하므로 S3 와 ACM 만 읽는 별도 스택(3층)으로 뺐다. API 쪽 설정을 잘못 건드려도 이미지 배포는 영향을 받지 않는다.

## 다른 스택과의 연결

- 읽는 것: [S3](aws-s3) 의 `upload_bucket`(이름, ARN, 리전 도메인), [ACM](aws-acm) 의 `cloudfront_certificate_arn`
- 내보내는 것: `image_base_url`(이미지 URL 접두사, 뒤에 객체 키를 붙인다), `distribution_id`(무효화용)

## 운영 메모

- 도메인을 바꾸거나 더하려면 먼저 ACM 의 `subject_alternative_names` 에 넣고 apply 한다. 인증서가 없으면 precondition 이 apply 를 막는다. 인증서 없이 만들면 CloudFront 가 도메인 없이 조용히 생기기 때문이다.
- 업로드 버킷 정책은 S3 스택이 아니라 이 스택이 소유한다. 버킷에 다른 정책 문장이 필요하면 여기에 더한다. 다른 곳에서 `aws_s3_bucket_policy` 를 또 만들면 서로 덮어쓴다.
- `domain_name` 을 비우면 `*.cloudfront.net` 주소와 CloudFront 기본 인증서로 뜬다.
