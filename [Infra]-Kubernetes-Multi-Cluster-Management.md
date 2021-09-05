### kubeconfig
- kubectl은 기본적으로 $HOME/.kube 디렉터리에서 config 파일을 찾는다.
- kubeconfig 파일을 사용하여 클러스터, 사용자, 네임스페이스에 대한 정보를 관리할 수 있다.
- ~/.kube/config 파일 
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