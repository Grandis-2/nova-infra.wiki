# Cognito

Grafana(`grafana.grandis-nova.link`) 로그인에 쓰는 Cognito 사용자 풀 하나를 만든다. 이 저장소에서 Cognito 를 쓰는 곳은 Grafana 뿐이다. 가입은 막아 두고, 사용자는 sops 로 암호화한 `users.sops.yml` 에 이메일을 적어 PR 로만 더한다.

경로: [`terraform/aws/cognito/grandis-nova/ap-northeast-2`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/cognito/grandis-nova/ap-northeast-2)

## 한눈에 보기

| 항목 | 값 |
| --- | --- |
| 사용자 풀 | `nova-prod-grafana`, 삭제 보호 켬, 아이디는 이메일 |
| 가입 | 관리자만 만든다(`allow_admin_create_user_only`). 임시 비밀번호 메일, 7일 유효 |
| 비밀번호 | 12자 이상, 소문자 · 대문자 · 숫자 필수, 기호 선택 |
| MFA | 선택(OPTIONAL), TOTP 앱만. SMS 는 쓰지 않음 |
| 계정 복구 | 확인된 이메일 |
| 로그인 화면 | Cognito 기본 도메인 `nova-prod-grafana.auth.ap-northeast-2.amazoncognito.com` |
| 앱 클라이언트 | `nova-prod-grafana-alb`(ALB 용), `nova-prod-grafana-app`(Grafana 용). 둘 다 code 흐름, secret 있음 |
| 그룹 | `grafana-admin`(우선순위 1), `grafana-editor`(우선순위 2) |
| 비밀 | Grafana 클라이언트 secret → Secrets Manager `nova-prod/ops/grafana/oauth-client-secret` |

## 설계 결정

### 로그인은 ALB 와 Grafana 에서 두 번, 비밀번호는 한 번

```mermaid
sequenceDiagram
  participant B as 브라우저
  participant CF as CloudFront(grafana)
  participant ALB
  participant C as Cognito
  participant G as Grafana
  B->>CF: grafana.grandis-nova.link
  CF->>ALB: Host, X-Origin-Verify
  ALB->>C: authenticate-cognito (alb 클라이언트)
  C-->>B: 로그인 화면, 이메일 + 비밀번호
  ALB->>G: 인증된 요청만 3000 으로
  G->>C: generic OAuth (grafana 클라이언트, PKCE)
  C-->>G: 같은 세션이라 바로 토큰 발급
```

Grafana 앞에 ALB 의 `authenticate-cognito` 를 둔 것은 Grafana 화면이 인터넷에 직접 열리지 않게 하려는 것이다. 풀에 없는 사람은 Grafana 의 로그인 화면조차 볼 수 없다. 다만 ALB 인증만으로는 Grafana 가 누가 들어왔는지, 어떤 역할인지 모른다. 그래서 Grafana 도 같은 풀로 generic OAuth 로그인을 한다. 두 클라이언트가 같은 풀의 세션을 쓰므로 ALB 에서 로그인한 사람에게 Cognito 가 비밀번호를 다시 묻지 않는다. Grafana 는 `AUTO_LOGIN` 이 켜져 있어 사용자는 로그인을 한 번 하는 것으로 느낀다.

ALB 용 클라이언트의 secret 은 ALB 가 Cognito 에서 직접 읽으므로 어디에도 따로 저장하지 않는다. Grafana 용 클라이언트의 secret 은 Secrets Manager 에 넣고 obs 태스크 실행 역할이 이름 규칙으로 읽는다.

### 역할은 Cognito 그룹으로 정한다

ID 토큰의 `cognito:groups` 를 Grafana 가 로그인할 때마다 역할로 바꾼다([LGTM](monitoring-lgtm) 의 `GF_AUTH_GENERIC_OAUTH_ROLE_ATTRIBUTE_PATH`).

| `users.sops.yml` 키 | Cognito 그룹 | Grafana 역할 |
| --- | --- | --- |
| `admin` | `grafana-admin` | Admin |
| `editor` | `grafana-editor` | Editor (Explore 사용) |
| `viewer` | 없음 | Viewer |

