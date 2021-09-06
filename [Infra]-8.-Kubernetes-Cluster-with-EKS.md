### Amazon Elastic Kubernetes Service)
- 참고: https://aws.amazon.com/ko/eks/?whats-new-cards.sort-by=item.additionalFields.postDateTime&whats-new-cards.sort-order=desc&eks-blogs.sort-by=item.additionalFields.createdDate&eks-blogs.sort-order=desc
- Amazon EKS : AWS 클라우드에서 Kubernetes 애플리케이션을 시작, 실행 및 조정할 수 있는 유연성을 제공
- EKS가 Control Plane 역할을 하고 EC2가 Worker node 역할을 함

### EKS 구축 - EKS 관리 시스템 구축
1) EC2 instance 생성
- AWS EC2 instance를 생성해서 kubernetes manager system으로 사용
2) Elastic IP 주소 할당
- EIP를 EC2 instance와 연결하여 EC2 instance를 종료하여도 IP가 변경되지 않고 유지
3) EC2 instance 접속
- EC2 instance 생성 시 발급 받은 key를 통해 EC2 instance에 SSH 원격 접속
----------------------------------------------------------------------------
**### Ubuntu 환경은 여기서 부터 진행 ###**
### EKS 구성도
![image](https://user-images.githubusercontent.com/86943561/132132467-9dea2546-b5c4-4d59-8c08-607566fee753.png)

### EKS 구축 - 툴 설치
1) aws 설치
- aws: EKS 관리 시스템에 AWS CLI 관리 툴 aws 설치
- 참고: https://docs.aws.amazon.com/ko_kr/cli/latest/userguide/install-cliv2-linux.html
```
$ sudo apt-get install -y unzip    # awscliv2.zip download
$ curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
$ unzip awscliv2.zip
$ sudo ./aws/install    # 압축이 풀린 파일들을 실행하여 aws 설치
You can now run: /usr/local/bin/aws --version
$ /usr/local/bin/aws --version    # verison check
aws-cli/2.2.35 Python/3.8.8 Linux/5.4.0-1045-aws exe/x86_64.ubuntu.20 prompt/off
```
 
2) eksctl 설치
- eksctl: EKS 관리 시스템에 EKS 설치 및 운영 툴 eksctl 설치
- 참고: https://docs.aws.amazon.com/ko_kr/eks/latest/userguide/eksctl.html
```
$ curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp
$ sudo mv /tmp/eksctl /usr/local/bin
$ eksctl version    # verison check
```

3) kubectl 설치
- kubectl: EKS 관리 시스템에 k8s 관리해주는 툴 kubectl 설치
- 참고: https://docs.aws.amazon.com/ko_kr/eks/latest/userguide/install-kubectl.html
```
$ curl -o kubectl https://amazon-eks.s3.us-west-2.amazonaws.com/1.19.6/2021-01-05/bin/linux/amd64/kubectl    #kubectl download
$ chmod +x ./kubectl
$ mkdir -p $HOME/bin && cp ./kubectl $HOME/bin/kubectl && export PATH=$PATH:$HOME/bin    # kubectl이 사용 할 수 있는 configuration 파일이 들어 간 디렉토리 생성 및 PATH 추가
$ echo 'export PATH=$PATH:$HOME/bin' >> ~/.bashrc    # 항상 인식 할 수 있도록 bashrc에 PASH 등록
$ kubectl version --short --client    # version check
Client Version: v1.19.6-eks-49a6c0
```

### EKS 구축 - AWS IAM 생성
- 링크: aws.amazon.com - root 로그인후 IAM 생성
- 사용자 이름(User name*) : eks-manager-user
- 프로그래밍 방식(Programmatic access) 선택
  - 프로그래밍 방식: AWS API, CLI, SDK 및 기타 개발 도구에 대해 액세스 키 ID 및 비밀 액세스 키를 활성화
- 기존 정책(Attach existing policies directly) : administrator
- 태그 추가(Add tags (optional)) - <SKIP>
- [사용자 만들기(Create User)] 버튼 클릭
- 사용자 생성되면 csv 다운로드 - 액세스ID/엑세스키

