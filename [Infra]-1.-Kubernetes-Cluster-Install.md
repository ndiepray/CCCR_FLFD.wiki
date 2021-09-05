# 설치 (데비안)

## **1. Docker Install**

[docs.docker.com](https://docs.docker.com/engine/install/centos/) 

```bash
sudo apt-get update
sudo apt-get install -y \
    *apt-transport-https \*
    ca-certificates \
    curl \
    gnupg \
    lsb-release

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

echo \
  "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io
systemctl status docker

sudo usermod -aG docker vagrant       ### sudo usermod -aG docker [username]

exit 후 재접속
```

## 2. kubeadm, kubelet 및 kubectl 설치

- version skew policy: [https://kubernetes.io/releases/version-skew-policy/](https://kubernetes.io/releases/version-skew-policy/)
- version 1.18 로 설치

```bash
1) Swap disabled
swapoff -a && sed -i '/swap/s/^/#/' /etc/fstab

2) Letting iptables see bridged traffic
cat <<EOF > /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
EOF

3) Disable firewall
systemctl stop firewalld 
systemctl disable firewalld

4) Set SELinux in permissive mode (effectively disabling it)
setenforce 0
sed -i 's/^SELINUX=enforcing$/SELINUX=permissive/' /etc/selinux/config

5) `apt` 패키지 색인을 업데이트하고, 쿠버네티스 `apt` 리포지터리를 사용하는 데 필요한 패키지를 설치한다.
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl

--------------------- 6번부터 --------------------------
6) 구글 클라우드의 공개 사이닝 키를 다운로드 한다.
sudo curl -fsSLo /usr/share/keyrings/kubernetes-archive-keyring.gpg https://packages.cloud.google.com/apt/doc/apt-key.gpg

7) 쿠버네티스 `apt` 리포지터리를 추가한다.
echo "deb [signed-by=/usr/share/keyrings/kubernetes-archive-keyring.gpg] https://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee /etc/apt/sources.list.d/kubernetes.list

8)`apt` 패키지 색인을 업데이트하고, kubelet, kubeadm, kubectl을 설치하고 해당 버전을 고정한다.
sudo apt-get update
sudo apt install -y kubelet=1.19.11-00 kubeadm=1.19.11-00 kubectl=1.19.11-00
sudo apt-mark hold kubelet kubeadm kubectl

// 최신 버전 확인
apt info kubelet kubeadm kubectl
// 설치 가능한 버전 확인
apt-cache madison kubeadm

// 설치한 버전 확인
kubelet --version
kubeadm version
kubectl version
```

## 3. **Master 컴포넌트 구성 및 네트워크 환경구성**

```bash
sudo kubeadm config images pull

// ip 확인: 192.168.100.11
sudo kubeadm init --control-plane-endpoint 192.168.100.11 --pod-network-cidr 192.168.0.0/16 --apiserver-advertise-address 192.168.100.11
```

**kubeadm init** 명령실행시 master에 kubernetes 컴포넌트들이 생성된다. 출력 결과에서 위의 내용중 mkdir, cp, chown 명령을 kubernetes 관리자 계정에서 실행한다.

```bash
$ mkdir -p $HOME/.kube
$ sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
$ sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

**kubeadm init** 명령 실행 결과 나오는 kubeadm join <토큰> 은 worker node가 master에 연결될때 필요하다. 별도로 저장해두는것이 좋다.

```bash
# cat > token.txt
kubeadm join 192.168.100.11:6443 --token qti5j1.pa3th0xgn4icoo8v \
    --discovery-token-ca-cert-hash sha256:1b33d106be726f397282920eaafedf298c51aaf6aa1fe3f4de7fe5fe732358b
```

### **Installing a Pod network add-on**

calico Networks

[https://docs.projectcalico.org/getting-started/kubernetes/self-managed-onprem/onpremises](https://docs.projectcalico.org/getting-started/kubernetes/self-managed-onprem/onpremises)

```bash
curl https://docs.projectcalico.org/manifests/calico.yaml -O

kubectl apply -f calico.yaml
```

## 4. Worker Node 구성

master의 **kubeadm init** 명령 실행시 출력된 토큰을 가지고 마스터와 연결

```bash
sudo kubeadm join 192.168.100.11:6443 --token qti5j1.pa3th0xgn4icoo8v \
    --discovery-token-ca-cert-hash sha256:1b33d106be726f397282920eaafedf298c51aaf6aa1fe3f4de7fe5fe732358b
```

마스터 노드에서 kubectl 명령으로 쿠버네티스 상태 확인

```bash
vagrant@kube-control1:~$ kubectl get nodes
NAME            STATUS   ROLES    AGE    VERSION
kube-control1   Ready    master   140m   v1.18.18
kube-node1      Ready    <none>   89m    v1.18.18
kube-node2      Ready    <none>   90m    v1.18.18
```

---

### # **bash shell에서 [TAB]키를 이용해 kubernetes command 자동완성 구성하기**

```bash
1) kubectl 명령어 자동완성
source <(kubectl completion bash)
echo "source <(kubectl completion bash)" >> ~/.bashrc

2) kubeadm 명령어 자동완성
source <(kubeadm completion bash)
echo "source <(kubeadm completion bash)" >> ~/.bashrc
```

## # kubeadm 클러스터 업그레이드

### control plane 에서 실행

```bash
0) 버전 확인
sudo apt-cache madison kubeadm | grep 1.18

