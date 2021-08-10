# EC2

### 3.1 EC2 (클라우드의 가상 서버)

- **EC2 인스턴스 시작** - 이미지 선택

# EC2

### 3.1 EC2 (클라우드의 가상 서버)

- **EC2 인스턴스 시작** - 이미지 선택

![EC2%200327417e55b94ae0ac252f87c02df9d4/Untitled.png](EC2%200327417e55b94ae0ac252f87c02df9d4/Untitled.png)

![EC2%200327417e55b94ae0ac252f87c02df9d4/Untitled%201.png](EC2%200327417e55b94ae0ac252f87c02df9d4/Untitled%201.png)

- **인스턴스 유형 선택** - 프리 티어 사용

![EC2%200327417e55b94ae0ac252f87c02df9d4/Untitled%202.png](EC2%200327417e55b94ae0ac252f87c02df9d4/Untitled%202.png)

- **인스턴스 구성** - 네트워크, 서브넷, 퍼블릭 IP 자동 할당 설정

![EC2%200327417e55b94ae0ac252f87c02df9d4/Untitled%203.png](EC2%200327417e55b94ae0ac252f87c02df9d4/Untitled%203.png)

- **스토리지 추가**

![EC2%200327417e55b94ae0ac252f87c02df9d4/Untitled%204.png](EC2%200327417e55b94ae0ac252f87c02df9d4/Untitled%204.png)

- **태그 추가** - 키, 값 입력

![EC2%200327417e55b94ae0ac252f87c02df9d4/Untitled%205.png](EC2%200327417e55b94ae0ac252f87c02df9d4/Untitled%205.png)

- **보안 그룹 구성** - 보안 그룹 이름 변경
- 규칙 추가

    소스 - 내 ip 지정 : 공유기의 public ip

    소스 - 위치 무관 : 0.0.0.0/0 (anywhere)

![EC2%200327417e55b94ae0ac252f87c02df9d4/Untitled%206.png](EC2%200327417e55b94ae0ac252f87c02df9d4/Untitled%206.png)

- **인스턴스 시작 검토** - 키 페어 생성 후 인스턴스 시작
- 키 페어 생성 위치 확인

![EC2%200327417e55b94ae0ac252f87c02df9d4/Untitled%207.png](EC2%200327417e55b94ae0ac252f87c02df9d4/Untitled%207.png)

- 터미널에서 SSH 접속 - Amazone AMI 접속 name : ec2-user

```bash
// 키페어 Downloads 디렉토리로 옮김
user@user-Aspire-E5-576:~$ sudo chmod 400 Downloads/0607.pem
user@user-Aspire-E5-576:~$ ssh -i Downloads/0607.pem ec2-user@ **public ip
-> AWS AMI가 ubuntu인 경우 ec2-user 대신 ubuntu**

![EC2%200327417e55b94ae0ac252f87c02df9d4/Untitled%201.png](EC2%200327417e55b94ae0ac252f87c02df9d4/Untitled%201.png)

- **인스턴스 유형 선택** - 프리 티어 사용

![EC2%200327417e55b94ae0ac252f87c02df9d4/Untitled%202.png](EC2%200327417e55b94ae0ac252f87c02df9d4/Untitled%202.png)

- **인스턴스 구성** - 네트워크, 서브넷, 퍼블릭 IP 자동 할당 설정

![EC2%200327417e55b94ae0ac252f87c02df9d4/Untitled%203.png](EC2%200327417e55b94ae0ac252f87c02df9d4/Untitled%203.png)

- **스토리지 추가**

![EC2%200327417e55b94ae0ac252f87c02df9d4/Untitled%204.png](EC2%200327417e55b94ae0ac252f87c02df9d4/Untitled%204.png)

- **태그 추가** - 키, 값 입력

![EC2%200327417e55b94ae0ac252f87c02df9d4/Untitled%205.png](EC2%200327417e55b94ae0ac252f87c02df9d4/Untitled%205.png)

- **보안 그룹 구성** - 보안 그룹 이름 변경
- 규칙 추가

    소스 - 내 ip 지정 : 공유기의 public ip

    소스 - 위치 무관 : 0.0.0.0/0 (anywhere)

![EC2%200327417e55b94ae0ac252f87c02df9d4/Untitled%206.png](EC2%200327417e55b94ae0ac252f87c02df9d4/Untitled%206.png)

- **인스턴스 시작 검토** - 키 페어 생성 후 인스턴스 시작
- 키 페어 생성 위치 확인

![EC2%200327417e55b94ae0ac252f87c02df9d4/Untitled%207.png](EC2%200327417e55b94ae0ac252f87c02df9d4/Untitled%207.png)

- 터미널에서 SSH 접속 - Amazone AMI 접속 name : ec2-user

```bash
// 키페어 Downloads 디렉토리로 옮김
user@user-Aspire-E5-576:~$ sudo chmod 400 Downloads/0607.pem
user@user-Aspire-E5-576:~$ ssh -i Downloads/0607.pem ec2-user@ **public ip
-> AWS AMI가 ubuntu인 경우 ec2-user 대신 ubuntu**