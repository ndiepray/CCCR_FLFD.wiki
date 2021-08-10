인스턴스 유형
control plane - t2.medium (vCPU: 2 / Memroy: 4GB)
worker node - t2.micro (vCPU: 1 / Memroy: 1GB)

인스턴스 접속 명령어
control plane: ssh ubuntu@[public ip]
worker node1: ssh ubuntu@[public ip]
worker node2: ssh ubuntu@[public ip]
worker node3: ssh ubuntu@[public ip]

control plane은 과금이 되므로 사용 후 중지
control plane에 EIP 할당하여 중지 후 재시작하여도 기존 ip 유지 

https://www.notion.so/AWS-c412b02145ed4a7480c17e9136dafb5b