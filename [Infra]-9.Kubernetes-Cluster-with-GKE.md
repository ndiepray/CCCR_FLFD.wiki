### GKE
- Google Kubernetes Engine : GKE는 Google 인프라를 사용하여 컨테이너화 된 애플리케이션을 배포, 관리 및 확장하기 위한 관리형 환경을 제공
- zonal cluster vs regional cluster
   - zonal cluster : control plane이 하나로 존재하는 형태
   - regional cluster : control plane이 여러 개로 존재하는 형태 -> control plane에 대한 고가용성을 달성 할 수 있음
- 구성도
   - https://cloud.google.com/kubernetes-engine/docs/concepts/cluster-architecture?hl=ko
![image](https://user-images.githubusercontent.com/86943561/132246954-3ed0d4be-b0e9-4ada-9225-3de158cbfeb7.png)

### GKE 설치 - 기본 설정 확인
[GCP cloud shell 사용]
- 계정 확인
```
$ gcloud auth list
   Credentialed Accounts
ACTIVE  ACCOUNT
*       ehdghks004@naver.com
```

- 프로젝트 확인
```
$ gcloud config list project                                                               
[core]
project = quiet-rigging-325206
```

- Zone 설정하기
```
$ gcloud config set compute/zone asia-northeast3-a
Updated property [compute/zone].
```

- 구성 확인
```
$ gcloud config list
[component_manager]
disable_update_check = True
[compute]
gce_metadata_read_timeout_sec = 30
zone = asia-northeast3-a
[core]
account = ehdghks004@naver.com
disable_usage_reporting = True
project = quiet-rigging-325206
[metrics]
environment = devshell
Your active configuration is: [cloudshell-23217]
```

### GKE 설치 - Container Cluster 생성
- GKE Cluster 설치
```
$ gcloud container clusters create k8s-gke 
```
![image](https://user-images.githubusercontent.com/86943561/132213818-93a2458e-5dd6-4af4-aa3c-90d287133a6c.png)

- 클러스터 사용자 인증
   - kubeconfig에 새 context 정보가 등록
   - gcloud container clusters get-credentials {cluster-name} --zone={zone-name} --project={project-name}
```
gcloud container clusters get-crdentials k8s-gke --zone=asia-northeast3-a --project=quiet-rigging-325206

```

- 생성 된 Instance 정보
   - node 3개
   - cpu core : node 당 2개
   - memory : node 당 4GB
   - OS: Container-Optimized OS from Google
      - Container-Optimized OS는 Docker 컨테이너를 실행하는 데 최적화된 Compute Engine VM용 운영체제 이미지
   - disk: 100GB
      - persist disk: 영구 디스크는 데스크톱이나 서버의 물리적 디스크처럼 인스턴스가 액세스할 수 있는 내구성 있는 네트워크 저장 장치 
![image](https://user-images.githubusercontent.com/86943561/132228591-c95b02b1-7ae1-41ec-b133-1ef8fafb0ae7.png)

### GKE - 리소스 확인
- GKE cluster 확인
```
gcloud container clusters list
```
![image](https://user-images.githubusercontent.com/86943561/132215052-87d2c3c9-83d3-43b4-a9b9-fd3651379ebf.png)
- 생성 된 node 및 namespace 확인
```
kubectl get nodes
kubectl get ns
```
![image](https://user-images.githubusercontent.com/86943561/132213847-5d380e2a-1913-4b9e-be6a-6becf43197bd.png)

- 노드 정보 자세히 보기
```
kubectl get nodes -o wide
```
![image](https://user-images.githubusercontent.com/86943561/132215235-91257212-f3c9-4b78-903e-043b6036c07c.png)

### GKE - 애플리케이션 배포
- deployment 생성 후 서비스 생성
```
kubectl create deployment hello --image=gcr.io/google-samples/hello-app:1.0
kubectl expose deployment hello --type=LoadBalancer --port 8080
```
- 생성 된 리소스 및 서비스 확인
   - local의 k8s와는 달리 metallb 없이도 load balancer의 external-ip가 할당됨
![image](https://user-images.githubusercontent.com/86943561/132216845-940d4086-84b4-437a-aa5d-a68a27762e75.png)


### GKE - Cluster 삭제
```
gcloud container clusters delete k8s-gke
```