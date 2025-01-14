https://yeasy.gitbook.io/docker_practice/image/list  <br>
docker底层技术支持:：Namespaces（做隔离）、CGroups（做资源限制）、UnionFS（镜像和容器的分层） the-underlying-technology Docker 底层架构分析 <br>
docker容器拥有自己的root文件系统,自己的网络配置、自己的进程空间、甚至自己的用户ID空间。容器内的进程是运行在一个隔离的环境里，使用起来，就好像是在一个独立于宿主的系统下操作一样。这种特性使得容器封装的应用比直接在宿主运行更加安全。<br>

直接前往[官方文档](https://docs.docker.com/install/)选择合适的平台安装即可，比如我们这里想要在centos系统上安装 Docker，这前往地址https://docs.docker.com/install/linux/docker-ce/centos/根据提示安装即可。<br>

**编写Dockerfile文件，编写指令**：如，使用FROM指令指定基础镜像，COPY指令复制文件，RUN指令指定要运行的命令，ENV设置环境变量，EXPOSE指定容器要暴露的端口，WORKDIR设置当前工作目录，CMD容器启动时运行命令，等等指令构建镜像。  

### 安装docker
确定操作系统内核版本（CentOS 7要求64位，内核版本3.10+；CentOS 6要求64位，内核版本2.6+）：**uname -r**;   

更新系统底层的库文件（建议一定要执行，否则在使用Docker时可能会出现莫名其妙的问题）: **yum update**;  

移除可能存在的旧的Docker版本：**yum list installed | grep docker    
yum erase -y docker docker-common docker-engine**

通过yum工具包添加yum源：**yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo**

在CentOS下使用yum安装Docker-ce并启动：**yum -y install docker-ce    

systemctl start docker**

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
docker container run -d -p 80:80 --rm --name mynginx --volume /root/docker/nginx/html:/usr/share/nginx/html nginx
