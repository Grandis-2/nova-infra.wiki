# ECR

컨테이너 이미지 저장소를 만든다. `terraform/aws/ecr/grandis-nova/ap-northeast-2` 스택이 [application](application) 의 서비스마다 저장소 하나를 만들고, 서비스가 아닌 이미지(마이그레이션 등) 몇 개를 더한다. 이미지를 올리는 쪽은 be 와 mock 저장소의 release 워크플로이고, 이 스택은 저장소와 보관 규칙만 관리한다.

## 한눈에 보기

| 항목 | 값 |
|---|---|
| 저장소 이름 | `nova/<이름>`. be release 의 `ECR_NAMESPACE` 와 같아야 한다 |
| 저장소 | 서비스 10개 + `migration`, `mock-migration`, `batch` |
| 태그 변경 | `IMMUTABLE_WITH_EXCLUSION`. `latest` 만 덮어쓸 수 있다 |
| 스캔 | 푸시할 때 기본 스캔 (`scan_on_push = true`) |
| 암호화 | `AES256` (AWS 관리 키) |
| 삭제 | `force_delete = false`. 이미지가 남아 있으면 저장소를 지우지 않는다 |
| 수명 주기 | 태그 없는 이미지 3일 뒤 삭제, 고정 이미지 보호, 최근 15개만 보관 |

코드: [ecr 스택](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/ecr/grandis-nova/ap-northeast-2/main.tf)

## 설계 결정

### 저장소 목록은 서비스 정의에서 나온다

저장소 목록을 이 스택에 따로 적지 않는다. `locals_services.tf` 의 서비스 목록을 그대로 쓰므로, `application/` 에 폴더를 만들면 저장소가 함께 생긴다. `deploy: false` 인 서비스도 저장소는 만든다. 이미지가 없어 서비스를 띄우지 못하는 단계에서도 be 가 먼저 푸시할 곳이 있어야 하기 때문이다.

서비스가 아닌 저장소는 셋이다.

| 저장소 | 쓰임 |
|---|---|
| `migration` | Flyway 와 shop 스키마 SQL. be release 가 배포 전에 ECS 마이그레이션 태스크로 돌린다 |
| `mock-migration` | mock 저장소의 Flyway (`external_mock` 스키마) |
| `batch` | 정합성 검사와 사진 정리가 `batch-reconciliation` · `batch-imagecleanup` 으로 나뉘기 전의 이미지. 이미지가 남아 있어 지금은 지우지 않는다 |

처음 몇 개 저장소(member, catalog, preorder, order, payment, waitingroom, worker, batch)는 Terraform 밖에서 먼저 만들어졌다. `import` 블록이 `existing_repositories` 목록에 든 것만 이미지를 유지한 채 상태로 가져온다. 가져온 뒤에는 아무 동작도 하지 않고, 상태를 잃었을 때 다시 가져오는 데 쓴다.

### 태그는 덮어쓸 수 없고 latest 만 예외다

be release 는 이미지마다 커밋 SHA 태그와 버전 태그(`0.0.N-rM`)를 붙이고 `latest` 도 함께 옮긴다. 커밋 태그와 버전 태그를 불변으로 둬야 "이 태그 = 이 이미지" 가 성립하고, `service.yml` 의 `image_tag` 로 고정하거나 되돌릴 때 엉뚱한 이미지가 걸리지 않는다. `latest` 는 서비스 대부분이 따라가는 포인터라 움직여야 한다. 그래서 `IMMUTABLE_WITH_EXCLUSION` 에 `latest` 를 예외로 건다.

같은 커밋을 다시 빌드하면 커밋 태그는 이미 앞 이미지에 있어 붙지 않는다. 이때 새 이미지를 고를 수 있는 것은 리비전이 붙은 버전 태그뿐이다. 버전 태그를 따로 두는 이유다.

### 수명 주기: 고정한 이미지는 지우지 않는다

규칙은 우선순위 순서로 이미지를 하나씩 차지한다. 앞 규칙이 잡은 이미지는 뒤 규칙이 보지 않는다.

| 순서 | 규칙 | 이유 |
|---|---|---|
| 1 | 태그 없는 이미지는 푸시 3일 뒤 삭제 | 어느 태그도 가리키지 않는 이미지는 배포에 쓰이지 않는다 |
| 2 | `service.yml` 의 `image_tag` 로 고정한 이미지를 9999개 초과일 때만 삭제 (사실상 보관) | 3번 규칙보다 먼저 잡아서 지워지지 않게 한다 |
| 3 | 최근 15개만 남기고 삭제 | 되돌릴 후보로 충분한 수만 남긴다 |

2번 규칙은 고정한 서비스에만 생긴다. 커밋 해시는 접두사(`abc123*`)로 맞추고, 버전 태그는 이름 그대로 맞춘다. 버전 태그를 접두사로 맞추면 `0.0.3-r1*` 이 `r10` · `r11` 까지 잡아 버린다.

이 규칙이 없으면 생기는 문제가 있다. 오래된 이미지로 되돌려 둔 사이 새 release 가 15번 넘게 올라오면, 되돌린 이미지가 지워져 다음 태스크 기동이 실패한다.

### 스캔과 암호화

푸시할 때 저장소 단위 기본 스캔(`scan_on_push`)을 켠다. 레지스트리 단위 스캔 설정(Inspector 고급 스캔)은 이 저장소에 없다. 스캔 결과로 배포를 막는 장치도 없어서, 결과는 콘솔에서 직접 본다.

암호화는 AWS 관리 키(`AES256`)다. 고객 관리 KMS 키는 쓰지 않는다.

## 다른 스택과의 연결

이 스택은 다른 스택의 출력을 읽지 않는다. `locals_services.tf` 만 읽는다.

| 출력 | 읽는 스택 |
|---|---|
| `repository_urls` | [ECS](aws-ecs) (태스크 정의 이미지) |
| `repository_names` | [ECS](aws-ecs) (고정 이미지를 다이제스트로 찾기) |
| `repository_arns` | [IAM](aws-iam) (be · mock 의 GitHub 배포 역할 푸시 권한. mock 저장소는 mock 배포 역할에만 준다) |

## 운영 메모

- **새 서비스.** `application/` 에 폴더를 만들면 이 스택 plan 에 저장소가 생긴다. ecs 보다 먼저 apply 해야 ecs 가 저장소 URL 을 읽는다.
- **저장소 지우기.** `force_delete = false` 라 이미지가 남아 있으면 apply 가 실패한다. 이미지를 먼저 지우고 목록에서 뺀다. `batch` 저장소가 이 상태다.
- **고정을 풀 때.** `image_tag` 를 `latest` 로 돌리면 2번 규칙이 사라지고, 그 이미지는 다음 수명 주기 평가 때 3번 규칙에 따라 지워질 수 있다.
- **네임스페이스를 바꾸면** be release 의 `ECR_NAMESPACE` 도 같이 바꿔야 한다. 어긋나면 release 가 없는 저장소에 푸시한다.
