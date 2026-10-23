# Edge

ALB 앞에 서는 CloudFront 배포 세 개와 WAF 두 개, 그리고 Route 53 레코드를 만듭니다. API(`api.grandis-nova.link`)와 Grafana(`grafana.…`)와 브라우저 RUM 수집(`rum.…`) 요청은 모두 이 스택의 CloudFront를 거쳐 같은 ALB로 들어갑니다.

코드는 [`terraform/aws/edge/grandis-nova`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/edge/grandis-nova)에 있습니다.

| 배포 | Host 전달 | WAF | 원본 읽기 시간 초과 |
| --- | --- | --- | --- |
| API | 넘기지 않음 | `nova-prod-cloudfront` | 60초 |
| Grafana | 넘김 | 없음 | 60초 |
| RUM | 넘김 | `nova-prod-rum` | 30초 |

세 배포 모두 원본은 `origin.api.grandis-nova.link`(ALB)이고, 캐시를 끄고, 접근 로그를 S3 로그 버킷에 남깁니다. 원본 읽기 시간 초과 60초는 ALB의 idle timeout 65초보다 짧게 잡은 값입니다.

## 설계 결정

### ALB에는 CloudFront를 거쳐야만 닿습니다

[보안 그룹](aws-securitygroup)이 ALB의 443을 CloudFront 대역에만 열고, ALB 리스너 규칙이 `X-Origin-Verify` 헤더 값이 맞는 요청만 서비스로 넘깁니다. CloudFront 대역에는 다른 사람의 배포도 들어 있으므로 헤더가 두 번째 벽입니다. 헤더 값은 [ECS](aws-ecs) 스택이 만든 난수인데, 원격 상태로 읽으면 sensitive 표시가 풀립니다. 저장소가 공개되어 있고 Atlantis가 plan 결과를 PR 댓글로 달기 때문에, 이 스택에서 `sensitive()`로 다시 감쌉니다.

### API 응답은 캐시하지 않고, Grafana와 RUM은 배포를 따로 둡니다

재고나 대기 순번이 지난 값으로 보이면 안 되므로 API 배포는 캐시를 끕니다. API 배포는 원본 이름으로 인증서를 검증해야 하므로 Host 헤더를 넘기지 않습니다.

Grafana는 사정이 다릅니다. ALB의 Cognito 로그인은 로그인 뒤 돌아올 주소를 Host 헤더로 만들기 때문에, Host를 넘기는 배포가 따로 필요합니다. 이 배포에는 WAF를 붙이지 않았습니다. 앞에서 [Cognito](aws-cognito)가 막고 있고, 관리형 규칙이 PromQL이나 LogQL이 담긴 요청 본문을 공격으로 오인하기 때문입니다.

RUM은 프런트의 Faro SDK가 브라우저에서 바로 `POST /collect`로 보내는 공개 경로입니다. API의 WAF 규칙은 오류 스택이나 HTML 조각이 든 본문을 공격으로 보므로, 이 용도에 맞게 좁힌 규칙을 가진 배포를 따로 두었습니다. 그래서 수집을 끄거나 바꾸어도 API에는 영향이 없습니다.

### WAF는 CloudFront에만 겁니다

ALB는 CloudFront를 거친 요청만 받으므로, ALB에도 WAF를 걸면 같은 요청을 두 번 검사하고 오탐도 두 번 납니다. Web ACL은 CloudFront 범위라서 us-east-1에 만듭니다. `waf_block_mode` 하나로 모든 규칙을 차단과 집계 사이에서 바꿀 수 있으며, 지금은 차단입니다.

### API WAF는 관리형 규칙을 표시만 하고, 차단은 규칙 하나가 맡습니다

API WAF는 CommonRuleSet, KnownBadInputs, IP 평판 목록의 세 관리형 그룹을 씁니다. 알려진 규칙은 모두 규칙 단위로 집계(Count)로 바꾸고, 그 라벨을 모아 `ManagedRuleBlock` 규칙 하나가 차단합니다. 그룹 전체를 집계로 두면 그룹 안의 차단 규칙에서 평가가 멈추어 뒤 규칙의 라벨이 붙지 않습니다. 또한 차단 규칙마다 사용자 지정 응답을 달면 응답 헤더 수가 Web ACL 한도를 넘기 때문에, 차단하는 규칙을 하나로 모았습니다.

