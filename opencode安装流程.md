tar -xzf opencode-linux-x64.tar.gz && chmod +x opencode && sudo mv opencode /usr/local/bin/ && opencode --version    
https://github.com/opencode-ai/opencode/releases  / https://github.com/anomalyco/opencode/releases  下载对应的安装包 opencode-linux-x64.tar.gz  
  
```
# 删除历史残留信息
**rm -f /usr/local/bin/opencode**   
**rm -rf ~/.opencode ~/.config/opencode ~/.local/share/opencode** 
解压安装
tar -xzf opencode-linux-arm64.tar.gz
chmod +x opencode
sudo mv opencode /usr/local/bin/opencode


配置模型,配置文件,全局配置~/.config/opencode/opencode.json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "ds_loacl": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "ds_loacl",
      "options": {
        "baseURL": "http://10.246.136.36:8006/v1",
        "apiKey": "Finance36@szdsv4"
      },
      "models": {
        // 这里必须是服务端 /v1/models 返回的真实 id
        "DeepSeek-V4-Flash-w8a8-mtp": {
          "name": "DeepSeek-V4-Flash-w8a8-mtp",
          "limit": { "context": 70000, "output": 30000 },
          "tool_call": true
        }
      }
    },
    "qw_loacl": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "qw_loacl",
      "options": {
        "baseURL": "http://10.246.136.42:8010/v1",
        "apiKey": "Finance42@szqwen3635"
      },
      "models": {
        // 同样，替换为 Qwen 服务返回的真实 id
        "Qwen3.6-35B-A3B": {
          "name": "Qwen3.6-35B-A3B",
          "limit": { "context": 80000, "output": 50000 },
          "tool_call": true
        }
      }
    }
  },
  // 可选：设置默认模型
  "model": "ds_loacl/DeepSeek-V4-Flash-w8a8-mtp"
}
```
windows版本安装包: https://opencode.ai/download
   

opencode基于安装包在linux服务器上安装:  
方式一：下载预编译二进制文件（最适合服务器环境）
这是最符合“基于安装包”且适合无图形界面服务器的方案。您可以直接下载官方编译好的二进制文件进行部署。
获取安装包：前往 OpenCode 的 GitHub Releases 页面（https://github.com/anomalyco/opencode/releases）下载对应架构的 Linux 二进制文件。
部署与赋权：将下载的文件移动到系统环境变量目录中，并赋予执行权限：   
sudo mv opencode /usr/local/bin/   
sudo chmod +x /usr/local/bin/opencode  
运行 opencode --version 确认是否安装成功 

手动下载二进制包
这是最通用的方法，不依赖特定的包管理器，但需要手动操作路径。

下载：从Node.js官网获取适用于Linux的二进制文件（.tar.xz格式），例如：

bash
wget https://nodejs.org/dist/v22.15.0/node-v22.15.0-linux-x64.tar.xz    注意可选择高版本
解压：

bash
tar -xf node-v22.15.0-linux-x64.tar.xz
设置环境变量：将解压后bin目录下的node和npm链接到系统路径（如/usr/local/bin），以便在任意位置执行：
bash
sudo ln -s /path/to/your/node-v18.20.8-linux-x64/bin/node /usr/local/bin/node
sudo ln -s /path/to/your/node-v18.20.8-linux-x64/bin/npm /usr/local/bin/npm
✅ 验证安装
无论用哪种方法，安装完成后，都可以通过以下命令验证是否成功：

bash
node -v
npm -v
如果输出了版本号，就代表安装成功了。
"""
方法一：重新下载正确版本（推荐）
bash
# 1. 删除之前错误版本
rm -rf /data/node-v22.15.0-linux-x64
rm -f /data/node-v22.15.0-linux-x64.tar.xz

# 2. 下载 ARM64 版本
cd /data
wget https://nodejs.org/dist/v22.15.0/node-v22.15.0-linux-arm64.tar.xz

# 3. 解压
tar -xf node-v22.15.0-linux-arm64.tar.xz -C /data/

# 4. 删除旧软链接并重建
sudo rm -f /usr/local/bin/node /usr/local/bin/npm
sudo ln -s /data/node-v22.15.0-linux-arm64/bin/node /usr/local/bin/node
sudo ln -s /data/node-v22.15.0-linux-arm64/bin/npm /usr/local/bin/npm

# 5. 验证
node -v
npm -v
"""
nodejs安装完后,通过npm安装opencode:
# 尝试腾讯云镜像
npm i -g opencode-ai@latest --registry=https://mirrors.cloud.tencent.com/npm/

# 或华为云镜像
npm i -g opencode-ai@latest --registry=https://mirrors.huaweicloud.com/repository/npm/

安装完成后检测
"""
# 查看帮助
opencode --help
# 启动交互式会话
opencode
# 查看当前配置
opencode config
"""
opencode --version
-bash: opencode: command not found---{这个错误说明虽然 npm 显示安装成功，但 opencode 命令没有添加到系统的 PATH 环境变量中。这在用 -g 全局安装时偶尔会发生。}
