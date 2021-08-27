### Prometheus vs InfluxDB 
- 일반적인 모니터링 시스템은 메트릭을 수집할 때 메트릭에 대한 데이터를 중앙 서버로 전송해주는 push 방식의 구조를 사용
- Prometheus는 메트릭을 수집 할 때 중앙 서버에서 메트릭에 대한 데이터를 polling 해서 가져가는 pull 방식의 구조를 사용하여 메트릭에 대한 데이터를 중앙 서버로 전송하지 않아도 되는 장점이 있음
- 따라서, InfluxDB는 push 방식의 구조를 사용하므로 센서 데이터를 저장하고 센서 데이터를 모니터링 하는 데 사용하고 pull 방식의 구조를 사용하는 Prometheus는 Kubernetes cluster를 모니터링 하는 데 사용

### Kubernetes Monitoring Architecture
- Prometheus가 Kubernetes cluster metrics을 수집하여 Grafana로 시각화
![image](https://user-images.githubusercontent.com/86943561/131140296-19b42a5a-718d-4402-8eba-f7ff407ec813.png)

### 중요 컴포넌트
- Prometheus Server
    - Node Exporter에 주기적으로 접속하여 데이터를 가져온 후 Timeseries 데이터베이스로 저장
    - Namespace, ClusterRole, ClusterRoleBinding, ServiceAccount, ConfigMap, Deployment, Service 생성
- Node Exporter
    - kubernetes의 node에 대한 정보를 수집
    - DaemonSet, Service 생성
- kube-state-metrics
    - kubernetes cluster의 메트릭을 수집
    - ClusterRole, ClusterRoleBinding, ServiceAccount, Deployment, Service 생성
- Alertmanager
    - Prometheus의 메트릭 변화에 대한 알림을 Alertmanager에게 전달하여 Email이나 Slack과 같은 Receiver로 Alert 메시지 발송
- Grafana
    - Prometheus Server로 부터 전달받은 메트릭을 시각화
    - Deployment, Service 생성

### Kubernetes Monitoring 구축
1) Prometheus Operator용 네임스페이스 생성
```
kubectl create ns monitor
```

2) Prometheus 차트 저장소
- 저장소 추가
```
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
```
- 차트 목록 업데이트
```
helm repo update
```

3) Prometheus Operator 설치
- prometheus-grafana.yaml 생성
    - Grafana에 접속하기 위한 서비스 리소스는 기본 ClusterIP로 생성
    - NodePort, LoadBalacner, Ingress 중에 하나로 구성 가능
```
grafana:
        service:
          type: LoadBalancer
```

- 사용자화 파일을 이용해서 설치
    - 릴리즈 이름: monitor, 네임스페이스: monitor
```
helm install prom prometheus-community/kube-prometheus-stack -f prometheus-grafana.yaml -n monitor
```
- 파드 및 관련 리소스 생성 확인
```
kubectl get all -n monitor
```
![image](https://user-images.githubusercontent.com/86943561/131115180-60fb7d62-b1ad-49d9-82d0-7bb334f1802a.png)

4) Grafana 대시보드 확인
- 쿠버네티스 클러스터의 노드 IP와 monitor-grafana 서비스의 포트로 접속
    - http://192.168.100.11:32458
    - 관리자 계정: admin   패스워드: prom-operator
    - Dashboards -> manage -> cluster 확인
![image](https://user-images.githubusercontent.com/86943561/131143057-1d0f9c16-a0bf-453d-9c5e-48a88d4e9e4f.png)
![image](https://user-images.githubusercontent.com/86943561/131144847-b4c89959-7158-4318-9fa1-8f896ff5e2d7.png)

5) Grafana 대시보드 추가
- https://grafana.com/grafana/dashboards 접속하여 원하는 대시보드의 ID 확인 -> 13770
![image](https://user-images.githubusercontent.com/86943561/131142582-b801fd74-6c2c-4b11-abfd-2a2c3e7cc613.png)
- Grafana -> create -> import -> 13770 입력 후 load -> data source - prometheus 선택 후 import
![image](https://user-images.githubusercontent.com/86943561/131143425-6f8b66d6-0b09-473f-bc50-ba15a1c1bae5.png)![image](https://user-images.githubusercontent.com/86943561/131143620-03dd5052-f780-4769-9f81-751d02e6d5ab.png)
- 대시보드 확인
![image](https://user-images.githubusercontent.com/86943561/131144197-6d3aea2f-bfb8-4c62-b7b8-2e4d8556fbbb.png)

6) 삭제 - Helm 릴리즈 삭제
```
helm delete prom -n monitor
```