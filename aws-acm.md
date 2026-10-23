# ACM

API, Grafana, RUM 수집 주소에 쓸 TLS 인증서를 만듭니다. 주소마다 서울 리전(ALB용)과 us-east-1(CloudFront용)에 한 장씩 만들고, Route 53 레코드로 DNS 검증을 합니다.

코드는 [`terraform/aws/acm/grandis-nova/ap-northeast-2`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/acm/grandis-nova/ap-northeast-2)에 있습니다.

| 인증서 | 리전 | 이름 | 쓰는 곳 |
| --- | --- | --- | --- |
| `alb` | 서울 | `api.grandis-nova.link`, `origin.api.grandis-nova.link` | ALB HTTPS 리스너 |
| `cloudfront` | us-east-1 | `api.grandis-nova.link`, `cdn.grandis-nova.link` | API 배포, 이미지 배포 |
| `grafana_alb`, `rum_alb` | 서울 | `grafana.…`, `rum.…` | ALB 리스너에 SNI로 추가 |
| `grafana_cloudfront`, `rum_cloudfront` | us-east-1 | `grafana.…`, `rum.…` | Grafana 배포, RUM 배포 |

프런트 주소(`www`와 apex)는 Vercel이 관리하므로 이 스택에서 다루지 않습니다.

## 설계 결정

### 같은 이름이라도 리전마다 한 장씩 만듭니다

CloudFront는 us-east-1의 인증서만 붙일 수 있고, ALB는 자신이 있는 서울 리전의 인증서만 씁니다. CloudFront에서 ALB로 가는 구간도 HTTPS인데, ALB의 기본 DNS 이름에 맞는 인증서는 발급받을 수 없습니다. 그래서 `origin.api.grandis-nova.link`라는 원본 전용 이름을 ALB 인증서에 넣고, CloudFront는 이 이름으로 ALB에 연결합니다.

### 인증서는 독립된 스택으로 둡니다

인증서는 ALB를 만드는 ECS 스택과, CloudFront를 만드는 Edge 스택과 CDN 스택이 함께 씁니다. Edge에 두면 Edge와 ECS가 서로를 읽는 순환이 생기고, ECS에 두면 아래층인 CDN이 위층인 ECS를 읽어야 합니다. 인증서를 아래층의 독립된 스택으로 떼어 내서 세 스택이 모두 아래층만 읽게 했습니다.

### API, Grafana, RUM은 인증서를 따로 씁니다

인증서에 이름을 더하거나 빼면 ACM은 인증서를 새로 만듭니다. Grafana 주소를 API 인증서에 넣어 두면 Grafana 때문에 API 인증서까지 교체되므로, 주소마다 인증서를 나누었습니다. Grafana와 RUM 배포는 사용자의 Host 헤더를 ALB까지 넘기고, CloudFront는 그 이름으로 원본 인증서를 검증합니다. 그래서 두 주소는 ALB 쪽에도 인증서가 한 장씩 필요합니다.

서울과 us-east-1 인증서는 같은 도메인에 같은 검증 레코드를 받으므로, 검증 레코드는 도메인마다 하나만 만듭니다. 모든 인증서에 `create_before_destroy`를 걸어서, 교체될 때 새 인증서가 먼저 발급되고 리스너와 배포가 옮겨 간 다음에 옛 인증서가 지워지게 했습니다.

## 다른 스택과의 관계

이 스택은 다른 스택의 상태를 읽지 않습니다. 검증이 끝난 인증서 ARN을 출력하므로, [ECS](aws-ecs), [Edge](aws-edge), [CDN](aws-cdn), [LGTM](monitoring-lgtm)은 발급이 끝나기 전의 인증서를 붙이지 않습니다. [CloudWatch](monitoring-cloudwatch) 스택도 인증서 ARN을 읽어 만료 경보를 겁니다.

## 운영할 때 주의할 점

- `grafana_domain_name`은 [Cognito](aws-cognito) 스택에도 같은 값으로 들어 있습니다. 두 스택이 같은 층이라 상태를 읽지 않으므로, 바꿀 때는 두 곳을 함께 고칩니다.
- CDN에 새 이름을 붙이려면 먼저 이 스택의 `subject_alternative_names`에 넣어 apply합니다. 이때 CloudFront 인증서가 다시 만들어지므로 API 배포의 인증서도 함께 바뀝니다.
- `domain_name`을 비우면 인증서를 하나도 만들지 않습니다. 이때는 Edge의 `domain_name`도 비우고 [보안 그룹](aws-securitygroup)의 `alb_origin_https`도 `false`로 맞춥니다.
