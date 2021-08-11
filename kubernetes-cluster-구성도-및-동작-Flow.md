### 쿠버네티스 클러스터 구성도
![image](https://user-images.githubusercontent.com/86943561/129004556-703588b5-ae98-4bb7-93f5-02bc49ce1143.png)
control plane은 worker node들을 관리하는 주체로써 클러스터에 관한 전반적인 결정을 하며 이벤트를 감지하고 반응하는 역할을 하며 
API server, scheduler, controller manager, etcd로 구성
- API server는 REST API 요청을 처리하고 쿠버네티스 클러스터를 구성하는 각 컴포넌트와 통신을 담당
- scheduler는 각 node의 리소스 상태를 파악하여 pod가 배치될 적절한 node를 선택해 주는 역할
- controller manager는 쿠버네티스 클러스터 상태를 감시하고 설정한 상태로 유지하는 역할 
- etcd는 API server가 접근하여 클러스터의 모든 데이터를 보관하는 key-value 저장소 역할


![image](https://user-images.githubusercontent.com/86943561/129004514-91e8b0e7-621e-42b7-a0fd-5044f130053b.png)
worker node은 할당된 task를 요청대로 수행하는 시스템으로써 컨테이너 간의 서비스에 필요한 전반적인 작업을 master node와 통신하며 수행하고 
pod, kubelet, cAdvisor, proxy로 구성
- kubelet은 각 node에서 실행되며 control plane의 API server와 통신을 담당하고 노드에서 동작하는 pod들을 관리
- proxy는 각 node에서 실행되는 네트워크 proxy로 pod들의 통신을 지원
- cAdvisor은 node에 대한 정보와 pod에 관한 지표들을 수집하여 kubelet에게 전달
- pod는 컨테이너의 그룹으로 한 개 또는 여러 개의 컨테이너를 포함하는 쿠버네티스의 작업 단위

### 쿠버네티스에서 컨테이너 동작 Flow

1. dockerfile을 작성하여 docker build 명령어로 image를 생성한 후 docker push 명령어 입력
2. docker container가 image 형태로 docker hub에 저장
3. kubectl 명령어로 yaml 파일 형태나 CLI 형태로 컨테이너가 실행될 수 있도록 요청
4. kubectl 명령은 control plane으로 전달되며 rest api server가 kubernetes 관련된 명령을 받아줌
5. scheduler가 어느 노드에서 실행하는 게 가장 좋을지 선택해서 rest api server로 응답
6. rest api server가 선택된 node에 있는 kubelet에게 컨테이너 실행을 요청
7. kubelet은 docker 명령어로 docker daemon에게 실제 컨테이너 실행을 요청
8. docker daemon은 docker hub에서 container image가 있는지 검색하여 있으면 container로 실행
kubernetes는 이렇게 동작되는 container를 pod라고 하는 단위로 관리