역할을 Grafana 안에서 손으로 바꾸지 않고 파일에서 정하므로, 누가 어떤 권한을 갖는지는 PR 기록에 남는다.

### 사용자 목록은 공개 저장소에 두되 이메일은 드러내지 않는다

저장소도, Atlantis 의 plan 댓글도 공개다. 그래서 이메일이 어디에도 평문으로 찍히지 않게 몇 가지를 맞췄다.

- `users.sops.yml` 은 [KMS](aws-kms) 의 common 키로 암호화한다. sops 는 값만 암호화하고 키는 평문으로 두므로 이메일은 반드시 목록의 값으로 적는다. `admin`, `editor`, `viewer` 키만 평문으로 보인다.
- `aws_cognito_user` 의 `for_each` 키는 이메일의 SHA-256 앞 16자리다. 아이디와 이메일 속성은 `sensitive` 로 넘기므로 plan 에는 해시와 `(sensitive value)` 만 보인다.
- 형식 검사(최상위 키, 이메일 형식, 역할 중복)는 `terraform_data.users_file_check` 의 precondition 이 plan 단계에서 한다. 오류 메시지에는 개수만 적고 이메일은 적지 않는다. Cognito 가 apply 도중 잘못된 값을 거부하면 일부 사용자만 만들어지고 메일이 나가 버리므로, 미리 막는 편이 낫다.

평문 이메일은 비공개 S3 의 상태 파일에만 남는다. Cognito 사용자 리소스가 아이디를 상태에 저장하므로 이것은 피할 수 없다.

### 로그인 화면은 Cognito 기본 도메인을 쓴다

`<접두사>.auth.<리전>.amazoncognito.com` 형태의 기본 도메인은 인증서가 필요 없다. 사용자 지정 도메인을 쓰면 인증서와 DNS 레코드를 더 관리해야 하는데, 운영자 몇 명이 보는 로그인 화면이라 그럴 이유가 없다.

## 다른 스택과의 연결

- 읽는 것: 없다. `grafana_domain_name` 은 변수로 받는다. [ACM](aws-acm) 과 같은 2층이라 원격 상태로 읽지 않는다.
- 내보내는 것: [LGTM](monitoring-lgtm) 이 읽는다.

| output | 쓰는 곳 |
| --- | --- |
| `user_pool_arn`, `alb_client_id`, `domain` | ALB 리스너 규칙의 `authenticate_cognito` |
| `grafana_client_id`, `auth_base_url` | Grafana generic OAuth 설정 |
| `issuer_url` | 지금 읽는 곳은 없다 |
| `grafana_client_secret_arn` | Grafana 컨테이너의 `GF_AUTH_GENERIC_OAUTH_CLIENT_SECRET` |

## 운영 메모

- 사용자를 더하거나 빼려면 `sops terraform/aws/cognito/grandis-nova/ap-northeast-2/users.sops.yml` 로 고친 뒤 PR 을 올리고 apply 한다. 더하면 임시 비밀번호 메일이 가고, 빼면 계정이 지워진다.
- `users.sops.yml` 을 풀려면 KMS 복호화 권한이 필요하다. 로컬의 읽기 전용 역할에는 이 권한이 없으므로 이 스택은 Atlantis 나 관리자만 plan 할 수 있다.
- `grafana_domain_name` 은 ACM 스택에도 같은 값이 있다. 바꿀 때 두 곳을 함께 고친다. 콜백 주소(`/oauth2/idpresponse`, `/login/generic_oauth`)가 이 값으로 만들어진다.
- 사용자 풀은 `deletion_protection = "ACTIVE"` 다. 지우면 사용자와 그룹이 모두 사라지므로 교체가 필요한 변경(예: `username_attributes`)은 apply 가 실패한다. 풀을 다시 만들면 사용자도 다시 만들어야 하므로 그런 변경은 피한다.
- 앱 클라이언트를 다시 만들면 secret 이 바뀐다. Secrets Manager 값은 Terraform 이 따라 갱신하지만, Grafana 태스크는 새로 띄워야 새 값을 읽는다.
