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

1. Setup Azure Kubernetes Cluster, the main thing is choose the Standard subscription, in this subscription includes monitoring

![image](https://user-images.githubusercontent.com/32587640/161382357-9239c706-55e5-45fb-a51d-93a7bac9183a.png)

2. Section with pods keep default

3. Section Access enable AKS-managed Azure Active Directory 

![image](https://user-images.githubusercontent.com/32587640/161382421-f3e6a680-286b-4407-887e-320dae533a53.png)

4. Section with Networking enable http routing 

![image](https://user-images.githubusercontent.com/32587640/161382470-c6e1aa4b-3f4f-45fb-a123-6281583abc25.png)

5. Section Log analysis, we should create a new workspace & enable monitoring containers

![image](https://user-images.githubusercontent.com/32587640/161382520-241c9226-d66c-4090-a8c7-fd0a7576a55a.png)

6. Review & create! 

7. Coping kube config into vscode 

8. Install helm into machine 

Go to the official Helm repo & download release for target system 

```sh
$ wget https://get.helm.sh/helm-v3.8.1-linux-amd64.tar.gz
$ tar -zxvf helm-*
$ mv linux-amd64/helm /usr/local/bin/helm
```

9. Installing Prometheus into k8s  

```sh
$ helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
$ helm repo update
$ helm repo list
$ kubectl create ns prometheus
$ helm install prometheus prometheus-community/kube-prometheus-stack -n prometheus
$ kubectl get all -n prometheus
```

![image](https://user-images.githubusercontent.com/32587640/161382913-08851d9e-ca7a-4895-ac37-f37fe36cecb2.png)

10. Get the username & password of grafana 

```sh
$ kubectl get secret -n prometheus prometheus-grafana -o=jsonpath='{.data.admin-user}' | base64 -d
$ kubectl get secret -n prometheus prometheus-grafana -o=jsonpath='{.data.admin-password}' | base64 -d
```

11. Grafana & Prometheus port forwarding 

```sh
$ kubectl port-forward -n prometheus prometheus-grafana-5449b6ccc9-b4dv4 3000
$ kubectl port-forward -n prometheus prometheus-prometheus-kube-prometheus-prometheus-0 9090
```

![image](https://user-images.githubusercontent.com/32587640/161383127-6c9d9e9d-0ab6-4362-a8d1-582ae4209923.png)


12. Setupping Azure monitor data source

Create a new app role and give access into resource group 

```sh
$ az ad sp create-for-rbac --role="Monitoring Reader" --scopes="/subscriptions/xxxxxx-xxxx-xxxx-xxxxx/resourceGroups/AKS_RG"
```  

![image](https://user-images.githubusercontent.com/32587640/161383166-f41dcd38-0fc5-4e1c-940c-7e239e45d21c.png)

13. Setupping Auth creds of new app role into data source 

![image](https://user-images.githubusercontent.com/32587640/161385593-8374218f-e4bf-4134-82ae-d30edbdfdb0e.png)

14. Import already existed dashboard from community 

Download dashboard from [here](https://grafana.com/grafana/dashboards/10956) & import it with specified data source 

15. Result

![image](https://user-images.githubusercontent.com/32587640/161389783-76a145f3-7865-475e-8414-4231d321f0a4.png)
![image](https://user-images.githubusercontent.com/32587640/161389790-f3c5708b-23d2-429a-9a8d-7bf945a76f85.png)
![image](https://user-images.githubusercontent.com/32587640/161389812-6973db00-c6f4-4b7c-ae7d-5a9037775f08.png)
![image](https://user-images.githubusercontent.com/32587640/161389831-1d146594-d67f-46b2-9f45-83df3986e4e9.png)
![image](https://user-images.githubusercontent.com/32587640/161389761-dedc1e9b-802e-42f4-b111-8ed1a68b4a35.png)
![image](https://user-images.githubusercontent.com/32587640/161389773-718189f9-f3bc-45fb-a2ba-7fa8535421fa.png)



