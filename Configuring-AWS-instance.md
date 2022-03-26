## AWS instance 

![Banner](https://www.ingrammicro.com.br/portal/wp-content/uploads/2019/10/banner-imnews-aws-e1571669988971-1030x405.png)

### General 

By concept `dockerize all things` it's necessary to install docker and docker-compose to all servers that we have. In order to archive this goal trying to use ansible that will helps automate routine work. 

In Ansible master server need to setup configurations file & first playbook. 

Directory structure:

```sh
├── ansible.cfg
├── inventory
│   ├── group_vars
│   │   ├── aws_redhat_servers
│   │   └── aws_ubuntu_servers
│   └── hosts.txt
├── playbooks
│   └── install-docker.yml
└── ssh
    ├── centos-ssh.pem
    └── ubuntu-ssh.pem
```

The docker installation playbook:

```yml
---
- name: 'Install Docker into RedHat & Debian based servers'
  hosts: all
  become: yes

  tasks:
    - block:
      - name: 'install docker into RedHat'
        yum:
          name: docker
          state: latest
      - name: 'start & enable the docker'
        service:
          name: docker
          state: started
          enabled: yes
      - name: 'install docker-compose'
        get_url:
          url: https://github.com/docker/compose/releases/download/1.29.2/docker-compose-Linux-x86_64
          dest: /usr/local/bin/docker-compose
          mode: u+x,g+x
      - name: linked docker compose
        ansible.builtin.command:
          cmd: ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose
      when: ansible_os_family == "RedHat"

    - block:
      - name: 'install requirements for installing docker into Debian'
        apt:
          pkg:
            - ca-certificates
            - curl
            - gnupg
            - lsb-release
            - apt-transport-https
            - python3-pip
            - python3-setuptools
            - python3-docker
          state: latest
          update_cache: true
      - name: 'add docker gpg apt key'
        apt_key:
          url: https://download.docker.com/linux/ubuntu/gpg
          state: present
      - name: 'add docker repo'
        apt_repository:
          repo: deb https://download.docker.com/linux/ubuntu focal stable
          state: present
      - name: 'update & install docker'
        apt:
          name: docker-ce
          state: latest
          update_cache: true
      - name: 'install docker-compose'
        get_url:
          url: https://github.com/docker/compose/releases/download/1.29.2/docker-compose-Linux-x86_64
          dest: /usr/local/bin/docker-compose
          mode: u+x,g+x
      - name: linked docker compose
        ansible.builtin.command:
          cmd: ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose
      when: ansible_os_family == "Debian"
```

Execution playbook:

```sh
$ ansible-playbook playbooks/install-docker.yml
$ ansible all -m shell -a 'docker --version && docker-compose --version' -b
```

![Result](./src/aws_instances/img1.png)

---

### Jenkins 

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
