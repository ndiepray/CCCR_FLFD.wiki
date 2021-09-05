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