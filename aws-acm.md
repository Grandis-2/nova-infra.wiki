# ACM

API, Grafana, RUM 수집 주소의 TLS 인증서를 만든다. 주소 하나마다 서울 리전(ALB 용)과 us-east-1(CloudFront 용)에 한 장씩 두고, Route 53 의 DNS 레코드로 검증한다.

경로: [`terraform/aws/acm/grandis-nova/ap-northeast-2`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/acm/grandis-nova/ap-northeast-2)

## 한눈에 보기

| 인증서 | 리전 | 이름 | 쓰는 곳 |
| --- | --- | --- | --- |
| `alb` | ap-northeast-2 | `api.grandis-nova.link`, `origin.api.grandis-nova.link` | [ECS](aws-ecs) 의 ALB HTTPS 리스너 기본 인증서 |
| `cloudfront` | us-east-1 | `api.grandis-nova.link`, `cdn.grandis-nova.link` | [Edge](aws-edge) 의 API 배포, [CDN](aws-cdn) 의 이미지 배포 |
| `grafana_alb` | ap-northeast-2 | `grafana.grandis-nova.link` | ALB 리스너에 SNI 로 추가 ([LGTM](monitoring-lgtm)) |
| `grafana_cloudfront` | us-east-1 | `grafana.grandis-nova.link` | Edge 의 Grafana 배포 |
| `rum_alb` | ap-northeast-2 | `rum.grandis-nova.link` | ALB 리스너에 SNI 로 추가 ([LGTM](monitoring-lgtm)) |
| `rum_cloudfront` | us-east-1 | `rum.grandis-nova.link` | Edge 의 RUM 수집 배포 |

호스팅 영역은 `grandis-nova.link` 이고 검증 방식은 모두 DNS 다. 프런트(`www`, apex)는 Vercel 이 쓰므로 여기서 다루지 않는다.

## 설계 결정

### 리전마다 한 장씩 만든다

CloudFront 는 us-east-1 의 ACM 인증서만 붙일 수 있다. 반면 ALB 는 자기 리전(서울)의 인증서만 쓴다. 그래서 같은 이름이라도 두 리전에 한 장씩 필요하다. us-east-1 쪽은 공용 `provider_us_east_1.tf`(별칭 `aws.us_east_1`)로 만든다.

ALB 인증서가 있어야 CloudFront → ALB 구간도 HTTPS 로 간다. CloudFront 는 ALB 의 기본 DNS 이름(`*.elb.amazonaws.com`)으로 붙으면 그 이름에 맞는 인증서가 없어 검증에 실패한다. 그래서 `origin.api.grandis-nova.link` 라는 원본 전용 이름을 ALB 인증서에 넣고, Edge 스택이 이 이름의 A 레코드를 ALB 로 만들어 그 이름으로 붙는다.

### 인증서는 별도 스택으로 둔다

ALB 를 만드는 ECS 스택과 CloudFront 를 만드는 Edge 스택이 모두 인증서를 쓴다. Edge 는 ECS 의 ALB 를 읽으므로, 인증서를 둘 중 하나에 두면 순환이 생기거나 apply 순서가 꼬인다. 인증서를 2층의 독립 스택으로 두면 ECS(5층)와 Edge(6층)가 모두 아래층을 읽기만 한다.

### API, Grafana, RUM 은 인증서를 따로 쓴다

인증서의 이름 목록(SAN)을 바꾸면 ACM 은 인증서를 새로 만든다. Grafana 나 RUM 주소를 API 인증서에 더하면 API 가 쓰는 인증서까지 교체된다. 주소마다 따로 두면 하나를 더하거나 빼도 다른 주소는 건드리지 않는다.

Grafana 와 RUM 의 CloudFront 배포는 사용자의 `Host` 헤더를 ALB 로 그대로 넘긴다. CloudFront 는 이때 그 Host 이름으로 SNI 를 보내고 인증서를 검증하므로, ALB 도 `grafana.…`, `rum.…` 인증서를 갖고 있어야 한다. 그래서 두 주소는 ALB 쪽에도 한 장씩 있다. 반면 `cdn.grandis-nova.link` 는 S3 를 원본으로 하므로 CloudFront 인증서에만 들어간다.

### 검증 레코드는 도메인마다 하나

ACM 은 같은 계정, 같은 도메인에 같은 검증 CNAME 을 준다. 그래서 서울과 us-east-1 인증서가 레코드 하나를 같이 쓴다. `aws_route53_record.validation` 의 `for_each` 키는 변수로 이미 아는 도메인 목록으로 정한다. 인증서가 만들어지기 전에는 검증 정보를 모르므로, 그 값으로 키를 만들면 첫 plan 에서 `for_each` 를 계산하지 못한다.

인증서 리소스에는 모두 `create_before_destroy` 가 걸려 있다. 이름이 바뀌어 교체될 때 새 인증서가 먼저 발급되고, 쓰던 리스너와 배포가 새 ARN 으로 옮겨 간 뒤에 옛 인증서가 지워진다.

## 다른 스택과의 연결

- 읽는 것: 없다. 호스팅 영역은 `route53_zone_name` 으로 찾는다.
- 내보내는 것: 검증이 끝난 인증서 ARN 을 내보낸다(`aws_acm_certificate_validation` 의 ARN). 다른 스택이 발급 전 인증서를 붙이지 않게 하려는 것이다.

| output | 읽는 스택 |
| --- | --- |
| `alb_certificate_arn` | ECS (ALB HTTPS 리스너) |
| `cloudfront_certificate_arn` | Edge, CDN |
| `grafana_alb_certificate_arn`, `rum_alb_certificate_arn` | LGTM (리스너 인증서 추가) |
| `grafana_cloudfront_certificate_arn`, `rum_cloudfront_certificate_arn` | Edge |
| `grafana_domain_name`, `rum_domain_name` | Edge (배포를 만들지 판단), LGTM (리스너 규칙의 Host 조건) |

## 운영 메모

- `domain_name` 을 비우면 인증서를 하나도 만들지 않는다. 그때 Edge 는 CloudFront 기본 주소와 HTTP 원본으로 뜨고, [보안 그룹](aws-securitygroup) 의 `alb_origin_https` 도 `false` 로 맞춰야 한다.
- `grafana_domain_name` 은 [Cognito](aws-cognito) 스택에도 같은 값이 따로 들어 있다(같은 층이라 원격 상태로 읽지 않는다). 바꿀 때는 두 곳을 함께 고친다.
- CDN 에 새 이름을 붙이려면 먼저 이 스택의 `subject_alternative_names` 에 넣어 apply 한다. CloudFront 인증서가 다시 만들어지므로 API 배포의 인증서도 함께 바뀐다.
