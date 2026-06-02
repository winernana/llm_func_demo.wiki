Hermes安装教程
日期：2026-05-14 17:38浏览：415回复：2412036-05-18 失效最近编辑时间：2026-05-18 09:20
Hermes 安装教程
Hermes 是一款强大的 AI Agent 框架，具备以下核心优势：

自动生成 Skill：可根据自然语言描述自动创建和执行 Skill，大幅提升开发效率
多模型支持：灵活接入多种大语言模型，满足不同场景需求
插件生态：丰富的插件系统，易于扩展功能
跨平台：支持 Windows、Linux 等多平台运行
1. 安装依赖软件
在安装 Hermes 之前，请确保系统中已安装以下依赖：

Python 3.13+
下载地址：https://mirrors.huaweicloud.com/python/3.13.13/python-3.13.13.exe
安装时请勾选 "Add Python to PATH"
验证安装：python --version
NodeJS (24+) / NPM
下载地址：https://mirrors.huaweicloud.com/nodejs/latest-v24.x/node-v24.15.0-x64.msi
建议安装最新的 LTS 或 Current 版本
验证安装：node --version 和 npm --version
Git
下载地址：https://mirrors.huaweicloud.com/git-for-windows/v2.54.0.windows.1/Git-2.54.0-64-bit.exe
安装时使用默认选项即可
验证安装：git --version
配置镜像源（可选，国内用户推荐）
配置 pip 镜像源以加速 Python 包下载：

pip config --user set global.index https://mirrors.huaweicloud.com/repository/pypi
pip config --user set global.index-url https://mirrors.huaweicloud.com/repository/pypi/simple
pip config --user set global.trusted-host mirrors.huaweicloud.com
配置 npm 镜像源以加速 NPM 包下载：

npm config set registry https://mirrors.huaweicloud.com/repository/npm/
npm cache clean -f
2. 安装 Hermes
根据操作系统选择对应的安装命令：

Windows
以 管理员身份 打开 PowerShell，执行：

irm https://res1.hermesagent.org.cn/install.ps1 | iex
Linux
执行：

curl -fsSL https://res1.hermesagent.org.cn/install.sh | bash
安装脚本会自动完成 Hermes 的下载与配置。

3. 启动对话
安装完成后，在终端中直接运行以下命令即可进入 Hermes 对话界面：

hermes
首次启动时会进行必要的初始化配置，之后即可开始使用。

4. 获取更多信息
欢迎访问 Hermes 社区获取更多帮助、文档与交流：

社区官网：https://hermesagent.org.cn/
你可以在社区中找到：使用指南、API 文档、插件生态、常见问题解答等