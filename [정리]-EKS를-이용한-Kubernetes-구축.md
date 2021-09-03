### Amazon Elastic Kubernetes Service)
- Amazon EKS : AWS 클라우드 또는 온프레미스에서 Kubernetes 애플리케이션을 시작, 실행 및 조정할 수 있는 유연성을 제공
- EKS가 Control Plane 역할을 하고 EC2가 Worker node 역할을 함
  - https://aws.amazon.com/ko/eks/?whats-new-cards.sort-by=item.additionalFields.postDateTime&whats-new-cards.sort-order=desc&eks-blogs.sort-by=item.additionalFields.createdDate&eks-blogs.sort-order=desc

### EKS 구축 - k8s-manage-system 구축 
1. 관리 서버 사용
- AWS EC2 instance를 생성해서 kubernetes manager server로 사용
2. Ubuntu 사용
- Window 경우 WSL(Window Subsystem for Linux) 설치
- PowerShell을 관리자 권한으로 실행
- 다음 명령어 입력 후 엔터
```
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux
```
- 설치 후 시스템 리부팅
3. EC2 instance 생성
- k8s manage system 역할
4. Elastic IP 주소 할당
- EIP를 EC2 instance와 연결하여 EC2 instance를 종료하여도 IP가 변경되지 않고 유지
5. EC2 instance 접속
- EC2 instance 생성 시 발급 받은 key를 통해 EC2 instance에 SSH 원격 접속

### EKS 구축 - 툴 설치