오탐이 나는 규칙 다섯 개는 경로에 따라 예외를 둡니다.

| 관리형 규칙 | 오탐 원인 | 처리 |
| --- | --- | --- |
| `EC2MetaDataSSRF_BODY` | 카카오 콜백 본문의 `redirectUri` | 카카오 콜백 경로에서만 통과 |
| `EC2MetaDataSSRF_COOKIE` | 프런트 쿠키에 든 URL | 표시만 함 |
| `SizeRestrictions_BODY` | 관리자 API와 주문 생성의 큰 본문 | 해당 경로는 Content-Length 상한으로 대신 검사 |
| `GenericLFI_BODY`, `CrossSiteScripting_BODY` | 이미지 바이트 | 이미지 업로드 경로에서만 통과 |

8KB 검사에서 뺀 경로는 Content-Length로 상한을 따로 둡니다. 이미지 업로드는 약 10MiB, 그 밖의 관리자 API는 512KB, 주문은 64KB이며, 헤더가 없는 요청은 막습니다. 이 예외는 관리자 API와 주문에 토큰이 있어야 닿고, 앱이 이미지를 JPEG와 PNG로만 받아 다시 인코딩한다는 전제에 기대고 있습니다. SVG를 받거나 원본을 그대로 저장하게 되면 예외를 다시 검토해야 합니다.

### 대기열은 요청 수 제한을 따로 셉니다

`/api/` 아래 요청은 IP 하나당 5분에 3,000건으로 제한하고, 대기열 경로(`/api/v1/preorders/queue`)는 300,000건으로 따로 셉니다. 대기자는 2~4초마다 순번을 조회하므로 한 사람이 5분에 100건쯤 보냅니다. 회사나 학교나 통신사 CGNAT처럼 공인 IP 하나 뒤에 사람이 많으면 3,000건에 금방 닿기 때문에, 대기열은 약 3,000명분을 허용하고 한 사람의 과다 조회는 앱이 막습니다. 부하 시험 헤더가 맞는 요청은 두 요청 수 제한에서만 빠지고, 나머지 규칙은 그대로 받습니다.

### WAF가 끝낸 응답도 앱과 같은 모양으로 돌려줍니다

프런트는 `error.message`를 그대로 화면에 보여 줍니다. 그래서 WAF의 차단 응답 본문을 앱의 실패 응답과 같은 JSON으로 만들고, 메시지도 사용자에게 보여 줄 수 있는 한국어로 썼습니다. WAF 응답은 앱의 CORS 처리를 거치지 않으므로 CORS 헤더도 직접 붙입니다. RUM WAF는 `/collect` 경로와 본문 크기와 요청 수만 검사하며, 차단 응답은 WAF 기본 403입니다.

## 다른 스택과의 관계

[ECS](aws-ecs)에서 ALB와 원본 확인 헤더를, [ACM](aws-acm)에서 인증서를, [보안 그룹](aws-securitygroup)에서 ALB 포트를, [S3](aws-s3)에서 로그 버킷을 읽습니다. 이미지 배포는 [CDN](aws-cdn) 스택에 있습니다. 로그 버킷에 쌓인 접근 로그는 [엣지 로그 Lambda](functions-edge-logs)가 읽어 OTel 게이트웨이로 보냅니다.

## 운영할 때 주의할 점

- 보안 그룹의 `alb_origin_port`가 API 배포의 원본 프로토콜과 다르면 오류 없이 모든 요청이 시간 초과로 끝납니다. 그래서 precondition이 이런 apply를 미리 막습니다.
- 원본 확인 헤더를 바꿀 때는 ECS에서 새 값을 만들고 이 스택과 LGTM을 이어서 apply합니다. 그 사이에는 CloudFront가 옛 값을 보내므로 API가 404를 돌려줍니다.
- AWS가 관리형 그룹에 새 규칙을 더하면 그 규칙은 집계 목록에 없으므로 WAF 기본 403으로 막습니다. 새 라벨을 확인해 `managed_count_rules`와 `managed_block_labels`에 더합니다.
- WAF 로그는 켜 두지 않았습니다. 차단 원인은 CloudWatch 지표와 WAF 콘솔의 샘플 요청으로 확인합니다.
