## Jenkins

![Banner](https://www.vectorlogo.zone/logos/jenkins/jenkins-ar21.png)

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
