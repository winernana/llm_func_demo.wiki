**docker**:  https://www.quanxiaoha.com/docker/docker-tutorial.html  
https://www.quanxiaoha.com/docker/docker-look-image.html  

docker是一种轻量级的虚拟化技术,目的和虚拟机一样,都是为了床照"隔离环境";     
虚拟机采用操作系统级的资源隔离,容器采用的是进程级的系统隔离;    

**三大特点**:    
**轻量化**:一台主机上运行的多个 Docker 容器可以共享主机操作系统内核；启动迅速，只需占用很少的计算和内存资源。    
**标准开放**:Docker 容器基于开放式标准，能够在所有主流 Linux 版本、Microsoft Windows 以及包括 VM、裸机服务器和云在内的任何基础设施上运行。    
**安全可靠**:Docker 赋予应用的隔离性不仅限于彼此隔离，还独立于底层的基础设施。Docker 默认提供最强的隔离，因此应用出现问题，也只是单个容器的问题，而不会波及到整台主机。    

**docker的优势**:能够更高效的利用系统源/更快速的启动时间/一致的运行环境/持续交付和部署/更轻松的迁移/;   

Docker 有三大基本概念，分别是镜像（Image）、容器（Container）和仓库（Repository）。镜像是 Docker 容器运行的前提，仓库是存放镜像的场所。  
**容器**: 通过镜像运行的实例称之为容器;  
按照 Docker 最佳实践的要求，容器不应该向其存储层内写入任何数据，容器存储层要保持无状态化。所有的文件写入操作，**都应该使用[数据卷（Volume）]**(https://www.quanxiaoha.com/docker/docker-volume.html) 、或者 绑定宿主目录，在这些位置的读写会跳过容器存储层，直接对宿主（或网络存储）发生读写，其性能和稳定性更高。  
数据卷的生存周期**独立于容器**，容器消亡，数据卷不会消亡。因此，使用数据卷后，容器删除或者重新运行之后，**数据却不会丢失**。  

**镜像**:一个 Docker Registry 中可以包含多个 仓库（Repository）；每个仓库可以包含多个 标签（Tag）；每个标签对应一个镜像。通常一个仓库会包含同一个软件不同版本的镜像,而标签就常用于对应软件的各个版本.我们可以通过<仓库名>:<标签>的格式来指定具体是这个软件哪个版本的镜像.如果不给出标签,将以latest作为默认标签,表示最新的一个版本。例如ubuntu：18.04，如果忽略了标签比如ubuntu，那将视为：ubuntu：latest；  

**镜像仓库分类**：Docker Registry按照是否对外开放进行划分，可以分为两种类型：公共仓库和私有仓库。  
**公共仓库**：Docker官方提供了一个公共的镜像仓库，称为Docker Hub（https://hub.docker.com/）。Docker Hub上存储了大量的公共镜像，用户可以通过搜索镜像名称找到自己需要的镜像，并下载到本地使用。  
**私有仓库**： Docker还支持创建自己的私有镜像仓库，用于存储和共享自定义的镜像。私有仓库可以满足企业或个人对镜像管理的特殊需求，例如安全性、可控性等。常见的私有仓库有Docker官方提供的Docker Registry镜像、Harbor、Nexus等。 

**docker info**:查看docker配置信息;
**登录仓库**:docker login,是一个用于在Docker registry上进行身份验证的命令。Docker registry是用于存储和分发Docker镜像的镜像仓库。使用Docker login命令，你可以通过提供凭据（用户名和密码）登录到特定的Docker registry。    
docker login  
docker login -u 用户名  
docker login -u 用户名 -p 密码  

 **对于私有Docker registry**，你需要提供相应的URL，通常在登录时会指定。例如，要登录到私registry.example.com，您可以执行以下命令：docker login registry.example.com  

**docker pull**: 用于从Docker镜像仓库中拉取（下载）镜像的命令。  docker pull [OPTIONS] NAME[:TAG|@DIGEST]  
docker pull nginx:1.25.3  
**参数说明**： -a, --all-tags=true|false: 是否获取仓库中所有镜像，默认为否；--disable-content-trust: 跳过镜像内容的校验，默认为 true;

**docker tag镜像打标签(重命名)**: docker tag nginx:1.25.3  ggg/mynginx:1.25.3 (仓库/标签:版本)  
也可直接重命名产生一个新的镜像:docker tag ubuntu:latest ubuntu:101

**删除镜像**: docker rmi [镜像id]   docker rmi [镜像名称]:[镜像版本]   或者     docker image rm [image]  
参数说明:
-f, -force: 强制删除镜像，即便有容器引用该镜像；  
-no-prune: 不要删除未带标签的父镜像；  
 docker rmi ubuntu:latest   

**docker image inspect**: 用于获取有关Docker镜像的详细信息。它提供了有关镜像的元数据、配置和历史记录的完整视图。  

**docker run**: 用于以容器的形式运行一个镜像,可以将容器启动为基于镜像的实例  
OPTIONS：可选参数，用于配置和控制容器的各种方面。常见的选项包括：  
-d: 后台运行容器，并返回容器 ID；  
-i: 以交互模式运行容器，通常与 -t 同时使用；  
-P: 随机端口映射，容器内部端口随机映射到主机的端口；  
-p: 指定端口映射，格式为： 主机(宿主)端口:容器端口；  
-t: 为容器重新分配一个伪输入终端，通常与 -i 同时使用；  
--name="nginx-lb": 为容器指定一个名称；  
-h "mars": 指定容器的 hostname；  
-e username="ritchie": 设置环境变量；  
--cpuset-cpus="0-2" or --cpuset-cpus="0,1,2": 绑定容器到指定 CPU 运行；  
-m :设置容器使用内存最大值；  
--network="bridge": 指定容器的网络连接类型；  
--link=[]: 添加链接到另一个容器；  
--volume , -v: 绑定一个卷；  
--rm :shell 退出的时候自动删除容器。(一般不会设置该参数)   

**docker run -p/-P指定端口映射**:将主机的端口与容器的端口进行关联。可以简单的理解为把给宿主机的某个端口的流量给到了所绑定容器端口。假如不映射端口，我们默认访问的是宿主机的端口，并不是该容器的端口。从而造成无法很好的访问容器的端口。    
**示例1**:docker run -p 8080:80 nginx：1.25.3, 意味着将主机上的8080端口与容器的80端口进行映射,当你访问主机的8080端口,实际上是访问了容器的80端口;通常用于将容器中的服务暴露给主机以供外部访问;  
**示例2**: docker run -p nginx：1.25.3, 将自动将容器内部的所有已公开（EXPOSE）的端口与主机上的随机端口进行映射;  

**nginx**:是一款自由的、开源的、高性能的HTTP 服务器和反向代理服务器；  
Nginx可以作为反向代理服务器，将客户端的请求转发给后端的服务器进行处理。通过反向代理，Nginx可以实现负载均衡、缓存静态内容、提供SSL终端加密等功能，从而提高系统的稳定性和安全性。  
Nginx内置有负载均衡机制，可以将请求分发给多个后端服务器，从而提高系统的整体性能和可用性。Nginx支持基于轮询、IP哈希、权重等算法的负载均衡策略，并且支持在运行时动态添加或删除后端服务器。  
Nginx可以快速高效地提供静态文件的访问服务。它支持对静态文件的高速缓存，可通过配置实现静态文件的压缩、断点续传、目录索引等功能。  

**正向代理服务器**:正向代理服务器是位于客户端和目标服务器之间的中间服务器。它代表客户端向目标服务器发送请求，并将响应返回给客户端。正向代理服务器隐藏了客户端的真实IP地址，通过转发请求和响应来提供一些功能和优势，如隐私保护、访问控制、缓存以及加速访问等。   
由于防火墙的原因，我们并不能直接访问谷歌，那么我们可以借助 VPN 来实现，这就是一个简单的正向代理的例子。     

**反向代理服务器**：反向代理服务器是位于目标服务器和客户端之间的中间服务器。它代表目标服务器向客户端发送响应，并将请求转发给目标服务器。反向代理服务器隐藏了目标服务器的真实IP地址，通过负载均衡和缓存等技术来提供一些功能和优势，如负载均衡、安全防护、高可用性以及缓存等。  
当我们在外网访问百度的时候，其实会进行一个转发，代理到内网去，这就是所谓的反向代理，即反向代理“代理”的是服务器端，而且这一个过程对于客户端而言是透明的。  

**WLS2**:是 "Windows Subsystem for Linux" 的缩写,是 Windows 系统的 Linux 子系统, 它的主要目标是提高文件系统性能，以及添加完全的系统调用兼容性。

启用虚拟机功能: dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart；    
安装 WSL 2 之前，必须启用“虚拟化”可选功能，以管理员身份打开 PowerShell 并运行启用虚拟机功能命令。  

__搜索镜像__ :搜索mysql相关的镜像  docker search mysql;  
返回字段说明:name：镜像名称/  description：镜像描述信息/  starts：用户标星数/  official：是否为官方提供,[ok]为官方提供。  

docker search --help,查看命令参数
搜索 Stars 数超过 100 的 mysql 镜像：docker search --filter=starts=100 mysql;  

### 拉取&下载镜像
可以通过 pull 命令下载镜像, 命令如下： docker pull [image_name(镜像名称)]:[tag(进行标签,通常是镜像的版本号)]   ex:  docker pull mysql:5.7;  

### iamges命令列出镜像  docker images/  docker images ls;   
字段说明: REPOSITORY: 来自于哪个仓库；TAG: 镜像的标签信息;   
IMAGE ID: 镜像的 ID, 如果您看到两个 ID 完全相同，那么实际上，它们指向的是同一个镜像，只是标签名称不同罢了；  
CREATED: 镜像创建于什么时间；  
SIZE: 镜像的大小，优秀的镜像一般体积都比较小，小哈更倾向于轻量级的 alpine 版本镜像；  

### 使用docker inspect 命令查看镜像详细信息 包括创建者各层的数字摘要等   
docker inspect mysql:5.7;    
可以在Mounts节点查看建立的数据卷信息；
source： /home/data    宿主机文件夹地址;     
Destination:   /opt/data  容器中文件夹地址;    

**查看镜像历史**：一个镜像是由多个层（layer）组成的，那么，我们要如何知道各个层的具体内容呢？   
查看各个层的创建信息: docker history mysql:5.7, 这里的输出是经过美化,将超出的部分都删除掉了,如果想要查看具体信息可以添加 --no-trunc；  
docker history --no-trunc mysql:5.7    

**导出镜像**： 通过 docker save 命令可以导出 Docker 镜像。   docker save -o [目标文件/redis.tar]  [镜像名称/redis]:[镜像版本/latest]  
docker save -o redis.tar redis:latest;   

**导入镜像**:可以通过 docker load 命令导入镜像   
docker load -i redis.tar 或者  docker load < redis.tar    

**通过image id删除镜像**: docker rmi 镜像id;   

**清理镜像  docker image prune**  使用docker一段时间之后,系统一般都会残存一些临时的、没有被使用的镜像文件；  
参数说明： 
-a, --all: 删除所有没有用的镜像，而不仅仅是临时文件；  
-f, --force：强制删除镜像文件，无需弹出提示确认；  

**查询docker容器**: docker container ls -a  或者 docker ps -a;  

**查询镜像**: docker images -a;  注意:现有镜像再有容器,有镜像不一定有容器,有容器一定有镜像;   

**查询docker日志**: docker logs [容器id | 容器名称]   
查看最近30分钟的日志: docker logs --since 30m [容器id/容器名称]   
查看某时间段内的日志: docker logs -t --since="2021-08-18T11:46:37" --until "2021-08-18T11:47:37" CONTAINER_ID;     
使用grep过滤日志: docker logs CONTAINER_ID | grep 'error';    
把过滤error的docker日志写入文件: docker logs -t CONTAINER_ID | grep 'error' >> logs_error.txt;     
查看实时日志: docker logs -f [容器id | 容器名称];   
**docker日志参考链接**: https://blog.csdn.net/weixin_39506322/article/details/119776737     

**启动终止状态的容器**: docker container start [container ID or NAMES]/  docker start [container ID or NAMES]   

**docker ps**: 查看正在运行中的容器;   

**docker ps -a** :查看所有容器，包括运行中的、已经停止运行的容器。  

**docker ps -l**:查看最新创建的容器，注意，只列出最后创建的容器。docker ps -n=2: -n=2 指定列出最新创建的 2 个容器。  

**docker exec -it [container ID or NAMES] /bin/bash**: 进入docker容器命令;  **退出容器**: exit/ (ctrl + d);    

**docker stop [container ID or NAMES]**: 停止正在运行的容器;   
**docker kill [container ID or NAMES]**: 强制停止正在运行的容器;    

**docker container ls -a**: 查看已经停止的容器;  

**docker  restart [container ID or NAMES]** 不管容器是否启动，直接重启;   

**导出容器**:  docker export {容器id} > xxx.tar;  

**导入容器快照**: cat xxx.tar | docker import -test/xxx:v1.0     

**docker import和docker load的区别**: 两者的区别在于容器快照将会丢弃所有的历史记录和元数据信息，而镜像存储文件将保存完整记录，体积也会更大。此外从容器快照文件导入时，也可以重新指定标签等元数据。   

**删除一个已经停止运行的容器**: docker container rm [container ID or NAMES];简写模式（可省略关键字 container ）:docker rm [container ID or NAMES]

**强制删除容器**: docker rm -f 容器id;   

**docker container ls -a**: 查看所有已经创建包括停止运行的容器;  

**删除所有已经停止的容器**： docker container prune;      

**数据卷Volume**:数据卷是一个可供一个或多个容器使用的特殊目录，用于持久化数据以及共享容器间的数据，它以正常的文件或目录的形式存在于宿主机上。 另外，其生命周期独立于容器的生命周期，即当你删除容器时，数据卷并不会被删除。  

**数据卷的特性**:   
1. 数据卷可以在容器之间共享和重用；    
2. 对数据卷的修改会立刻生效；   
3. 更新数据卷不会影响镜像；    
4. 数据卷默认一直存在，即使容器被删除    

**挂载数据卷**: docker提供了3种不同的方式将数据从宿主机挂载到容器中。
①：volume (最常用的方式)，所有的 Docker 容器数据都保存在 /var/lib/docker/volumes 目录下。若容器运行时未指定数据卷， Docker 创建容器时会使用默认的匿名卷（名称为一堆很长的 ID）；  
②：bind mount（比较常用的方式）；    ③: tmpfs mount (一般不用这种方式)  

**docker volume create volume_name**:  创建名为volume_name的数据卷;
 
**docker volume ls**: 查看所有的数据卷;    

**docker volume inspect volume_name**: 查看指定volume_name数据卷的信息;    

**运行容器时挂载数据卷**: docker run -d -it --name=test-nginx -p 8011:80 -v test-vol:/usr/share/nginx/html nginx:1.13.12    
参数说明:   
-d : 后台运行容器；   
--name=test-nginx : 指定容器名为 test-nginx;   
-p 8011:80 : 将容器的 80 端口挂载到宿主机的 8011 端口；    
-v test-vol:/usr/share/nginx/html : 将 test-vol 数据卷挂载到容器中的 /usr/share/nginx/html 目录上；   

**--mount**:  docker run -d -it --name=test-nginx -p 8011:80 --mount source=test-vol,target=/usr/share/nginx/html nginx:1.13.12    
参数说明: --mount source=test-vol,target=/usr/share/nginx/html : 将 test-vol 数据卷挂载到容器中的 /usr/share/nginx/html 目录上；   

**-v 和 --mount有什么区别**: 使用 -v 挂载时，如果宿主机上没有指定文件不会报错，会自动创建指定文件；当使用 --mount时，如果宿主机中没有这个文件会报错找不到指定文件，不会自动创建指定文件。     

**docker volume rm test-vol** : 删除数据卷。   

**数据卷容器**：  是Docker中管理数据卷的一种高级用法，它允许用户创建一个专门用于数据存储的容器，并将其数据卷挂载到其他容器中。这种方式使得数据可以跨容器共享，同时保持数据的持久性和可移植性。   

**docker create -v /data --name my-volume-container busybox**  创建了一个名为 my-volume-container 的数据卷容器，并将 /data 目录设置为数据卷

**挂载数据卷容器到其他容器**： 
docker run -d --name my-app1 --volumes-from my-volume-container busybox   
docker run -d --name my-app2 --volumes-from my-volume-container busybox    
使用 --volumes-from 选项，my-app1 和 my-app2 容器都将能访问 my-volume-container 中的数据    

**Dockerfile** :  是一个被用来构建 Docker 镜像的文本文件，该文件中包含了一行行的指令（Instruction），这些指令对应着修改、安装、构建、操作的命令，每一行指令构建一层（layer），层层累积，于是有了一个完整的镜像。    

**dockerfile制作说明**  制作镜像必须要先声明一个基础镜像，基于基础镜像，才能在上层做定制化操作;  
通过 FROM指令可以指定基础镜像，在 Dockerfile 中，FROM 是必备指令，且必须是第一条指令。  

"""
FROM nginx   
RUN echo \'<h1>Hello, Nginx by Docker!</h1>' > /usr/share/nginx/html/index.html   
""" 
scratch:代表一个空白镜像;      from scratch 以scratch为基础镜像,表示不以任何镜像为基础  

**FROM指令**可以指定基础镜像，在 Dockerfile 中，FROM 是必备指令，且必须是第一条指令  

**RUN 指令:**用于执行终端操作的 shell 命令，另外，RUN 指令也是编写 Dockerfile 最常用的指令之一。它支持的格式有如下两种：  
RUN <命令>; RUN ["可执行文件", "参数1", "参数2"]  
RUN ["./test.php", "dev", "offline"] 等价于 RUN ./test.php dev offline   
________________________________________________________________________
**dockerfile**    
\# 基础镜像    
FROM python:3.9-slim    
\# 维护者信息    
LABEL maintainer="John Doe <john.doe@example.com>"    
\# 设置环境变量    
ENV PORT=8080    
\# 设置工作目录    
WORKDIR /app    
\# 复制应用代码到镜像中    
COPY . /app    
\# 安装依赖    
RUN pip install -r requirements.txt    
\# 声明端口    
EXPOSE 8080    
\# 容器启动时运行的命令    
CMD ["python", "app.py"]    
________________________________________________________________________
**构建镜像** docker build -t my-python-app:latest .;    
参数说明: 
-t 参数指定镜像的名称和标签（如 my-python-app:latest）。  
\. 表示当前目录为构建上下文。   
构建镜像完成后,使用docker images命令查看镜像是否构建成功;    
 
**运行容器**: docker run -d -p 8080:8080 --name my-python-app-container my-python-app;   
-d 表示后台运行。     
-p 8080:8080 将容器的 8080 端口映射到宿主机的 8080 端口。     
--name 指定容器的名称。     
my-python-app 是镜像名称。     

**docker build 的其他用法**  
**除了通过 Dockerfile 来构建镜像外，还可以直接通过 URL 构建**  
docker build -t hello-world https://github.com/docker-library/hello-world.git#master:amd64/hello-world   

**通过 tar 压缩包构建镜像** 
docker build http://server/context.tar.gz  
如果给定的 URL 是个 tar 压缩包，那么 Docker 会自动下载这个压缩包，并自动解压，以其作为上下文开始构建。

**Dockerfile 制作镜像**
****
****
****
****
****
****
****
****
****
****
****
****
****
****
****
****