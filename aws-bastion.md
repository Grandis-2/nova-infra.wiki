# Bastion

사람이 운영 DB(RDS for MySQL)에 접속할 때 거쳐 가는 작은 EC2 한 대를 만든다. SSH 포트와 키페어 없이 Session Manager 포트포워딩으로만 들어간다.

경로: [`terraform/aws/bastion/nova_apnortheast2`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/bastion/nova_apnortheast2)

## 한눈에 보기

| 항목 | 값 |
| --- | --- |
| 인스턴스 | `nova-prod-bastion`, `t4g.nano` |
| AMI | 최신 Amazon Linux 2023 ARM (SSM 파라미터에서 조회), 이후 갱신은 수동 |
| 위치 | app 서브넷 첫 번째(`ap-northeast-2a`), 공인 IP 없음 |
| 보안 그룹 | `nova-prod-bastion-sg`: 인바운드 없음, 아웃바운드 전부 |
| IAM | 인스턴스 프로파일 `nova-prod-bastion`, `AmazonSSMManagedInstanceCore` 만 |
| 디스크 | 루트 8GiB gp3, 암호화 |
| 메타데이터 | IMDSv2 강제, hop limit 1 |
| 설치 | `mariadb105` (MySQL 클라이언트) |
| 켜고 끄기 | `enabled` 변수 (지금은 기본값 `true`) |

## 설계 결정

### 왜 bastion 이 필요한가

RDS 는 db 서브넷에 있고 공개 접근이 없다. [보안 그룹](aws-securitygroup) 은 RDS 3306 을 DB 를 쓰는 서비스, 마이그레이션 태스크, obs(mysqld_exporter), 그리고 bastion 에만 연다. 데이터 확인이나 수동 보정처럼 사람이 SQL 을 직접 실행해야 할 때 VPC 안에서 출발하는 경로가 하나는 있어야 하고, 그 경로가 bastion 이다.

Valkey 로 가는 규칙은 없다. bastion 으로는 DB 만 본다.

### SSH 대신 Session Manager 포트포워딩

SSH 를 쓰면 22 를 어딘가에 열고 키를 나눠 갖고 관리해야 한다. Session Manager 는 인스턴스의 SSM 에이전트가 밖으로 연결을 맺는 방식이라 인바운드 규칙이 필요 없고, 접근은 IAM 권한으로 통제된다. 키페어를 만들지 않으므로 유출될 키도 없다.

접속은 로컬 포트를 RDS 로 포워딩한다.

```sh
aws ssm start-session \
  --target <bastion_instance_id> \
  --document-name AWS-StartPortForwardingSessionToRemoteHost \
  --parameters '{"host":["<RDS 엔드포인트>"],"portNumber":["3306"],"localPortNumber":["13306"]}'
```

그 뒤 로컬의 MySQL 클라이언트로 `127.0.0.1:13306` 에 접속한다. 인스턴스 안에서 직접 작업해야 할 때는 `aws ssm start-session --target …` 으로 셸을 연다. 그때 쓰라고 `mariadb105` 를 설치해 둔다.

보안 그룹 변수 `admin_cidrs` 를 채우면 비상용 SSH(22)를 열 수 있지만, 이 인스턴스에는 키페어가 없어 그것만으로는 들어갈 수 없다. 지금은 비어 있다.

### app 서브넷에 공인 IP 없이 둔다

SSM 에이전트는 AWS API 로 나가는 연결만 있으면 되므로 public 서브넷이나 공인 IP 가 필요 없다. Interface 엔드포인트를 꺼 둔 지금은 NAT 를 거쳐 SSM 에 붙는다. 엔드포인트를 켜면 엔드포인트 SG 에 bastion 의 443 이 이미 열려 있어 그쪽으로 붙는다.

### 가장 작게, 상태 없이

포트포워딩만 하므로 `t4g.nano` 면 된다. 인스턴스에 지켜야 할 데이터가 없으니 `user_data` 가 바뀌면 인스턴스를 새로 만들게 했다(`user_data_replace_on_change`). 잃는 것은 인스턴스 ID 뿐이다.

AMI 는 SSM 공개 파라미터에서 최신 AL2023 을 읽지만 `ignore_changes = [ami]` 로 묶었다. 새 AMI 가 나올 때마다 plan 에 교체가 뜨지 않게 하려는 것이다. 대신 OS 갱신은 사람이 챙겨야 한다.

## 다른 스택과의 연결

- 읽는 것
  - [VPC](aws-vpc): `app_subnet_ids[0]`
  - [보안 그룹](aws-securitygroup): `bastion_security_group_id`
  - [IAM](aws-iam): `bastion_instance_profile`
- 내보내는 것: `bastion_instance_id` (`start-session --target` 에 넣는 값)

RDS SG 의 bastion 인바운드 규칙과 엔드포인트 SG 의 443 규칙은 보안 그룹 스택이 만든다.

## 운영 메모

- Atlantis 실행 순서에서 5층이다. VPC, 보안 그룹, IAM 이 먼저 있어야 한다.
- AMI 를 갱신하려면 `terraform apply -replace=aws_instance.this[0]` 처럼 교체를 지정한다. 인스턴스 ID 가 바뀌므로 접속 명령의 `--target` 도 바뀐다.
- DB 작업이 없는 기간에는 `enabled = false` 로 내릴 수 있다. 다시 켜면 인스턴스 ID 가 새로 생긴다.
- 인스턴스가 AZ a 에만 있다. 그 AZ 에 장애가 나면 bastion 으로 접속할 수 없다. 급하면 `main.tf` 의 `app_subnet_ids[0]` 을 `[1]` 로 바꿔 다시 만든다.
