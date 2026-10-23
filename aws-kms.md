# KMS (sops 키)

sops 로 비밀 파일을 암호화할 때 쓰는 KMS 키 두 개와, 그 키를 쓰는 IAM 역할 두 개를 만든다. 저장소에 커밋하는 암호화 파일(`secrets.sops.yml`, `users.sops.yml`)은 모두 이 키로 잠기고, Atlantis 쪽 비밀도 이 키를 쓴다. 그래서 Atlantis 보다 먼저 관리자가 직접 적용한다.

경로: [`terraform/aws/kms/grandis-nova/ap-northeast-2`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/kms/grandis-nova/ap-northeast-2), 모듈 [`terraform/aws/kms/_modules/sops`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/kms/_modules/sops)

## 한눈에 보기

| 항목 | common | secure |
| --- | --- | --- |
| 용도 | 애플리케이션 비밀 (서비스 비밀, Grafana 사용자 목록) | 인프라 자격증명 (GitHub 토큰 등, atlantis-deploy 쪽) |
| 키 별칭 | `alias/sops-grandis-nova` | `alias/secure_sops-grandis-nova` |
| 역할 | `nova-sops-common` | `nova-sops-secure` |
| 키 자동 교체 | 켬 | 켬 |
| 삭제 대기 | 30일 | 30일 |

| 항목 | 값 |
| --- | --- |
| state 키 | `prod/sops/terraform.tfstate` (원격 상태 맵 이름도 `sops`) |
| Atlantis | 프로젝트 `sops`, 층 0. `../../_modules/sops/*.tf` 가 바뀌어도 plan |

## 설계 결정

### 키를 직접 쓰지 않고 역할을 거쳐 쓴다

[`.sops.yaml`](https://github.com/Grandis-2/nova-infra/blob/main/.sops.yaml) 의 규칙에는 키 ARN 과 역할 ARN 을 `+` 로 이어 적는다. sops 는 이 역할을 assume 한 뒤 그 자격증명으로 KMS 를 부른다. 키 정책은 계정 루트에 관리 권한(`kms:*`)을, 그 역할에만 사용 권한(`Encrypt`, `Decrypt`, `ReEncrypt*`, `GenerateDataKey*`, `DescribeKey`)을 준다.

```hcl
{
  Sid       = "UseForSops"
  Principal = { AWS = aws_iam_role.sops[each.key].arn }
  Action    = ["kms:Encrypt", "kms:Decrypt", "kms:ReEncrypt*", "kms:GenerateDataKey*", "kms:DescribeKey"]
}
```

이렇게 하면 "누가 비밀을 풀 수 있나"가 "누가 이 역할을 assume 할 수 있나"로 바뀐다. 역할의 신뢰 주체는 계정 루트라서, IAM 정책으로 `sts:AssumeRole` 을 따로 허용받은 주체만 실제로 쓸 수 있다.

| 주체 | 역할을 쓸 수 있나 |
| --- | --- |
| Atlantis 태스크 역할 | 쓸 수 있다. 권한은 atlantis-deploy 저장소가 준다 |
| 관리자 (비상 관리자 역할) | 쓸 수 있다 |
| 로컬 읽기 전용 역할 | 쓸 수 없다 |

그 결과 sops 파일을 풀어야 plan 이 되는 [secretsmanager](aws-secretsmanager) 와 [cognito](aws-cognito) 스택은 Atlantis 나 관리자 세션에서만 plan 된다. 평소 자격증명으로는 비밀 원문을 볼 수 없다는 것이 이 구조로 얻는 것이고, 로컬에서 이 두 스택을 plan 해 볼 수 없다는 것이 대가다.

키 정책에 사용 주체를 하나씩 나열하는 방법도 있지만, 그러면 주체를 바꿀 때마다 키 정책을 고쳐야 하고 그 키 정책이 이 저장소와 atlantis-deploy 양쪽에 걸친다. 역할 하나를 사이에 두면 키 정책은 고정되고, 누가 쓸지는 각 저장소의 IAM 정책에서 정한다.

### 키를 용도별로 둘로 나눈다

앱 비밀과 인프라 자격증명은 볼 수 있는 사람과 새어 나갔을 때의 피해가 다르다. 키와 역할을 따로 두면 한쪽 역할 권한만 줄 수 있다. 이 저장소의 `.sops.yaml` 은 두 규칙 모두 common 키를 쓴다. secure 키는 이 저장소의 파일에는 쓰이지 않는다.

### 자동 교체는 켜고, 삭제는 30일 기다린다

`enable_key_rotation = true` 라서 KMS 가 키 재료를 해마다 교체한다. 이전 재료도 남아 있으므로 예전에 암호화한 sops 파일은 그대로 풀린다. 키를 잘못 지우면 그 키로 잠근 파일은 영영 풀 수 없으므로, 삭제 대기 기간은 최대인 30일로 두었다.

### 역할 이름은 `nova-` 로 시작한다

역할 이름은 모듈 변수 `role_name_prefix = "${var.product}-sops"` 로 만든다. Atlantis 의 Terraform 역할은 `nova-*` 이름의 IAM 리소스만 관리할 수 있어서, 이 접두사를 벗어나면 Atlantis 가 이 역할을 고치지 못한다.

## 다른 스택과의 연결

이 스택은 다른 스택의 원격 상태를 읽지 않는다. output 은 세 개다.

| output | 내용 | 쓰는 곳 |
| --- | --- | --- |
| `sops_kms` | `common`, `secure` → `<키 ARN>+<역할 ARN>` | `.sops.yaml` 의 `kms` 값 |
| `sops_role_arns` | `common`, `secure` → 역할 ARN | atlantis-deploy 가 Atlantis 태스크 역할에 assume 권한을 줄 때 |
| `sops_key_arns` | `common`, `secure` → 키 ARN | 참고용 |

`remote_state_global.tf` 에 `sops` 항목이 있지만 이 저장소에서 그것을 읽는 스택은 없다. sops 파일을 푸는 스택은 키를 원격 상태로 받지 않고, sops provider 가 파일 안에 적힌 키와 역할 정보로 푼다.

## 운영 메모

- `.sops.yaml` 에 넣을 값은 `./scripts/tf.sh aws/kms/grandis-nova/ap-northeast-2 output sops_kms` 로 확인한다.
- 이 스택은 Atlantis 보다 먼저 있어야 한다(Atlantis 비밀도 이 키로 잠긴다). 새 계정에서는 [init](aws-init) 다음에 관리자 세션에서 `TF_ALLOW_LOCAL_WRITE=1` 로 적용한다.
- 키나 역할을 바꾸는 변경(`for_each` 키, 별칭, 역할 이름)은 이미 커밋한 모든 sops 파일에 영향을 준다. sops 파일에는 암호화할 때 쓴 키와 역할 ARN 이 적혀 있으므로, 옛 키를 지우기 전에 모든 파일을 새 키로 다시 잠가야 한다.
- sops 파일을 고치는 일상 작업은 `scripts/app-secrets.sh` 를 관리자 세션에서 실행한다. 스크립트 안에서 sops 가 `nova-sops-common` 역할을 빌린다.
