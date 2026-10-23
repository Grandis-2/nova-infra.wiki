관리자가 올린 상품 이미지를 내려주는 CloudFront 배포를 하나 만듭니다. `cdn.grandis-nova.link`로 들어온 요청은 비공개 S3 업로드 버킷에서 이미지를 읽어 오래 캐시합니다. API 앞의 CloudFront는 [Edge](24-edge-CloudFront와-WAF) 스택이 따로 맡습니다.

코드는 [`terraform/aws/cdn/grandis-nova`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/cdn/grandis-nova)에 있습니다.

| 항목 | 값 |
| --- | --- |
| 원본 | [S3](43-s3-버킷) 업로드 버킷, OAC로 접근 |
| 메서드 | `GET`, `HEAD` |
| 캐시 | 기본 TTL 30일, 최대 1년, 캐시 키에 쿼리와 쿠키와 헤더를 넣지 않음 |
| 인증서 | [ACM](22-acm-인증서)의 us-east-1 인증서(API 배포와 같은 인증서) |
| 가격 범위 | `PriceClass_200` |
| WAF | 없음 |

## 설계 결정

### 앱을 거치지 않는 조회

이미지를 올릴 때는 브라우저가 catalog API로 보내고 catalog가 버킷에 저장합니다. 조회할 때는 브라우저가 CloudFront를 거쳐 버킷에서 바로 읽으므로, 이미지 요청이 몰려도 catalog나 ALB에는 부하가 가지 않습니다. 버킷은 공개하지 않고, 버킷 정책이 이 배포 하나에만 읽기를 허용합니다.

### 캐시 기간

이미지를 바꿀 때는 같은 키에 덮어쓰지 않고 새 키로 올립니다. 그래서 기본 TTL을 30일로 길게 잡았고, 캐시 키에서 쿼리와 쿠키와 헤더를 빼서 같은 이미지가 엣지에 한 벌만 남게 했습니다. 같은 키로 다시 올렸다면 `distribution_id`로 캐시를 무효화합니다. 응답에는 `nosniff` 헤더를 붙여서 브라우저가 이미지를 HTML이나 스크립트로 해석하지 않게 했습니다.

### WAF 없음

읽기 전용 정적 파일이라 WAF가 막아 줄 앱 로직이 없는데, Web ACL은 요청이 없어도 매달 고정 비용이 듭니다. DDoS는 CloudFront에 기본으로 붙는 Shield Standard가 막습니다. 남는 위험은 핫링크나 대량 다운로드로 늘어나는 전송 요금이며, 이것을 막는 예산 경보는 지금 이 저장소에 없습니다.

### edge 스택과 분리

Edge 스택은 ALB와 엮여 있어서 자주 다시 apply됩니다. 이미지 주소는 그와 관계없이 늘 떠 있어야 하므로, S3와 ACM만 읽는 별도 스택으로 떼어 냈습니다.

## 다른 스택과의 관계

[S3](43-s3-버킷)에서 업로드 버킷을, [ACM](22-acm-인증서)에서 인증서를 읽습니다. `image_base_url`은 [ECS](30-ecs-클러스터와-서비스)가 catalog의 이미지 주소 설정으로 넣고, `distribution_id`는 [CloudWatch](60-cloudwatch-경보)의 CloudFront 경보가 읽습니다.

## 운영할 때 주의할 점

- 업로드 버킷의 정책은 S3 스택이 아니라 이 스택이 가집니다. 다른 곳에서 버킷 정책을 또 만들면 서로 덮어쓰므로, 정책 문장이 더 필요하면 여기에 더합니다.
- 도메인을 바꾸거나 더하려면 먼저 ACM에 이름을 넣어 apply합니다. 인증서가 없으면 precondition이 apply를 막습니다.
