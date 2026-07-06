tar -xzf opencode-linux-x64.tar.gz && chmod +x opencode && sudo mv opencode /usr/local/bin/ && opencode --version    
https://github.com/opencode-ai/opencode/releases  下载对应的安装包 opencode-linux-x64.tar.gz   

opencode基于安装包在linux服务器上安装:  
方式一：下载预编译二进制文件（最适合服务器环境）
这是最符合“基于安装包”且适合无图形界面服务器的方案。您可以直接下载官方编译好的二进制文件进行部署。
获取安装包：前往 OpenCode 的 GitHub Releases 页面（https://github.com/anomalyco/opencode/releases）下载对应架构的 Linux 二进制文件。
部署与赋权：将下载的文件移动到系统环境变量目录中，并赋予执行权限：   
sudo mv opencode /usr/local/bin/   
sudo chmod +x /usr/local/bin/opencode  
运行 opencode --version 确认是否安装成功 


