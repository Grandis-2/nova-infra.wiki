# Bastion

사람이 운영 DB(RDS for MySQL)에 접속할 때 거쳐 가는 작은 EC2 인스턴스를 한 대 만듭니다. SSH 포트와 키페어 없이 Session Manager 포트포워딩으로만 들어갑니다.

코드는 [`terraform/aws/bastion/nova_apnortheast2`](https://github.com/Grandis-2/nova-infra/blob/main/terraform/aws/bastion/nova_apnortheast2)에 있습니다.

| 항목 | 값 |
| --- | --- |
| 인스턴스 | `t4g.nano`, Amazon Linux 2023 |
| 위치 | app 서브넷(`ap-northeast-2a`), 공인 IP 없음 |
| 보안 그룹 | 인바운드 없음 |
| IAM | `AmazonSSMManagedInstanceCore`만 부여 |
| 설치한 도구 | MySQL 클라이언트(`mariadb105`) |

## 설계 결정

### 사람이 DB에 닿는 길은 bastion 하나뿐입니다

RDS는 db 서브넷에 있고 공개 접근을 허용하지 않습니다. 데이터를 확인하거나 손으로 보정할 때는 VPC 안에서 출발하는 경로가 필요하므로, [보안 그룹](aws-securitygroup) 스택이 RDS의 3306을 bastion에도 열어 줍니다. Valkey에는 bastion 규칙이 없어서 bastion으로는 DB만 볼 수 있습니다.

### SSH 대신 Session Manager로 들어갑니다

SSH를 쓰면 22번 포트를 어딘가에 열고 키를 나누어 가져야 합니다. Session Manager는 인스턴스의 SSM 에이전트가 밖으로 연결을 맺으므로 인바운드 규칙이 필요 없고, 누가 들어올 수 있는지는 IAM 권한으로 정합니다. 키페어를 만들지 않으므로 유출될 키도 없습니다.

접속할 때는 로컬 포트를 RDS로 포워딩한 뒤, 로컬의 MySQL 클라이언트로 `127.0.0.1:13306`에 연결합니다.

```sh
aws ssm start-session \
  --target <bastion_instance_id> \
  --document-name AWS-StartPortForwardingSessionToRemoteHost \
  --parameters '{"host":["<RDS 엔드포인트>"],"portNumber":["3306"],"localPortNumber":["13306"]}'
```

SSM 에이전트는 밖으로 나가는 연결만 있으면 되므로 인스턴스를 공인 IP 없이 app 서브넷에 두었습니다. 지금은 NAT를 거쳐 SSM에 연결합니다.

### 가장 작은 인스턴스를 상태 없이 씁니다

포트포워딩만 하므로 `t4g.nano`로 충분합니다. 인스턴스에 지킬 데이터가 없으므로 `user_data`가 바뀌면 인스턴스를 새로 만듭니다. AMI는 처음 만들 때 최신 버전을 읽고 그 뒤로는 변경을 무시하므로, 새 AMI가 나와도 plan에 교체가 뜨지 않습니다. 그 대가로 OS 갱신은 사람이 직접 챙겨야 합니다.

## 다른 스택과의 관계

[VPC](aws-vpc)에서 서브넷을, [보안 그룹](aws-securitygroup)에서 bastion 보안 그룹을, [IAM](aws-iam)에서 인스턴스 프로파일을 읽습니다. 접속 명령의 `--target`에 넣을 `bastion_instance_id`를 출력합니다.

## 운영할 때 주의할 점

- AMI를 갱신하려면 `-replace`로 인스턴스 교체를 지정해 apply합니다. 인스턴스 ID가 바뀌므로 접속 명령의 `--target`도 바뀝니다.
- DB 작업이 없는 기간에는 `enabled = false`로 내릴 수 있습니다. 다시 켜면 인스턴스 ID가 새로 생깁니다.
- 인스턴스가 AZ a에만 있으므로 그 AZ에 장애가 나면 접속할 수 없습니다. 급할 때는 `main.tf`에서 서브넷을 두 번째 것으로 바꾸어 다시 만듭니다.
