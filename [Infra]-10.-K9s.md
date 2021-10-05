### K9s
- Kubernetes 클러스터와 상호 작용하는 터미널 기반 UI
- 배포된 애플리케이션을 보다 쉽게 ​​탐색, 관찰 및 관리
- Kubernetes 클러스터에서 실행 중인 리소스의 실시간 활동을 추적
- 포드, 컨테이너 및 노드와 같은 리소스와 관련된 실시간 메트릭을 추적

### Metric Server Install
- k9s에서 k8s cluster의 metric을 monitoring 하기 위해 metric server 설치
```
wget https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```
- 생성 된 components.yaml 파일 수정 후 create
   - --kubelet-insecure-tls  옵션 추가 : 인증서가 공인 기관에 승인 받지 않아서 안전하지 않기 때문에 보안 적으로 취약하지만 무시하겠다는 의미
```  
...
apiVersion: apps/v1
kind: Deployment
metadata:
  ...
spec:
  ...
  - args:
    - --cert-dir=/tmp
    - --secure-port=443
    - --kubelet-preferred-address-types=InternalIP,ExternalIP,Hostname
    - --kubelet-use-node-status-port
    - --metric-resolution=15s
    - --kubelet-insecure-tls
...
```
```
kubectl create -f components.yaml
```

### K9s Install
```
cd /usr/local/bin
sudo wget https://github.com/derailed/k9s/releases/download/v0.24.15/k9s_Linux_x86_64.tar.gz
tar -zxvf k9s_Linux_x86_64.tar.gz
k9s
```
```
arm server에서는 
sudo wget https://github.com/derailed/k9s/releases/download/v0.24.15/k9s_Linux_arm64.tar.gz
```

- k9s 설치 확인

![k9s 설치 확인](https://user-images.githubusercontent.com/86943561/132139327-cd2dbae9-c22e-4d78-adff-21755626e2f6.png)

### K9s 명령어
![image](https://user-images.githubusercontent.com/86943561/132139712-2c6b21b0-19f1-4fc5-b21c-2cf2849b0947.png)

### K9s 사용 예시
- :ns 
![image](https://user-images.githubusercontent.com/86943561/132139802-03caec48-13a3-4e75-bad8-4d4bb3421d46.png)
- :node
![image](https://user-images.githubusercontent.com/86943561/132139766-ed8ec15f-a4f8-4da7-8d41-74aa8ad5506c.png)
- :pod
   - 1 눌러서 defualt 네임스페이스의 pod 확인
![image](https://user-images.githubusercontent.com/86943561/132139451-90a45e5b-0c80-4f7f-9a09-be826a59ae5c.png)
   - 0 눌러서 전체 네임스페이스의 pod 확인
![image](https://user-images.githubusercontent.com/86943561/132139543-dd80bb96-01d4-46c6-8cbc-efd3c06357ce.png)
   - s 눌러서 pod의 shell로 접근
![image](https://user-images.githubusercontent.com/86943561/132139630-49753afd-608f-49a0-8a44-2589b7c518c8.png)
   - describe, delete 등 가능
- :svc
![image](https://user-images.githubusercontent.com/86943561/132139651-b5f33ab8-3e7a-4389-83ee-7f86c633e8b7.png)
- :replicaset :deployment :statefulset 등 리소스 별 확인 가능
- :context
   - cluster 변경 가능
![image](https://user-images.githubusercontent.com/86943561/132139860-9de42c73-d1e5-4d5a-bed5-4fece14e5154.png)
- :popeye
   - 리소스 별로 scanned, error, warning, info, ok 개수에 따른 score를 알 수 있음
![image](https://user-images.githubusercontent.com/86943561/132139903-8b72c455-4920-4f2e-9476-842e5f657f7b.png)
- :pulse
   - k9s 자체 모니터링
![image](https://user-images.githubusercontent.com/86943561/132140082-67a4c8b9-fc39-48cc-a7d4-ec2c749db5c1.png)