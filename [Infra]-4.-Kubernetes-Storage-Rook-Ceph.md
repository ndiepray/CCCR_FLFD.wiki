### Rook Ceph
**Rook에서 제공하는 가상 스토리지 : EgdeFS, Ceph**
- EdgeFS: 데이터베이스처럼 대용량 스토리지가 필요할 때 사용
- Ceph: 공유 확장에 특화되어 있는 스토리지가 필요할 때 사용

=> 따라서, Kubernetes에서는 공유나 확장에 특화되어 있는 Ceph를 이용 

**Ceph 스토리지 유형 : Block, Object, File 기반으로 데이터 사용**
- Block Stroage: 단일 Pod에 storage 제공
- Object Storage: 애플리케이션이 Kubernetes Cluster 내부 또는 외부에서 액세스 할 수 있는 데이터를 IO 할 수 있고, S3 API를 스토리지 클러스터에 노출을 제공
- Shared Storage: 여러 Pod에서 공유할 수 있는 파일 시스템 기반 스토리지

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

**rook-ceph 삭제 시 namespace가 terminating 상태로 지속되는 에러 해결**
```
# 삭제되지 않은 리소스 확인
k get ns rook-ceph -o yaml
# cephblockpool.ceph.rook.io 리소스 확인 - replicapool 강제 삭제
kubectl -n rook-ceph patch cephblockpools.ceph.rook.io replicapool -p '{"metadata":{"finalizers": []}}' --type=merge
```
