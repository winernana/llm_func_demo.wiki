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

**WLS2**:是 "Windows Subsystem for Linux" 的缩写,是 Windows 系统的 Linux 子系统, 它的主要目标是提高文件系统性能，以及添加完全的系统调用兼容性。

启用虚拟机功能: dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart；    
安装 WSL 2 之前，必须启用“虚拟化”可选功能，以管理员身份打开 PowerShell 并运行启用虚拟机功能命令。  

__搜索镜像__ :搜索mysql相关的镜像  docker search mysql;  
返回字段说明:name-镜像名称/  description-镜像描述信息/  starts-用户标星数/  official-是否为官方提供,[ok]为官方提供。  

docker search --help,查看命令参数
搜索 Stars 数超过 100 的 mysql 镜像：docker search --filter=starts=100 mysql;  

### 拉取&下载镜像
可以通过 pull 命令下载镜像, 命令如下： docker pull [image_name(镜像名称)]:[tag(进行标签,通常是镜像的版本号)]   ex:  docker pull mysql:5.7;  

### iamges命令列出镜像  docker images/  docker images ls;  
字段说明: REPOSITORY: 来自于哪个仓库；TAG: 镜像的标签信息; IMAGE ID: 镜像的 ID, 如果您看到两个 ID 完全相同，那么实际上，它们指向的是同一个镜像，只是标签名称不同罢了；CREATED: 镜像创建于什么时间；SIZE: 镜像的大小，优秀的镜像一般体积都比较小，小哈更倾向于轻量级的 alpine 版本镜像；

### 使用 inspect 命令查看镜像详细信息 包括创建者各层的数字摘要等  
docker inspect mysql:5.7;  

一个镜像是由多个层（layer）组成的，那么，我们要如何知道各个层的具体内容呢？   
docker history mysql:5.7,这里的输出是经过美化,将超出的部分都删除掉了,
如果想要查看具体信息可以添加 --

