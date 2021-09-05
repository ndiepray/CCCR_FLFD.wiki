## kubeconfig
- kubeconfig : kubeconfig YAML 파일을 사용하여 kubectl에 대한 클러스터 인증 정보를 저장한다.
- cluster 구축 시 현재 clsuter에 대한 인증 정보가 kubeconfig가 자동으로 추가
- kubeconfig 파일을 사용하여 클러스터, 사용자, 네임스페이스에 대한 정보를 관리할 수 있다.
- kubernetes를 여러 환경에 설치하더라도 해당 cluster name과 user name이 동일하지 않게 구분 지어 config 내용을 추가해 주면 context를 바꾸면서 kubectl 에서 각각의 cluster에 접속 할 수 있게 된다.

## kubectl config 명령어
- 병합된 kubeconfig 설정을 표시
```
$ kubectl config view
```
![image](https://user-images.githubusercontent.com/86943561/132137569-1a973288-75d1-4d3a-bce6-6ac57a1b96ef.png)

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
          k8s    k8s-vbox   k8s-vbox-admin   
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

## kubeconfig 파일 변경
- 각각의 cluster에 접속하기 쉽게 cluster name과 user name 변경

![config](https://user-images.githubusercontent.com/86943561/132134141-063a0011-9666-4e7b-8009-7da741cb7f02.png)

### kubernetes cluster kubeconfig 파일 변경 전
- ~/.kube/config 파일 확인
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
- 컨텍스트 리스트 출력
```
$ kubectl config get-contexts
CURRENT   NAME                            CLUSTER       AUTHINFO           NAMESPACE
          kubernetes-admin@kubernetes     kunernetes    kubernetes-admin 
```
- 현재 컨텍스트 출력
```
$ kubectl config current-context
kubernetes-admin@kubernetes
```

### kubernetes cluster kubeconfig 파일 변경 후
- ~/.kube/config 파일 확인
```
apiVersion: v1
clusters:
- cluster:
    certificate-authority-data: ...(ca.crt)
  name: k8s-vbox
contexts:
- context:
    cluster: k8s-vbox
    user: k8s-vbox-admin
  name: k8s
current-context: k8s
kind: Config
preferences: {}
users:
- name: k8s-vbox-admin
  user:
    client-certificate-data: ...(apiserver.crt)
    client-key-data: ...(apiserver.key)
```

- 컨텍스트 리스트 출력
```
$ kubectl config get-contexts
CURRENT   NAME   CLUSTER    AUTHINFO         NAMESPACE
          k8s    k8s-vbox   k8s-vbox-admin   
```
- 현재 컨텍스트 출력
```
$ kubectl config current-context
k8x
```

### eks cluster kubeconfig 파일 변경 전
- ~/.kube/config 파일 확인
```

```

- 컨텍스트 리스트 출력
```
$ kubectl config get-contexts
```
- 현재 컨텍스트 출력
```
$ kubectl config current-context

```

### eks cluster kubeconfig 파일 변경 후
- ~/.kube/config 파일 확인
```

```

- 컨텍스트 리스트 출력
```
$ kubectl config get-contexts
```
- 현재 컨텍스트 출력
```
$ kubectl config current-context
```


## kubeconfig merge
- 한 쪽 cluster의 config 파일에 또 다른 cluster의 config 내용을 병합
   - clusters, contexts, users 영역의 내용 병합

 