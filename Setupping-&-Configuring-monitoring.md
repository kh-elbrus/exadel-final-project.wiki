# Grafana & Prometheus

![Banner](https://www.whitelabeldevelopers.tech/upload/glossary/384/headimg.webp)

### Download prometheus sources

```sh
$ cd /opt/
$ wget https://github.com/prometheus/prometheus/releases/download/v2.34.0/prometheus-2.34.0.linux-amd64.tar.gz
$ tar xvf prometheus-2.34.0.linux-amd64.tar.gz
$ mv prometheus-2.34.0.linux-amd64.tar.gz prometheus
```

Changing `prometheus.yml` to 

```yml
global:
  scrape_interval:     120s 
  evaluation_interval: 120s 

  external_labels:
      monitor: 'DevOps Monitoring'

rule_files:
  # - "alert.rules"
  # - "first.rules"
  # - "second.rules"

scrape_configs:
  - job_name: 'prometheus'
    scrape_interval: 120s
    static_configs:
         - targets: ['localhost:9090','cadvisor:8080','node-exporter:9100']

```

### Creating docker-compose file

In `docker-compose.yml` there're a few main services: grafana, prometheus, node-exporter, cadvisor:

```yml
version: "3"

services:
  prometheus:
    image: prom/prometheus
    user: root
    container_name: monitoring_prometheus
    restart: unless-stopped
    volumes:
      - /opt/prometheus:/etc/prometheus/
      - /opt/prometheus/data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--web.console.libraries=/etc/prometheus/console_libraries'
      - '--web.console.templates=/etc/prometheus/consoles'
    expose:
      - 9090
    ports:
      - 0.0.0.0:9090:9090
    links:
      - cadvisor:cadvisor
      - node-exporter:node-exporter
  node-exporter:
    image: prom/node-exporter:latest
    container_name: monitoring_node_exporter
    restart: unless-stopped
    expose:
      - 9100
    ports:
      - 0.0.0.0:9100:9100

  cadvisor:
    image: google/cadvisor:latest
    container_name: monitoring_cadvisor
    restart: unless-stopped
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:rw
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
    expose:
      - 8080
    ports:
      - 0.0.0.0:8080:8080

  grafana:
    image: grafana/grafana-oss
    container_name: monitoring_grafana
    restart: unless-stopped
    links:
      - prometheus:prometheus
    expose:
      - 3000
    ports:
      - 0.0.0.0:3000:3000
```

Run docker-compose:

```sh
$ sudo docker-compose up -d
$ sudo docker ps -a
CONTAINER ID   IMAGE                       COMMAND                  CREATED        STATUS        PORTS                    NAMES
5007016e2e51   grafana/grafana-oss         "/run.sh"                28 hours ago   Up 28 hours   0.0.0.0:3000->3000/tcp   monitoring_grafana
86fb0bab80c1   prom/prometheus             "/bin/prometheus --c…"   28 hours ago   Up 28 hours   0.0.0.0:9090->9090/tcp   monitoring_prometheus
8edb3a55ec93   google/cadvisor:latest      "/usr/bin/cadvisor -…"   28 hours ago   Up 28 hours   0.0.0.0:8080->8080/tcp   monitoring_cadvisor
c6b426633eb8   prom/node-exporter:latest   "/bin/node_exporter"     28 hours ago   Up 28 hours   0.0.0.0:9100->9100/tcp   monitoring_node_exporter
```

### Dashboard - Grafana server

Monitoring server and docker containers

![Monitoring](./src/monitoring/img1.png)
![Monitoring](./src/monitoring/img2.png)

### Create Demo user & permissions 

Created Demo user with view permission

username: demo@demo.com
password: N8$nRC^^$qZB

![Demo](./src/monitoring/img3.png)
![Demo](./src/monitoring/img4.png)

👉 [You can login and view dashboards](http://3.233.17.161:3000/d/aB1PoNs7k/monitoring-grafana-server?orgId=1&refresh=5m&from=1648399971547&to=1648486371547)

### Kubernetes monitoring 

// TODO: add kubs monitoring