### kubeconfig
- kubeconfig : kubeconfig 파일을 사용하여 kubectl에 대한 클러스터 인증 정보를 저장한다.
  - ~/.kube/config 파일
- cluster 구축 시 현재 clsuter에 대한 인증 정보가 kubeconfig가 자동으로 추가
- kubeconfig 파일을 사용하여 클러스터, 사용자, 네임스페이스에 대한 정보를 관리할 수 있다.
- kubernetes를 여러 환경에 설치하더라도 해당 cluster name과 user name이 동일하지 않게 구분 지어 config 내용을 추가해 주면 context를 바꾸면서 kubectl 에서 각각의 cluster에 접속 할 수 있게 된다.

### kubeconfig 변경 방법
- kubeconfig 파일을 사용자가 알기 쉽게 변경 할 수 있다.
![config](https://user-images.githubusercontent.com/86943561/132138232-92b8d06c-2ac5-4ecc-a174-396535d9603c.png)

### kubectl config 명령어
- 병합된 kubeconfig 설정을 표시
```
$ kubectl config view
apiVersion: v1
clusters:
- cluster:
    certificate-authority-data: DATA+OMITTED
    server: https://0F09314124BCA15BB7DD397F222B7309.gr7.ap-northeast-3.eks.amazonaws.com
  name: k8s-eks
- cluster:
    certificate-authority-data: DATA+OMITTED
    server: https://192.168.100.11:6443
  name: k8s-vbox
contexts:
- context:
    cluster: k8s-eks
    user: k8s-eks-admin
  name: eks
- context:
    cluster: k8s-vbox
    user: k8s-vbox-admin
  name: k8s
current-context: eks
kind: Config
preferences: {}
users:
- name: k8s-eks-admin
  user:
    exec:
      apiVersion: client.authentication.k8s.io/v1alpha1
      args:
      - eks
      - get-token
      - --cluster-name
      - k8s-eks
      - --region
      - ap-northeast-3
      command: aws
      env:
      - name: AWS_STS_REGIONAL_ENDPOINTS
        value: regional
      interactiveMode: IfAvailable
      provideClusterInfo: false
- name: k8s-vbox-admin
  user:
    client-certificate-data: REDACTED
    client-key-data: REDACTED
```

- 사용자 리스트 조회
```
$ kubectl config view -o jsonpath='{.users[*].name}'
k8s-eks-admin k8s-vbox-admin
```

- 컨텍스트 리스트 출력
```
$ kubectl config get-contexts
CURRENT   NAME   CLUSTER    AUTHINFO         NAMESPACE
          eks    k8s-eks    k8s-eks-admin    
*         k8s    k8s-vbox   k8s-vbox-admin   
```

- 현재 컨텍스트 출력
```
$ kubectl config current-context
k8s
```

- eks를 기본 컨텍스트로 설정
```
$ kubectl config use-context eks
Switched to context "eks".
```

- 특정 사용자와 네임스페이스를 사용하는 컨텍스트 설정
```
$ kubectl config set-context eks --user=cluster-admin --namespace=foo \
  && kubectl config use-context eks
```

- foo 사용자 삭제
```
$ kubectl config unset users.foo
```

### kubeconfig merge
- 한 쪽 cluster의 config에 또 다른 cluster의 config을 병합
   - clusters, contexts, users 영역의 내용 병합
- vbox의 k8s cluster control plane에서 eks cluster를 생성하게 되면 자동으로 생성되는 cluster의 config을 병합한다.
- 이미 생성 된 eks cluster 병합하려면 병합하는 cluster의 config에 병합되는 cluster의 config을 추가한다.
- kubeconfig merge 전 kubeconfig
```
apiVersion: v1
clusters:
- cluster:
    certificate-authority-data: DATA+OMITTED
    server: https://192.168.100.11:6443
  name: kubernetes
contexts:
- context:
    cluster: kubernetes
    user: kubernetes-admin
  name: kubernetes-admin@kubernetes
current-context: kubernetes-admin@kubernetes
kind: Config
preferences: {}
users:
- name: kubernetes-admin
  user:
    client-certificate-data: REDACTED
    client-key-data: REDACTED
```

- kubeconfig merge 후 kubeconfig
```
apiVersion: v1
clusters:
- cluster:
    certificate-authority-data: DATA+OMITTED
  name: k8s-eks
- cluster:
    certificate-authority-data: DATA+OMITTED
    server: https://192.168.100.11:6443
  name: k8s-vbox
contexts:
- context:
    cluster: k8s-eks
    user: k8s-eks-admin
  name: eks
- context:
    cluster: k8s-vbox
    user: k8s-vbox-admin
  name: k8s
current-context: eks
kind: Config
preferences: {}
users:
- name: k8s-eks-admin
  user:
    exec:
      apiVersion: client.authentication.k8s.io/v1alpha1
      args:
      - eks
      - get-token
      - --cluster-name
      - k8s-eks
      - --region
      - ap-northeast-3
      command: aws
      env:
      - name: AWS_STS_REGIONAL_ENDPOINTS
        value: regional
      interactiveMode: IfAvailable
      provideClusterInfo: false
- name: k8s-vbox-admin
  user:
    client-certificate-data: REDACTED
    client-key-data: REDACTED
```