## Jenkins

![Banner](https://www.vectorlogo.zone/logos/jenkins/jenkins-ar21.png)

### Concept diagram 

![Build CI](https://user-images.githubusercontent.com/32587640/161434576-4a5c3cfc-9b46-44de-b02d-9dfc1da2c7bf.jpg)

### Installing 

Pull the LTS docker image release of Jenkins

```sh
$ sudo docker pull jenkins/jenkins:lts
```

Confirm that the image download was successful

```sh
$ docker images

REPOSITORY        TAG       IMAGE ID       CREATED       SIZE
jenkins/jenkins   lts       ba37b97921de   2 weeks ago   464MB
```

We need a persistent storage for Jenkins data to ensure that the data is made to remain intact and can, therefore, be re-used in the event that the container shuts down or crashes.

```sh
$ sudo mkdir ~/jenkins_home
$ sudo chown -R 1000:1000 ~/jenkins_home
```

Running jenkins container

```sh
docker run -p 0.0.0.0:8080:8080 -p 0.0.0.0:50000:50000 -d -v /var/run/docker.sock:/var/run/docker.sock -v /home/ec2-user/jenkins_home:/var/jenkins_home jenkins/jenkins:lts
```

![Jenkins](./src/aws_instances/img2.png)

---

### Configuring new agent

With terraform created new instance - Jenkins agent:

![New instance](./src/jenkins/img1.png)

After created new node - agent-1:

![New node](./src/jenkins/img2.png)

Connected into agent-1 and executed follow commands:

```sh
$ sudo apt install default-jre
$ sudo usermod -aG docker ubuntu
$ sudo chown root:ubuntu /usr/local/bin/docker-compose
$ sudo chmod 666 /var/run/docker.sock
```

### Create a new job

Job-pipeline using GitHub hook trigger for GITScm polling, looking into main branch, looking for push requests

Added github webhook:

![Github WebHook](./src/jenkins/img4.png)

Imported `.env` file to Jenkins credentials

![ENV](./src/jenkins/img5.png)

Created Jenkins pipeline:

```Jenkinsfile
pipeline {
  agent {
    label 'agent-1'
  }

    stages {
    stage('Setupping ENV file') {
        steps{
          script {
            withCredentials([file(credentialsId: 'ENV_FILE', variable: 'ENV_FILE')]){
              writeFile(file: ".env", text: readFile(ENV_FILE))
            }
          }
        }
    }
    stage('Check docker & docker compose versions') {
      steps {
          sh '''
            docker --version 
            docker-compose --version
          '''
      }
    }
    stage('Build docker image') {
      steps {
        sh 'docker-compose build'
      }
    }
    stage('Running docker container') {
        steps {
            sh 'docker-compose up -d'
        }
    }
    stage('Testing Wagtail App'){
      steps {
        sh 'docker exec -i wagtail python manage.py test'
      }
    }
    stage('Availability test') {
        steps {
            sh 'sleep 20'
            sh 'curl -I https://0.0.0.0 -k'
        }
    }
...
```

Result:

![image](https://user-images.githubusercontent.com/32587640/161374653-7767c9dd-60e0-441f-9060-bc46a0e62d55.png)