### EKS 구축 - ubuntu에서 AWS 설정
```
$ aws configure
AWS Access Key ID [None]: 액세스 ID 입력
AWS Secret Access Key [None]: 액세스 키 입력
Default region name [None]: region 확인 후 입력
Default output format [None]: <ENTER>
```
- 잘 연결되는지 확인
```
$ aws sts get-caller-identity
{
    "UserId": "A.....B",
    "Account": "1.....5",
    "Arn": "arn:aws:iam::1.....5:user/eks-manager-user"
}
```

### EKS 구축 - EKS 구성
- 참고: https://docs.aws.amazon.com/ko_kr/eks/latest/userguide/getting-started-eksctl.html
- 요금: EKS 요금 시간 당 0.01USD  + t3.medium 시간 당 0.416 *2 USD
- [Managed nodes – Linux] 탭 선택 후 사용 설명 확인
- eksctl 명령을 실행해서 Amazon EKS 클러스터를 생성한다.  
```
$ eksctl create cluster \
  --name k8s-eks \
  --region ap-northeast-2 \
  --with-oidc \
  --ssh-access \
  --ssh-public-key k8s-login-key \
  --node-type t3.medium \
  --node-volume-size=30 \
  --nodes 3 \
  --managed
```
- Amazon EKS에서 OpenID Connect(OIDC) 호환 자격 증명 공급자를 Kubernetes 클러스터에 대한 사용자 인증 옵션으로 사용할 수 있다. 
- OIDC 인증을 사용하면 직원 계정의 생성, 활성화 및 비활성화에 대한 조직의 표준 절차를 사용하여 EKS 클러스터에 대한 사용자 액세스를 관리할 수 있다. 
   - 참고: https://aws.amazon.com/ko/about-aws/whats-new/2021/02/amazon-eks-clusters-support-user-authentication-oidc-compatible-identity-providers/
- nodes: autoscaling을 통해서 instance를 종료해도 설정 된 개수 만큼 다시 instance가 만들어짐

### EKS 구축 확인
- AWS에서 EC2 Instance 확인
   - node : 3개
   - cpu : 노드 당 2 cores
   - memory : 노드 당 4GB
   - OS : Amazon Linux 2
   - disk : 100GB
      - persist disk: 영구 디스크는 데스크톱이나 서버의 물리적 디스크처럼 인스턴스가 액세스할 수 있는 내구성 있는 네트워크 저장 장치
![image](https://user-images.githubusercontent.com/86943561/132233272-0e896bc6-31a1-4312-a9e5-4333cd34a31e.png)

- AWS에서 EKS Cluster 확인
![생성 된 eks cluster 확인](https://user-images.githubusercontent.com/86943561/132132789-2ef92cf4-bde1-4fb6-b6b2-f381c7e1f933.png)

- eks cluster 확인

![image](https://user-images.githubusercontent.com/86943561/132240205-fa194e28-b1e5-44b5-b4b2-72383e522146.png)

- namespace, node 정보 확인

![image](https://user-images.githubusercontent.com/86943561/132240172-bcdb448a-451c-4a4f-94ee-4a2db5c0ddf8.png)

- 모든 namespace의 pod 확인

![image](https://user-images.githubusercontent.com/86943561/132240290-428625f7-acb9-4be8-b4cf-e087c254ecb1.png)


### EKS - 애플리케이션 배포
- deployment 및 service 배포 후 확인
```
kubectl create deployment hello --image=gcr.io/google-samples/hello-app:1.0
kubectl expose deployment hello --type=LoadBalancer --port 8080
```
- local k8s와 달리 metallb 없이도 loadbalancer 타입으로 external-ip가 할당 됨
   - gke와는 달리 external-ip가 ip 주소가 아닌 dns 형식으로 할당
![image](https://user-images.githubusercontent.com/86943561/132241010-6d9856c2-3d9a-42dd-9ac4-8c5ae0d93253.png)


### EKS 삭제
```
$ eksctl delete cluster --name k8s-eks
```