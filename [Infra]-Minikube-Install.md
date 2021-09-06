### Minikube
minikube는 VM이나 노트북에서 단일 노드의 kuberntes cluster를 실행하여 kubernetes를 로컬에서 쉽게 실행하도록 해주는 도구이다.

### Minikube Install
- 사전 준비: docker 설치
- minikube 바이너리 다운로드
```
$ curl -Lo minikube https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64 && chmod +x minikube 
```
- minikube 설치 및 실행
   - /usr/local/bin은 스스로 설치한 명령어를 사용할 수 있도록 하는 장소
```
$ sudo mkdir -p /usr/local/bin/
$ sudo install minikube /usr/local/bin/
$ minikube start --driver=docker
```
- permission denied 에러 발생
![image](https://user-images.githubusercontent.com/86943561/132140764-8482a720-e9f6-427a-a6b5-41b5274a47e8.png)

- usermod 명령어를 통해 docker를 일반 유저도 쓸 수 있도록 해준 후 다시 minikube 실행
```
$ sudo usermod -aG docker $USER && newgrp docker
$ minikube start --driver=docker
```
- minikube 설치 확인
```
$ minikube status
minikube
type: Control Plane
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured
```

### kubectl 설치
- 최신 릴리스 다운
```
curl -LO "https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl"
```
- kubectl 바이너리를 실행 가능하게 만든다.
```
chmod +x ./kubectl
```
- 바이너리를 PATH가 설정된 디렉터리로 옮긴다.
```
sudo mv ./kubectl /usr/local/bin/kubectl
```
- 버전 확인
```
kubectl version --client
```

### minikube 리소스 확인
- nginx webserver 배포 후 확인
```
$ kubectl create deployment nginx --image=nginx
deployment.apps/nginx created
$ kubectl expose deployment nginx --type=NodePort --port=8080
service/nginx exposed
$ kubectl get all -o wide
NAME                         READY   STATUS    RESTARTS   AGE     IP           NODE       NOMINATED NODE   READINESS GATES
pod/nginx-6799fc88d8-5v4b9   1/1     Running   0          2m21s   172.17.0.6   minikube   <none>           <none>

NAME                 TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)          AGE     SELECTOR
service/kubernetes   ClusterIP   10.96.0.1       <none>        443/TCP          16m     <none>
service/nginx        NodePort    10.111.190.83   <none>        8080:30674/TCP   2m10s   app=nginx

NAME                    READY   UP-TO-DATE   AVAILABLE   AGE     CONTAINERS   IMAGES   SELECTOR
deployment.apps/nginx   1/1     1            1           2m21s   nginx        nginx    app=nginx

NAME                               DESIRED   CURRENT   READY   AGE     CONTAINERS   IMAGES   SELECTOR
replicaset.apps/nginx-6799fc88d8   1         1         1       2m21s   nginx        nginx    app=nginx,pod-template-hash=6799fc88d8
```

### Minikube 중지 및 삭제
```
$ minikube stop
$ minikube delete
```