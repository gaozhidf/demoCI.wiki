> This is a demo CI project, which would no longer maintain  
> You can follow Todo List to create the project

# Todo List For DemoCI (Git + Travis-CI + hub.docker)

- [Stage 1](#stage-1)
    - [1. Start a java project in github](#1-start-a-java-project-in-github)
    - [2. Add a CI job in Travis-CI](#2-add-a-ci-job-in-travis-ci)
    - [3. Add a docker image in hub.docker](#3-add-a-docker-image-in-hubdocker)
    - [4. ~~Set up rancher in the server~~(too complex to use)](#4-set-up-rancher-in-the-servertoo-complex-to-use)
    - [5. Setup a local linux server](#5-setup-a-local-linux-server)
- [Stage 2](#stage-2)
    - [1. Add the ansible to deploy docker containers](#1-add-the-ansible-to-deploy-docker-containers)


## Stage 1

### 1. Start a java project in github
- [x] a. Set up a project
    - [x] i. https://hellokoding.com/spring-boot-hello-world-example-with-freemarker/
- [x] b. Build a war for source code
    - [x] i. https://docs.spring.io/spring-boot/docs/current/reference/html/howto-traditional-deployment.html
- [ ] c. Build a zip for static files
- [x] d. Add the .travis.yml for Travis-CI
- [x] e. Add a dockerfile for building docker
    - [x] i. https://github.com/benweizhu/spring-war-with-docker-tomcat
- [x] f. Use docker-compose to build, run and push images
    - [x] i. https://docs.docker.com/compose/gettingstarted/#step-2-create-a-dockerfile
    - [x] ii. https://stackoverflow.com/questions/44284484/docker-compose-share-named-volume-between-multiple-containers
- [x] g. Update workflow with asciiflow
http://asciiflow.com/

### 2. Add a CI job in Travis-CI
- [x] a. Add a CI job
    - [x] i. https://travis-ci.org/gaozhidf/demoCI
- [x] b. Add environment variables for hub.docker login
    - [x] i. https://docs.travis-ci.com/user/docker/
- [x] c. Add a job about multi stages 
    - [x] i. https://docs.travis-ci.com/user/build-stages/share-docker-image/
- [ ] d. Add a authorize key for non-login
    - [ ] i. https://juejin.im/post/5a9e1a5751882555712bd8e1

### 3. Add a docker image in hub.docker
- [x] a. Add a docker image in hub.docker
    - [x] i. Add a demo_ci image for main service
    - [x] ii. Add a demo_ci_static_server images for static server
- [ ] b. ~~Add a webhook for Rancher~~

### 4. ~~Set up rancher in the server~~(too complex to use)
- [x] a. ~~Setup the rancher server~~
    - [x] i. ~~https://rancher.com/docs/rancher/v1.6/en/quick-start-guide/~~
    - [x] ii. ~~Url: http://123.206.23.165:8080 User: demo, Pass: demo~~
- [x] b. ~~Setup the rancher agent~~
- [ ] c. ~~Add a hook from hub.docker~~
    - [ ] i. ~~Access key:~~
    ~~BFE436E152D4XXXX~~
    ~~Secret key:~~
    ~~35QummvmoTLExQGijiRkKWsrgdzygR38XXXXX~~
    
### 5. Setup a local linux server
- [x] a. Add a local ubuntu
- [x] b. Add a new user named travis, which has  docker group
    - [x] i. https://askubuntu.com/questions/477551/how-can-i-use-docker-without-sudo
- [x] c. Install a local docker client
    - [x] i. https://medium.com/@sebagomez/installing-the-docker-client-on-ubuntus-windows-subsystem-for-linux-612b392a44c4
- [x] d. Update openssh in wsl
    - [x] i. https://superuser.com/questions/1111591/how-can-i-ssh-into-bash-on-ubuntu-on-windows-10/1114162#1114162
- [x] e. Add frp client
    - [x] i. https://github.com/fatedier/frp

## Stage 2

### 1. Add the ansible to deploy docker containers
- [x] a. Use hosts file to deploy multi servers
    - [x] i. http://docs.ansible.com/ansible/latest/user_guide/intro_inventory.html
- [x] b. Use ansible docker container
    - [x] i. https://hub.docker.com/r/williamyeh/ansible/
- [x] c. Meet serval problem
    - [x] i. Failed to import docker-py for docker_container module
    - [x] ii. Failed to get information on remote file
    - [x] iii. In YAML, how do I break a string over multiple lines?