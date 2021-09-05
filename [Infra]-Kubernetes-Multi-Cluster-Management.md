### kubeconfig
- kubeconfig : kubeconfig YAML 파일을 사용하여 kubectl에 대한 클러스터 인증 정보를 저장한다.
- cluster 구축 시 현재 clsuter에 대한 인증 정보가 kubeconfig가 자동으로 추가
- kubeconfig 파일을 사용하여 클러스터, 사용자, 네임스페이스에 대한 정보를 관리할 수 있다.
- ~/.kube/config 파일 확인
```
apiVersion: v1
clusters:
- cluster:
    certificate-authority-data: ...(ca.crt)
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
    client-certificate-data: ...(apiserver.crt)
    client-key-data: ...(apiserver.key)
```
- kub

- 변경 시 다음과 같이 변경

![config](https://user-images.githubusercontent.com/86943561/132134141-063a0011-9666-4e7b-8009-7da741cb7f02.png)

### bare-metal cluster kubeconfig 파일 변경
- 변경 전


- 변경 후


### eks cluster kubeconfig 파일 변경

### cluster config merge
- 한 쪽 cluster의 config 파일에 또 다른 cluster의 config 내용을 병합
   - clusters, contexts, users 영역의 내용 병합

 