1) kubeadm 업그레이드
sudo apt install -y --allow-change-held-packages kubeadm=1.18.19-00
sudo kubeadm version
sudo kubeadm upgrade plan
sudo kubeadm upgrade apply v1.18.19

2)kubelet과 kubectl 업그레이드
sudo apt install -y --allow-change-held-packages kubectl=1.18.19-00 kubelet=1.18.19-00
sudo systemctl daemon-reload
sudo systemctl restart kubeletI
```

### work node 에서 실행

```bash
1) kubeadm 업그레이드
sudo apt install -y --allow-change-held-packages kubeadm=1.18.19-00
sudo kubeadm version
sudo kubeadm upgrade node

2)kubelet과 kubectl 업그레이드
sudo apt install -y --allow-change-held-packages kubectl=1.18.19-00 kubelet=1.18.19-00
sudo systemctl daemon-reload
sudo systemctl restart kubelet
```

## # Work Node 삭제 및 추가

### work node 제거

```bash
// worker node
vagrant@kube-node2:~$ sudo -i
root@kube-node2:~# kubeadm reset
root@kube-node2:~# iptables -F && iptables -t nat -F && iptables -t mangle -F && iptables -X
root@kube-node2:~# ipvsadm -C

// control plane
vagrant@kube-control1:~$ kubectl get nodes
NAME            STATUS     ROLES    AGE     VERSION
kube-control1   Ready      master   3h51m   v1.19.11
kube-node1      Ready      <none>   3h      v1.19.11
kube-node2      NotReady   <none>   2m56s   v1.19.11
vagrant@kube-control1:~$ kubectl delete nodes kube-node2
node "kube-node2" deleted

// worker node reload 
user@user-Aspire-E5-576:~/vagrant/kubernetes$ vagrant reload kube-node2
```

### work node 추가

```bash
// worker node
vagrant@kube-node2:~$ sudo kubeadm join 192.168.100.11:6443 --token qti5j1.pa3th0xgn4icoo8v --discovery-token-ca-cert-hash sha256:1b33d106be726f397282920eaafedf298c51aaf6aa1fe3f4de7fe5fe732358b2

## token 참고
1) token 값 확인
kubeadm token list

2) 해쉬 값 확인
openssl x509 -pubkey -in /etc/kubernetes/pki/ca.crt | openssl rsa -pubin -outform der 2>/dev/null | openssl dgst -sha256 -hex | sed 's/^.* //'

3) token 만료로 token이 없을 때
kubeadm token create

4) toke join
kubeadm join **<Kubernetes API Server:PORT>** --token **<Token 값>** --discovery-token-ca-cert-hash sha256:**<Hash 값>**

// control plane에서 확인
vagrant@kube-control1:~$ kubectl get nodes
NAME            STATUS   ROLES    AGE     VERSION
kube-control1   Ready    master   4h3m    v1.19.11
kube-node1      Ready    <none>   3h12m   v1.19.11
kube-node2      Ready    <none>   83s     v1.19.11
```