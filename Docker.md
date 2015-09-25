Docker란, 

1. Host OS (Image)에 Guest구획 (컨테이너) 을 제공함. 
2. Guest구획의 활동은 Host OS에 영향을 미치지 않음. 
3. Guest구획의 활동은 기록됨
4. Guest구획의 활동을 모아서 하나의 Image를 생성가능. 

**설치**
```sh
$ wget -qO- https://get.docker.com/ | sh
```

**저장 위치 바꾸기**

```sh
#Ubuntu/Debian: edit your /etc/default/docker file with the -g option: 
DOCKER_OPTS="-dns 8.8.8.8 -dns 8.8.4.4 -g /mnt"
```
```
1) Stop docker: service docker stop. Verify no docker process is running ps faux
2) Double check docker really isn't running. Take a look at the current docker directory: ls /var/lib/docker/
2b) Make a backup - tar -zcC /var/lib docker > /mnt/pd0/var_lib_docker-backup-$(date +%s).tar.gz
3) Move the /var/lib/docker directory to your new partition: mv /var/lib/docker /mnt/pd0/docker
4) Make a symlink: ln -s /mnt/pd0/docker /var/lib/docker
5) Take a peek at the directory structure to make sure it looks like it did before the mv: ls /var/lib/docker/ (note the trailing slash to resolve the symlink)
6) Start docker back up service docker start
7) restart your containers
```
**명령**

이유는 모르겠지만 맥에서는 sudo안해도 되고, 우분투 서버에서는 꼭 sudo를 붙여줘야됨. 

```sh
$ docker search ubuntu # 우분투라는 이름을 가진 이미지를 검색함. 도커 서버에서 다운 받을 수 있음 
$ docker pull ubuntu:lastest # 기본 우분투 이미지의 최신 버전을 받아서 HostOS로 사용. 상당히 빠르다. 
$ docker images # 설치된 이미지 확인
$ docker-machine start default # 왜해야되는지는 모르겠다.
$ docker-machine ssh default # 왜해야되는지는 모르겠다.
$ docker run -i -t --name hello ubuntu /bin/bash # hello라는 이름의 컨테이너를 생성 
# /bin/bash를 실행하고, -i , -t (interactive, Pseudo-tty) 옵션을 주면 일반적인 커맨드 창을 열어줌.
# -d 옵션을 주면 백그라운드로 실행함

$ exit
# exit를 하면 컨테이너는 stop됨

$ docker start hello
# hello 컨테이너를 다시 실행 restart 하면 재부팅 stop하면 정지.

$ docker ps 
# docker 컨테이너 실행 현황 -a 옵션을 주면 정지된 애들까지 보여줌

$ docker attach hello # 실행된 컨테이너에 접속
# docker detach : ctrl + p + ctrl + q
$ docker rm hello # 컨테이너 제거
$ docker rmi ubuntu:latest # 이미지 삭제하기 

$ docker commit -a "Kang, Yang Jae <kangyangjae@gmail.com>" -m "add log.txt" hello kangbase:0.1
#hello 라는 컨테이너를 호스트 이미지에 병합하여 새로운 이미지를 만든다. -a 는 기록자, -m은 로그파일

## 새로운 이미지를 도커 허브에 올리는 과정
$ docker login # 도커허브에 가입해야됨 일단.
Username: ***
Password: 
Email: kangyangjae@gmail.com
WARNING: login credentials saved in /Users/kangyangjae/.dockercfg.
Login Succeeded

$ docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             VIRTUAL SIZE
kangbase            0.1                 1ceaa0f0bfc7        22 minutes ago      1.644 GB
ubuntu              latest              fa81ed084842        5 days ago          188.3 MB

$ docker tag 1ceaa0f0bfc7 k821209/bioinfo:0.1
# 도커 이미지를 허브에 올릴 수 있게 repo 이름 지어주는 것. 좀 귀찮은 스텝인듯?

$ docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             VIRTUAL SIZE
k821209/bioinfo     0.1                 1ceaa0f0bfc7        25 minutes ago      1.644 GB
kangbase            0.1                 1ceaa0f0bfc7        25 minutes ago      1.644 GB
ubuntu              latest              fa81ed084842        5 days ago          188.3 MB

$ docker push k821209/bioinfo:0.1

```

```sh
$ sudo docker pull k821209/bioinfo:0.1
0.1: Pulling from k821209/bioinfo
e118faab2e16: Pull complete 
7e2c5c55ef2c: Pull complete 
e04c66a223c4: Pull complete 
fa81ed084842: Pull complete 
1ceaa0f0bfc7: Already exists 
Digest: sha256:aedf5cbde894772968d068b29fada4923d96f76b1f3b8984ab2dc8ce96cb957a
Status: Downloaded newer image for k821209/bioinfo:0.1
$ sudo docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             VIRTUAL SIZE
k821209/bioinfo     0.1                 1ceaa0f0bfc7        55 minutes ago      1.644 GB
```