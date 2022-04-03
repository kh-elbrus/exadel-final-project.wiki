# Jenkins & Kubernetes

![Banner](https://miro.medium.com/max/1002/1*ojRC6sUbUvxpM__j-3LFNA.png)

### Useful resources

- [you need to learn Kubernetes RIGHT NOW!!](https://www.youtube.com/watch?v=7bA0gTroJjw&t=890s)
- [Kubernetes in 5 mins](https://www.youtube.com/watch?v=PH-2FfFD2PU)
- [Networking with Kubernetes](https://www.youtube.com/watch?v=WwQ62OyCNz4)
- [Justmeandopensource - Kubernetes & Jenkins](https://www.youtube.com/watch?v=ObGR0EfVPlg&list=PL34sAs7_26wOuDEArkiGHjWtitsLsxGCL)
- [Кубернетес на ОЧЕНЬ простом языке](https://www.youtube.com/watch?v=q_nj340pkQo&list=PLg5SS_4L6LYvN1RqaVesof8KAf-02fJSi)
- [Continuous Delivery with Jenkins in Kubernetes engine](https://www.cloudskillsboost.google/focuses/1104?parent=catalog)
- [How To Setup Jenkins On Kubernetes Cluster – Beginners Guide](https://devopscube.com/setup-jenkins-on-kubernetes-cluster/)

### Concept diagram

![Build CD](https://user-images.githubusercontent.com/32587640/161434628-7a9cf369-943b-47e6-b355-2a3d62eb79ea.jpg)

### Deploy

1. Installing plugins

For deliver our containers into Kubernetes we need to setup a few Jenkins Plugins:

Kubernetes:

![image](https://user-images.githubusercontent.com/32587640/161372364-fda96e3b-0108-47b2-8643-c7bc575ea393.png)

Kubernetes Continuous Deploy:

```
Pay attention to the version of plugin - v1.0.0
```

![image](https://user-images.githubusercontent.com/32587640/161372513-47c059bb-bb6d-4c9a-bcf8-06860b9f431d.png)

2. Adding kube config

Go to the credentials management, and insert kube config like secret file type

![image](https://user-images.githubusercontent.com/32587640/161372721-c2454f8f-079f-44aa-a14b-f6641e42be1c.png) 

3. Adding to `Build Wagtail app` pipeline the login & pushing stage

Go to the credential management, and add DOCKERHUB ACCESS TOKEN 

![image](https://user-images.githubusercontent.com/32587640/161372919-9751739a-123d-4591-9482-56d07ade9855.png)

Then, changing the code of pipeline to: 

```yml
...
    stage('Login to DockerHub') {
        steps {
            sh 'echo $DOCKERHUB_CREDS_PSW | docker login -u $DOCKERHUB_CREDS_USR --password-stdin'
        }
    }
    stage('Pushing to DockerHub') {
        steps {
            sh 'docker-compose push'
        }
    }
...
```

![image](https://user-images.githubusercontent.com/32587640/161374185-fd2f74b4-229c-49b2-8ed1-4e92920db27a.png)


4. Create k8s deployment and conJob configs

`k8s/deployment.yaml`:

```yml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: postgres
          image: elbrus/postgres
          ports:
            - containerPort: 5432
          env:
            - name: POSTGRES_DB
              valueFrom:
                secretKeyRef:
                  name: pgdb
                  key: POSTGRES_DB
            - name: POSTGRES_USER
              valueFrom:
                secretKeyRef:
                  name: pguser2
                  key: POSTGRES_USER
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: pgpwd 
                  key: POSTGRES_PASSWORD
        - name: wagtail
          image: elbrus/wagtail
          ports:
            - containerPort: 8000
          env:
            - name: SECRET_KEY
              valueFrom:
                secretKeyRef:
                  name: djsecretkey
                  key: SECRET_KEY
            - name: POSTGRES_HOST
              valueFrom:
                secretKeyRef:
                  name: pghost
                  key: POSTGRES_HOST
            - name: POSTGRES_DB
              valueFrom:
                secretKeyRef:
                  name: pgdb
                  key: POSTGRES_DB
            - name: POSTGRES_USER
              valueFrom:
                secretKeyRef:
                  name: pguser2
                  key: POSTGRES_USER
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: pgpwd 
                  key: POSTGRES_PASSWORD

---

apiVersion: v1
kind: Service 
metadata:
  name: web-service 
spec:
  type: LoadBalancer
  ports:
    - name: http 
      port: 80
      targetPort: 8000
    - name: db 
      port: 5432
      targetPort: 5432
  selector:
    app: web
```

CronJob yaml config `k8s/croJob/s3-backup.yaml` - this config will make a schedule backups of postgres database:

```yml
apiVersion: batch/v1beta1
kind: CronJob
metadata:
  name: db-backup
spec:
  # Every day at 1 AM
  schedule: "0 1 * * *"
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: postgres-backup
            image: elbrus/postgres-backups
            env:
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: pgpwd
                  key: POSTGRES_PASSWORD
            - name: POSTGRES_USER
              valueFrom:
                secretKeyRef:
                  name: pguser2
                  key: POSTGRES_USER
            - name: POSTGRES_DB
              valueFrom:
                secretKeyRef:
                  name: pgdb
                  key: POSTGRES_DB
            - name: POSTGRES_HOST
              value: "web-service"
            - name: AWS_ACCESS_KEY_ID
              valueFrom:
                secretKeyRef:
                  name: aws-access-key-id
                  key: AWS_ACCESS_KEY_ID
            - name: AWS_SECRET_ACCESS_KEY
              valueFrom:
                secretKeyRef:
                  name: aws-secret-key
                  key: AWS_SECRET_ACCESS_KEY
            - name: AWS_DEFAULT_REGION
              value: us-east-1
            - name: S3_BACKUP_PATH
              value: s3://pg-buckup/backups/
          restartPolicy: OnFailure
```

5. Create a secrets in kubernetes cluster 

Method 1: 

```powershell
PS > kubectl create secret generic aws-secret-key --from-literal=AWS_SECRET_ACCESS_KEY=<YOUR-SECRET-KEY>
PS > kubectl create secret generic aws-access-key-id --from-literal=AWS_ACCESS_KEY_ID=<YOUR-ACCESS-KEY-ID>
PS > kubectl create secret generic aws-default-zone --from-literal=AWS_DEFAULT_ZONE=<YOUR-DEFAULT-ZONE>
PS > kubectl create secret generic aws-s3-backet-path --from-literal=AWS_DEFAULT_ZONE=<YOUR-S3-BACKET-PATH>
PS > kubectl create secret generic djsecretkey --from-literal=SECRET_KEY=<YOUR-DJANGO-SECRET-KEY>
PS > kubectl create secret generic pgdb --from-literal=POSTGRES_DB=<YOUR-POSTGRES-DB-NAME>
PS > kubectl create secret generic pghost --from-literal=POSTGRES_HOST=<YOUR-POSTGRES-HOSTNAME>
PS > kubectl create secret generic pgpwd --from-literal=POSTGRES_PASSWORD=<YOUR-POSTGRES-PASSWORD>
PS > kubectl create secret generic pguser --from-literal=POSTGRES_USER=<YOUR-POSTGRES-USERNAME>
```

Method 2:

```powershell
kubectl create secret generic web-app-secrets --from-file=/path/to/.env
```

6. Create, build & push new docker container for schedule backup 

`pgbackup/Dockerfile`

```Dockerfile
FROM ubuntu:20.04

ENV BACKUP_DIR=/home/postgres/backup

ENV TZ=Asia/Tashkent
RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone

RUN apt update
RUN apt install -y lsb-release wget awscli postgresql-client
RUN lsb_release -c -s > /tmp/lsb_release

RUN useradd -rm -d /home/postgres -s /bin/bash -g root -G sudo -u 1001 postgres

ADD docker-entrypoint.sh /home/postgres/docker-entrypoint.sh
RUN chmod +x /home/postgres/docker-entrypoint.sh && chown postgres /home/postgres/docker-entrypoint.sh

ENTRYPOINT ["/home/postgres/docker-entrypoint.sh"]
```

`pgbackup/docker-entrypoint.sh`

```sh
#!/bin/bash

mkdir $BACKUP_DIR
echo $POSTGRES_PASSWORD > ~/.pgpass && chmod 600 ~/.pgpass
export PGPASSFILE=~/.pgpass
pg_dump -U $POSTGRES_USER -h $POSTGRES_HOST $POSTGRES_DB > $BACKUP_DIR/backup-$(date +"%m-%d-%Y-%H-%M").sql
aws s3 cp $BACKUP_DIR/backup-$(date +"%m-%d-%Y-%H-%M").sql $S3_BACKUP_PATH
```

Building & push it to the DockerHub:

```sh
$ docker login
$ docker build . -t elbrus/postgres-backups
$ docker push elbrus/postgres-backups
```

![image](https://user-images.githubusercontent.com/32587640/161374205-5468577c-34c0-4c11-bc70-9e1b74961322.png)

7. Changing the code of pipeline to:

```yml
...
stage('Deploying app to k8s') {
        steps {
           script {
                kubernetesDeploy(
                    configs: 'k8s/',
                    kubeconfigId: 'AKS_CONFIG',
                    enableConfigSubstitution: true
                )
            }
        }
    }
  }
  post {
    always {
      sh 'docker logout'
    }
  }
}
```

This new stage will deploy all kube configs to the `kube_master` cluster

![image](https://user-images.githubusercontent.com/32587640/161374075-07c523f9-ebbc-4761-9037-946b08ea5d7d.png)
![image](https://user-images.githubusercontent.com/32587640/161374101-69492d33-5c2e-455f-b448-de3e02baea73.png)

8. View result in kube cluster

![image](https://user-images.githubusercontent.com/32587640/161374281-7b8a046d-54eb-4b0c-9e54-300523293973.png)

9. View backups in s3 bucket  

![image](https://user-images.githubusercontent.com/32587640/161374340-e5b7b454-bf1a-48c2-87a6-a18b4ef546f9.png)

10. View result & availability of web application 

![image](https://user-images.githubusercontent.com/32587640/161374410-55edd2a3-90ff-45aa-ab83-29ebce72fb4d.png)
![image](https://user-images.githubusercontent.com/32587640/161374432-dbff3e10-cd3a-4809-9f39-e9292fdca7fe.png)




