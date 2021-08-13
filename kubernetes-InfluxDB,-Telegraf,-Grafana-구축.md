InfluxDB, Telegraf, Grafana 구축 후 telegraf가 수집한 metric을 influxDB에 저장하고 grafana와 연동하여 저장 된 데이터를 시각화하는 과정 진행
- InfluxDB: 오픈 소스 시계열 데이터베이스로 시스템 상태 metric(cpu, memroy, network, disk) 사용량과 같은 time-based data를 저장하고 검색하는데 사용
- Telegraf: metric을 수집, 처리, 집계 및 작성을하기 위한 에이전트
- Grafana: 오픈 소스 시각화 도구로 대시보드를 만드는 데 사용

### 사전준비
- 스토리지 설정: rook-ceph - http://112.217.198.156:9000/CCCR-EDU/2021-FLFD/issue/1
- 네트워크 설정: MetalLB - http://112.217.198.156:9000/CCCR-EDU/2021-FLFD/issue/2

### InfluxDB 설정
- https://github.com/ndiepray/CCCR_FLFD/tree/main/InfluxDB/influxdb
- secret (username password to connect to DB)
- Persistent Volume
- Deployment
- Expose deployment using a service

### Telegraf 설정
- https://github.com/ndiepray/CCCR_FLFD/tree/main/InfluxDB/telegraf
- Secret (host, credentials to connect to InfluxDB)
- Config
- Deployment
- Expose deployment using a Service

### Grafana 설정
- https://github.com/ndiepray/CCCR_FLFD/tree/main/InfluxDB/grafana
- Secret (admin username, password to access Grafana)
- Deployment
- Expose deployment using a Service

**설정을 위한 yaml 파일들을 작성하여 생성한 후 오브젝트 확인**
![image](https://user-images.githubusercontent.com/86943561/129235880-375ee020-20c9-4b4b-be33-273882886d13.png)

**influxdb pod에 접근하여 DB Server에 저장된 데이터 확인**
![image](https://user-images.githubusercontent.com/86943561/129238382-50746e8d-6d21-488d-a207-c8e1ba7efece.png)

**grafana는 control plane의 private ip와 grafana의 loadbalancer에서 port forwarding 된 port를 사용하여 접속**
- 192.168.100.11:32056로 접속 - id, pw는 grafana secret 참고 ( id:admin, pw:admin1234 )
- data source 생성
- dashboard import - grafana.com dashboard id: 5955

**grafana와 influxdb 연동 확인**
![image](https://user-images.githubusercontent.com/86943561/129238899-6dfb15b3-01ce-40e9-b098-923e50e45ffd.png)
