整体思路  
在一台能联网的机器上，编写 Dockerfile，将项目代码和依赖打入镜像。

构建成功后，使用 docker save 将镜像保存为 tar 文件。

将 tar 文件通过 U 盘、内网传输等方式复制到目标服务器。

在目标服务器上使用 docker load 加载镜像。

运行容器。

这种方式可以充分利用在线环境的便利，自动下载基础镜像和 pip 包，无需在离线环境处理复杂的依赖  


详细步骤与命令  
1. 准备项目文件（在联网机器上）  
假设你的项目结构如下：  
text  
my-python-app/  
├── app.py    
├── requirements.txt    
└── Dockerfile    
requirements.txt 示例：    

text    
flask==2.3.2    
redis==4.5.5    
Dockerfile 示例（简单单阶段构建）：    

dockerfile    
FROM python:3.11-slim    
WORKDIR /app    
COPY requirements.txt .    
RUN pip install --no-cache-dir -r requirements.txt    
COPY . .    
CMD ["python", "app.py"]    

2. 构建 Docker 镜像（联网）    
bash    
cd my-python-app    
docker build -t my-python-app:latest .    
-t my-python-app:latest：给镜像打上标签，方便后续引用。    

构建过程中，会从 Docker Hub 拉取 python:3.11-slim 基础镜像，并在线执行 pip install 下载依赖。    

3. 导出镜像为 tar 文件    
bash    
docker save -o my-python-app.tar my-python-app:latest    
docker save：将一个或多个镜像打包成一个归档文件。    

-o my-python-app.tar：指定输出文件。    

该 tar 文件包含了镜像的所有层、元数据等，通常体积较大（可能数百 MB）。    

4. 将 tar 文件传输到目标服务器    
可以通过 scp、U 盘、内网共享等方式，例如：    

bash    
scp my-python-app.tar user@target-server:/path/to/destination/    

5. 在目标服务器上加载镜像    
目标服务器已安装 Docker 但无法联网，执行：    

bash    
docker load -i my-python-app.tar    
docker load：从归档文件中恢复镜像，使其在本地 Docker 环境可用。    

加载完成后，用 docker images 可看到 my-python-app:latest。    

6. 运行容器    
bash    
docker run -d --name my-app -p 5000:5000 my-python-app:latest    
至此，你的 Python 应用已在离线服务器上以 Docker 容器形式运行。    