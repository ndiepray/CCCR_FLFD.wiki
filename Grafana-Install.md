```
1. grafana 설치
wget https://dl.grafana.com/oss/release/grafana_7.5.2_amd64.deb
sudo dpkg -i grafana_7.5.2_amd64.deb

sudo systemctl start grafana-server
sudo systemctl status grafana-server


2. grafana 설정
# /etc/grafana/grafana.ini 파일 수정
[server]
# Protocol (http, https, socket)
protocol = http

# The ip address to bind to, empty will bind to all interfaces
;http_addr =

# The http port  to use
http_port = 3000

3. grafana 접속
sudo service grafana-service restart

http://<ip>:3000 으로 grafana 웹페이지에 접속

4. data sources 추가 후 dashboard 추가해서 query문 작성
참고: https://diyi0t.com/visualize-mqtt-data-with-influxdb-and-grafana/
```