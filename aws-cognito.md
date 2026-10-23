# Cognito

Grafana(`grafana.grandis-nova.link`) 로그인에 쓰는 Cognito 사용자 풀을 하나 만듭니다. 이 저장소에서 Cognito를 쓰는 곳은 Grafana뿐입니다. 스스로 가입하는 길은 막아 두었고, 사용자는 sops로 암호화한 `users.sops.yml`에 이메일을 적어 PR로만 더합니다.

코드는 [`terraform/aws/cognito/grandis-nova/ap-northeast-2`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/cognito/grandis-nova/ap-northeast-2)에 있습니다.

| 항목 | 값 |
| --- | --- |
| 사용자 풀 | `nova-prod-grafana`, 삭제 보호 켬, 이메일로 로그인 |
| 비밀번호 | 12자 이상, 소문자와 대문자와 숫자 필수 |
| MFA | 선택, TOTP 앱만 사용 |
| 앱 클라이언트 | ALB용 하나, Grafana용 하나 |
| 로그인 화면 | Cognito 기본 도메인 |

## 설계 결정

### ALB와 Grafana가 모두 로그인을 확인하지만 비밀번호는 한 번만 묻습니다

ALB의 `authenticate-cognito`가 Grafana 앞을 막으므로, 풀에 없는 사람은 Grafana의 로그인 화면조차 볼 수 없습니다. 하지만 ALB 인증만으로는 Grafana가 누가 들어왔는지 알지 못합니다. 그래서 Grafana도 같은 풀로 generic OAuth 로그인을 합니다. 두 클라이언트가 같은 풀의 세션을 쓰기 때문에 Cognito는 비밀번호를 다시 묻지 않고, Grafana는 자동 로그인을 켜 두었으므로 사용자는 한 번만 로그인합니다.

ALB용 클라이언트의 secret은 ALB가 Cognito에서 직접 읽으므로 따로 저장하지 않습니다. Grafana용 클라이언트의 secret은 Secrets Manager에 넣고 obs 태스크가 읽습니다.

### 권한은 Cognito 그룹으로 정합니다

`users.sops.yml`의 `admin` 목록과 `editor` 목록에 적은 사용자는 각각 `grafana-admin` 그룹과 `grafana-editor` 그룹에 들어가고, `viewer` 목록에 적은 사용자는 그룹 없이 만들어집니다. Grafana는 로그인할 때마다 ID 토큰의 그룹을 Admin, Editor, Viewer 역할로 바꿉니다([LGTM](monitoring-lgtm)). 역할을 Grafana 화면에서 손으로 바꾸지 않고 파일에서 정하므로, 누가 어떤 권한을 받았는지가 PR 기록에 남습니다.

### 사용자 목록은 공개 저장소에 두되 이메일은 드러내지 않습니다

저장소와 Atlantis의 plan 댓글은 모두 공개되어 있습니다. 그래서 `users.sops.yml`을 [KMS](aws-kms) 키로 암호화하고, 사용자 리소스의 키에는 이메일 대신 이메일 해시의 앞 16자리를 씁니다. 이메일 값은 sensitive로 넘기므로 plan에는 해시만 보입니다.

파일 형식과 이메일 형식과 역할 중복은 plan 단계의 precondition이 검사합니다. Cognito가 apply 도중에 잘못된 값을 거부하면 일부 사용자만 만들어지고 초대 메일이 이미 나가 버리기 때문입니다. 평문 이메일은 비공개 S3에 있는 상태 파일에만 남으며, 이것은 Cognito 사용자 리소스의 특성상 피할 수 없습니다.

### 로그인 화면에는 Cognito 기본 도메인을 씁니다

사용자 지정 도메인을 쓰면 인증서와 DNS 레코드를 더 관리해야 합니다. 운영자 몇 명만 보는 로그인 화면이므로 인증서가 필요 없는 기본 도메인으로 충분합니다.

## 다른 스택과의 관계

이 스택은 다른 스택의 상태를 읽지 않습니다. 사용자 풀과 클라이언트 ID와 Grafana 클라이언트의 secret ARN을 출력하고, [LGTM](monitoring-lgtm) 스택이 이 값으로 ALB 리스너 규칙과 Grafana의 OAuth 설정을 만듭니다.

## 운영할 때 주의할 점

- 사용자를 더하거나 빼려면 `sops`로 `users.sops.yml`을 고친 뒤 PR을 올리고 apply합니다. 더하면 임시 비밀번호 메일이 가고, 빼면 계정이 지워집니다.
- 파일을 풀려면 KMS 복호화 권한이 필요합니다. 로컬의 읽기 전용 역할에는 이 권한이 없으므로, 이 스택은 Atlantis나 관리자만 plan할 수 있습니다.
- `grafana_domain_name`은 [ACM](aws-acm) 스택에도 같은 값으로 들어 있으므로 바꿀 때 두 곳을 함께 고칩니다.
- 사용자 풀은 삭제 보호가 켜져 있어서, 풀을 교체해야 하는 변경은 apply가 실패합니다. 앱 클라이언트를 다시 만들면 secret이 바뀌므로 Grafana 태스크를 새로 띄워야 합니다.
