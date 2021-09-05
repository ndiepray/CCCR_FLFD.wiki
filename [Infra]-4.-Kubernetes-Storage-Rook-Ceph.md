### 동적 볼륨 프로비저닝 
- 스토리지 기능 및 분류 정보를 담고 있는 스토리지 클래스(Storage Class) 정의
- 개발자가 PVC를 요청하면 스토리지 클래스 리소스에 의해 PV가 자동 프로비저닝

### Rook Ceph
**Rook에서 제공하는 가상 스토리지 : EgdeFS, Ceph**
- EdgeFS: 데이터베이스처럼 대용량 스토리지가 필요할 때 사용
- Ceph: 공유 확장에 특화되어 있는 스토리지가 필요할 때 사용

=> 따라서, Kubernetes에서는 공유나 확장에 특화되어 있는 Ceph를 이용 

**Ceph 스토리지 유형 : Block, Object, File**
Block Stroage: 단일 Pod에 storage 제공합니다.
Object Storage: 애플리케이션이 Kubernetes Cluster 내부 또는 외부에서 액세스 할 수 있는 데이터를 IO 할 수 있고, S3 API를 스토리지 클러스터에 노출을 제공
Shared Storage: 여러 Pod에서 공유할 수 있는 파일 시스템 기반 스토리지

=> Shared Storage 이용

### Shared Storage 구성도
- 참고: https://danawalab.github.io/kubernetes/2020/01/28/kubernetes-rook-ceph.html
![image](https://user-images.githubusercontent.com/86943561/132131430-e926054b-0caf-4fef-b4c1-f3535b6acb81.png)

**rook ceph 환경 구성 →** [https://rook.io/](https://rook.io/)
- rook은 분산 스토리지 시스템을 self-managing, self-scaling, self-healing storage service로 전환하며 스토리지 관리자의 작업을 자동화한다.
- 사전 준비사항: 가상 머신 마다 10G 하드 디스크 추가 (control1, node1, node2, node3)
- control1에서 실행
```
git clone --single-branch --branch release-1.6 https://github.com/rook/rook
cd rook/cluster/examples/kubernetes/ceph/
kubectl create -f crds.yaml -f common.yaml -f operator.yaml
kubectl create -f cluster.yaml
```

**Ceph 스토리지의 스토리지 클래스 생성**
```
cd ~/rook/cluster/examples/kubernetes/ceph
# StorageClass Driver 적용
kubectl create -f csi/rbd/storageclass.yaml
# StorageClass Driver 적용
kubectl create -f csi/cephfs/storageclass.yaml
# Shared Storage 유형 적용
kubectl create -f filesystem.yaml
```
- defalut StorageClass 설정
```
kubectl patch storageclasses.storage.k8s.io rook-ceph-block -p '{"metadata": {"annotations": {"storageclass.kubernetes.io/is-default-class": "true"}}}'
```