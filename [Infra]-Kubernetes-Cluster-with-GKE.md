### 정리 중

https://brunch.co.kr/@topasvga/796

### GKE - 기본 설정 확인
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
$ gcloud config set compute/zone asia-northeast3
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

### GKE - Container Cluster 생성
```
$ gcloud container clusters create k8s-gke
```

- 클러스터 사용을 위해 사용자 인증 정보 얻기
$ gcloud container clusters get-credentials k8s-gke

### GKE - kubectl 설치

### GKE - 애플리케이션 배포 후 확인

