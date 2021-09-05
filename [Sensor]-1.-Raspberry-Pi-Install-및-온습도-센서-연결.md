### 라즈베리파이 설치 
- 라즈베리파이: Raspberry PI 4 4GB RAM 사용
- 사전준비: C 타입 충전기, microSD 카드, microSD 카드 리더기 , micro HDMI to HDMI 젠더, USB 키보드, USB 마우스, HDMI 가능한 모니터
- SD 카드 리더를 이용해서 SD 카드를 PC에 연결
- SD 카드에 라즈베리 파이 이미지 설치
    - Raspberry Pi imager 이용 https://www.raspberrypi.org/software/
    - 설치한 Raspberry Pi imager를 실행해서 설치할 OS와 드라이브를 선택하고 WRITE 버튼 클릭 (Raspberry Pi Desktop으로 설치)
![image](https://user-images.githubusercontent.com/86943561/131645489-1da36eea-2524-4deb-8633-567fb0a3c7af.png) ![image](https://user-images.githubusercontent.com/86943561/131645079-59ec02ee-7929-4763-8e83-b9caac9f01c7.png)

- 디스크 이미지가 설치된 SD 카드를 라즈베리 파이의 SD 카드 슬롯에 삽입
- 충전기, 키보드, 마우스, 모니터도 라즈베리파이에 연결
![20210901_175759](https://user-images.githubusercontent.com/86943561/131643746-ac6696be-aba6-4278-a8ee-2ef8e7ae1336.jpg)

- 라즈베리파이 초기화 및 설정
    - 사용하는 국가와 언어 시간대 설정
    - 사용자 패스워드 설정
    - 와이파이는 공유기의 2.4G 사용
    - 원격 접속을 위한 SSH 설정
        - Preferences > Raspberry Pi Configuration 
        - Interfaces 탭에서 SSH 옵션을 Enable으로 변경
    - 센서 연결을 위한 Serial port 옵션을 Enable로 변경
![image](https://user-images.githubusercontent.com/86943561/131645361-e0ac2cba-826b-484e-9f21-bab8c9aed46e.png) ![image](https://user-images.githubusercontent.com/86943561/131645311-c1096752-e1ee-47e7-acd0-0d259e07b847.png)

- 라즈베리파이 SSH 접속 (같은 공유기 내에서 접속 가능)
    - 별도의 마우스, 키보드, 모니터 없이 사용 가능하므로 작업의 편의성을 제공
    - 라즈베리파이에 연결된 와이파이 ip 확인
    - 다른 PC에서 ssh pi@[id] 명령어 입력하여 접속
![2021-09-01-185552_658x311_scrot](https://user-images.githubusercontent.com/86943561/131651680-68ad2070-a74a-40c6-b729-a766b4d6d27e.png) ![image](https://user-images.githubusercontent.com/86943561/131651901-067efc6f-ca99-4f5d-ad70-570e80d04b07.png)

### 라즈베리파이 센서 연결
- 온습도 센서: DHT11 사용
- DHT11센서 : 2,7,9번 ( '+': 2번, out: 7번, '-': 9번 )
    - 센서는 아래 그림을 참고하여 연결
![image](https://user-images.githubusercontent.com/86943561/131641003-a1df35a8-98f0-4bff-a9c5-1aa05d848a37.png)

- 소프트웨어 설치
    - 라즈베리안 소프트웨어 업데이트
    ```
    sudo apt-get update
    ```
    - 파이썬3 설치
    ```
    sudo apt-get install python3-pip
    ```
    - python 라이브러리 설치를 위한 setuptools 설치
    ```
    sudo python3 -m pip install --upgrade pip setuptools wheel
    ```
    - 온습도 센서 데이터 연결 후 데이터 값을 출력하기 위한 Adafruit_DHT 라이브러리 설치
    ```
    sudo pip3 install Adafruit_DHT
    ```

- 라즈베리파이에 연결 된 센서 데이터 값 확인
    - dht11.py 작성 후 실행 https://github.com/ndiepray/CCCR_FLFD/blob/main/raspberrypi/dht11.py
    - Adafruit DHT 라이브러리가 라즈베리파이 4에 대해 지원하지 않아서 발생하는 오류 http://112.217.198.156:9000/CCCR-EDU/2021-FLFD/issue/9
    - dth11.py 재실행 후 온습도 센서 데이터 값 확인

    ![image](https://user-images.githubusercontent.com/86943561/131654695-63b09701-e827-4c58-897b-5455dbe66bdb.png)