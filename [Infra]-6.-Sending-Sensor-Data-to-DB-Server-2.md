### 프로젝트 구성도
- 기존 Kubernets 구성도에 Sensor Node, Edge Node 구성도 추가
    - 데이터 전송을 위해 Kubernetes Cluster에 공유기를 통한 Public Network 설정이 필요 (Bridge Network)
    - 공유기에 장애가 발생해도 Kubernetes Clutser를 유지하기 위해 Private Network 설정이 필요 (Host-Only Network) 
![image](https://user-images.githubusercontent.com/86943561/131571813-e9289071-ca62-4134-9e17-c15011b522b6.png)
- 구성도 수정
![image](https://user-images.githubusercontent.com/86943561/132202599-ed983242-99e0-4bc0-ad46-f718930a210d.png)

### 네트워크 설정
- 기존 VM 네트워크 설정
    - Adapter 1 : NAT
    - Adapter 2 : Host-Only
- 변경 된 VM 네트워크 설정
    - Adapter 1 : NAT (내부 네트워크를 구축하여 VM 간 통신)
    - Adapter 2 : Bridged (Host로부터 IP 할당을 받아서 Host를 통해 외부 네트워크와 통신)
    - Adapter 3 : Host-Only (공유기로부터 IP를 할당 받아서 공유기를 통해 외부 네트워크와 통신)
![image](https://user-images.githubusercontent.com/86943561/131669197-ab990e51-77d2-4c11-bbcd-ddb5cf629fcd.png)
- 2차 변경 : V-raptor 환경에서는 Bridged Network만 사용

- 기존 VM 네트워크에 Adapter를 추가하였는데 ip 할당이 되지 않는 문제가 있어서 Vagrantfile 수정 후 재배포 하였습니다.
    - http://112.217.198.156:9000/CCCR-EDU/2021-FLFD/issue/10

### 데이터 전송
- 사전준비 : Kubernetes Cluster에 InfluxDB 구축 및 설정
    - http://112.217.198.156:9000/CCCR-EDU/2021-FLFD/post/21 https://github.com/ndiepray/CCCR_FLFD/tree/main/InfluxDB/influxdb
- MQTT 프로토콜 사용
    - Raspberry Pi : Publisher 역할
    - Kubernetes Control Plane : Subscriber 역할
    - 기존 pub.py 수정
        - 기존 코드 : https://github.com/ndiepray/CCCR_FLFD/blob/main/MQTT_2/influxdb_pub.py
        - pub.py 코드에 dht11.py 추가
        - InfluxDB Service의 LoadBalaner EXTERNAL IP를 확인하여 InfluxDB에 접속하기 위한 InfluxDBClient 부분의 IP 수정
        - 공유기가 할당한 Subscriber의 IP 확인 후 수정
        ```
        # IP, Port
        client.connect('172.30.1.5', 1883)
        ```
        - temperature topic과 humidity topic으로 나눔 -> InfluxDB에서 온도 센서 데이터는 temperature 테이블에 저장, 습도 센서 데이터는 humidity 테이블에 저장
        ```
        # Sensor data 값이 저장된 json 파일 생성 후 전송
        json_test1=json.dumps(dict1)
        json_test2=json.dumps(dict2)
        client.publish('temperature', json_test1, 1)
        client.publish('humidity', json_test2, 1)
        ```
        - 수정 후 코드 : https://github.com/ndiepray/CCCR_FLFD/blob/main/MQTT_3/pub.py
    - 기존 sub.py 수정
        - 기존 코드 : https://github.com/ndiepray/CCCR_FLFD/blob/main/MQTT_2/influxdb_sub.py
        - InfluxDB Service의 LoadBalaner EXTERNAL IP를 확인하여 InfluxDB에 접속하기 위한 InfluxDBClient 부분의 IP 수정
        ![image](https://user-images.githubusercontent.com/86943561/131686766-4fdc3abd-af94-4672-b905-03c98e0713b1.png)
        ```
        # IP, Port, ID, Password, Database Name
        dbclient = InfluxDBClient('192.168.100.200', 8086, 'root', 'root1234', 'sensordata')
        ```
        - 공유기가 할당한 Subscriber의 IP 확인 후 수정
        ```
        # IP, Port
        client.connect('172.30.1.5', 1883)
        ```
        - temperature topic과 humidity topic으로 나눔 -> InfluxDB에서 온도 센서 데이터는 temperature 테이블에 저장, 습도 센서 데이터는 humidity 테이블에 저장
        ```
        client.subscribe('temperature', 1)
        client.subscribe('humidity', 1)
        ```
        - 수정 후 코드 : https://github.com/ndiepray/CCCR_FLFD/blob/main/MQTT_3/sub.py

- 데이터 전송
    - Publisher에서 pub.py 실행 후 Subscriber에서 sub.py 실행
![image](https://user-images.githubusercontent.com/86943561/131690930-f4f286a4-b69a-4718-a81b-966b226badad.png)
    - InfluxDB Pod에 접속하여 전송 받은 온도 센서 데이터, 습도 센서 데이터 확인
![image](https://user-images.githubusercontent.com/86943561/131691294-5b051683-c237-44b7-b741-4288a49c6265.png) ![image](https://user-images.githubusercontent.com/86943561/131691448-205daecb-f200-4245-b6f7-d8d6a9f2be72.png)