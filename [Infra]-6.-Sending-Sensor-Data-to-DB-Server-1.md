이전 sensor node에서 edge server로 데이터 전송 과정을 실습한 부분에 
kubernetes cluster를 추가하여 sensor node -> edge server -> kubernetes DB server로 데이터 전송하는 과정 진행

![image](https://user-images.githubusercontent.com/86943561/129310509-7a920ad3-b3fa-42f7-afdd-69a9d6416236.png)

사전 준비: kubernetes에 influxdb 배포 - https://github.com/ndiepray/CCCR_FLFD/tree/main/InfluxDB/influxdb

**1. 외부에서 kubernetes에 구축된 influxdb에 접속하기 위해 loadbalancer 타입의 서비스 오브젝트 생성**
```
kubectl expose deployment influxdb --type=LoadBalancer --port=8086 --target-port=8086 --protocol=TCP
```
![image](https://user-images.githubusercontent.com/86943561/129311017-c33ea237-1c6b-4882-af95-4bb2f4faee16.png)
- influxDB로 데이터를 전송하려면 ip 192.168.100.201 / port 8086 으로 접근해야함

**2. influxdb pod로 접근하여 influxdb 설정 파일 수정**
- /etc/influxdb/influxdb.conf 파일에 HTTP 설정 추가
```
[http]
  # Determines whether HTTP endpoint is enabled.
  enabled = true

  # The bind address used by the HTTP service.
  bind-address = ":8086"

  # Determines whether user authentication is enabled over HTTP/HTTPS.
  auth-enabled = false
```

**3. 실습을 위한 vm1(sensor node), vm2(edge server) 생성 후 MQTT publisher, subscriber, broker 구축**
- vm1 - publisher
```
sudo apt install -y python-pip
pip install paho-mqtt
sudo snap install -y mosquitto
```
- vm2 - subscriber
```
sudo apt install -y python-pip
pip install paho-mqtt
sudo apt install -y mosquitto
sudo apt install -y mosquitto-clients
sudo apt install -y python-influxdb
```

**4. vm2 - sub.py 실행 후 vm1 - pub.py 실행**
- https://github.com/CCCR-FLFD-smart-farm-based-on-ARM/MQTT

**5. influxdb pod로 접근하여 DB가 전송받은 데이터 확인**
![image](https://user-images.githubusercontent.com/86943561/129312630-b54be468-5923-4be5-81fe-98d4e0df5d0b.png)
