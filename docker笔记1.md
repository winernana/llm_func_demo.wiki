https://yeasy.gitbook.io/docker_practice/image/list  <br>
docker底层技术支持:：Namespaces（做隔离）、CGroups（做资源限制）、UnionFS（镜像和容器的分层） the-underlying-technology Docker 底层架构分析 <br>
docker容器拥有自己的root文件系统,自己的网络配置、自己的进程空间、甚至自己的用户ID空间。容器内的进程是运行在一个隔离的环境里，使用起来，就好像是在一个独立于宿主的系统下操作一样。这种特性使得容器封装的应用比直接在宿主运行更加安全。<br>

直接前往[官方文档](https://docs.docker.com/install/)选择合适的平台安装即可，比如我们这里想要在centos系统上安装 Docker，这前往地址https://docs.docker.com/install/linux/docker-ce/centos/根据提示安装即可。<br>

**编写Dockerfile文件，编写指令**：如，使用FROM指令指定基础镜像，COPY指令复制文件，RUN指令指定要运行的命令，ENV设置环境变量，EXPOSE指定容器要暴露的端口，WORKDIR设置当前工作目录，CMD容器启动时运行命令，等等指令构建镜像。  

### 安装docker
确定操作系统内核版本（CentOS 7要求64位，内核版本3.10+；CentOS 6要求64位，内核版本2.6+）：**uname -r**;   

更新系统底层的库文件（建议一定要执行，否则在使用Docker时可能会出现莫名其妙的问题）: **yum update**;  

移除可能存在的旧的Docker版本：**yum list installed | grep docker  yum erase -y docker docker-common docker-engine**

通过yum工具包添加yum源：**yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo**

在CentOS下使用yum安装Docker-ce并启动：**yum -y install docker-ce**    

**Docker Daemon**启动: service docker start  或者systemctl start docker.service  
启动成功后，通过 ps命令即可看到 docker daemon 进程  : ps aux | grep dockerd

**systemctl start docker**

查看Docker的信息和版本：**docker version   |||  docker info**；  

从Docker的镜像仓库下载名为hello-world的镜像文件： **docker pull hello-world**；  

查看所有镜像文件： **docker images**；  

通过镜像文件创建并运行容器:docker container run --name mycontainer hello-world   
说明:其中mycontainer是我们给容器起的名字，跟在--name参数之后；hello-world就是我们刚才下载的镜像文件。  

**如果要删除这个容器，可以使用下面的命令**: docker container rm mycontainer   

**在删除容器之后，我们还可以删除刚才下载的镜像文件**:   docker rmi hello-world

**docker container run -d -p 80:80 --rm --name mynginx nginx**   
命令参数说明:-d表示容器在后台运行,并显示容器的ID; -p是用来映射容器的端口到宿主机的端口,冒号前面是宿主机的端口,冒号后面是容器内部使用的端口; -rm表示容器停止后自动删除容器(执行命令docker container stop mynginx后，容器就不复存在了);    

如果需要将自己的Web项目（页面）部署到Nginx上，可以使用容器拷贝命令将指定路径下所有的文件和文件夹拷贝到容器的指定目录中。  
docker container cp /root/web/index.html mynginx:/usr/share/nginx/html  

如果不愿意拷贝文件也可以在创建容器时通过数据卷操作--volume将指定的文件夹映射到容器的某个目录中  
docker container run -d -p 80:80 --rm --name mynginx --volume /root/docker/nginx/html:/usr/share/nginx/html  

**查看运行中的容器**: docker ps  

要启动和停止容器: docker start mynginx   /    docker stop mynginx   

**要删除正在运行中的容器**:  docker rm -f mynginx    

说明:上面创建容器和拷贝文件的命令中，container是可以省略的，也就是说docker container run和docker run是一样的，而docker container cp和docker cp是一样的。此外，命令中的--volume也可以缩写为-v，就如同-d是--detach的缩写，-p是--publish的缩写。$PWD代表宿主系统当前文件夹，这些对于使用过Unix或者Linux系统的人来说，应该是很容易理解的。  

**我们先用docker exec命令进入容器的交互式环境**: docker exec -it mysql8x /bin/bash   

### 运行redis
接下来我们试一试运行多个容器并让多个容器之间通过网络通信。我们创建4个Redis容器来实现一主三从的主从复制结构。  
docker run -d -p 6379:6379 --name redis-master redis   
docker run -d -p 6380:6379 --name redis-slave-1 --link redis-master:redis-master redis redis-server --replicaof redis-master 6379   
docker run -d -p 6381:6379 --name redis-slave-2 --link redis-master:redis-master redis redis-server --replicaof redis-master 6379   
docker run -d -p 6382:6379 --name redis-slave-3 --link redis-master:redis-master redis redis-server --replicaof redis-master 6379   
上面的命令中，--link参数用于给容器创建网络别名，因为三台从机（slave）需要通过网络连接自己的主机（master）。虽然，我们可以通过docker inspect --format '{{ .NetworkSettings.IPAddress }}' <container-ID>命令来查看到容器的IP地址，但是由于容器的即装即用性，容器的IP地址有可能会发生变化，如果直接使用IP地址，在容器重启后就可能会因为IP地址的变化导致从机无法连接到主机。使用--link参数创建网络别名就是为了在启动Redis服务器时在redis-server后面的--replicaof参数后使用这个别名而不是IP地址。  

接下来我们进入名为redis-master的容器，看看主从复制的配置是否成功。docker exec -it redis-master /bin/bash ,通过redis-cli启动命令行工具

### 构建镜像
Docker镜像是由文件系统叠加而成的，系统的最底层是bootfs，相当于就是Linux内核的引导文件系统；接下来第二层是rootfs，这一层可以是一种或多种操作系统（如Debian或Ubuntu文件系统），Docker中的rootfs是只读状态的；Docker利用联合挂载技术将各层文件系统叠加到一起，最终的文件系统会包含有底层的文件和目录，这样的文件系统就是一个镜像。  

**构建镜像的两种方式**：  
1. 使用docker commit命令。（不推荐）  
2. 使用docker build命令和Dockerfile文件。  

**首先我们通过下面的命令查看容器的ID**: docker ls -a  

提交定制的容器:docker commit 014bdb321612 jackfrued/mywebserver  

查看镜像文件: docker images    
|REPOSITORY         |     TAG    |   IMAGE ID    |    CREATED      |       SIZE|  
|jackfrued/mywebserver  | latest  |  795b294d265a  |  14 seconds ago  |    189 MB|

### 使用dockerfile构建镜像文件  
Dockerfile使用DSL（Domain Specific Language）来构建一个Docker镜像，只要编辑好了Dockerfile文件，就可以使用docker build命令来构建一个新的镜像。  

![image](https://github.com/user-attachments/assets/a11a038e-8234-4f2a-918e-92c8672aed3d)

![image](https://github.com/user-attachments/assets/df334cab-e939-4d19-b22f-e1188bc95ddc)
![image](https://github.com/user-attachments/assets/c1ac495f-344a-44ff-b84f-06faf056c1ca)
dockerfile文件特殊说明:dockerfile文件通过特殊指令来指定基础镜像(FROM指令)、创建容器后需要指定的命令（RUN指令）以及需要暴露的端口（expose）等信息。  

接下来我们使用docker build命令来创建镜像: **docker build -t "jackfrued/myapp" .**, 注意命令最后面的.千万不能漏掉,它表示从当前路径下寻找Dockerfile   

如果想知道镜像文件是如何创建出来的，可以使用下面的命令: docker history jackfrued/myapp   

使用该镜像来创建容器运行Web服务器: docker run -d -p 8000:8000 --name myapp jackfrued/myapp    




