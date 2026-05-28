https://zhuanlan.zhihu.com/p/2018241513830773424  

一、迁移前的准备工作
1.1 备份现有虚拟环境
在卸载Anaconda前，先备份你创建的所有虚拟环境（建议选择直接文件夹迁移）：
找到Anaconda安装目录（通常为C:\Users\你的用户名\anaconda3）
将envs目录复制到安全位置，例如：
从 C:\Users\你的用户名\anaconda3\envs\*
复制到 D:\backup\anaconda_envs\
或者使用命令行备份环境配置：（这种方案只能备份你当前的进入的虚拟环境，可能保存不全）
# 导出当前激活的环境配置
conda env export > environment.yml

# 列出所有环境
conda env list

二、卸载Anaconda
2.1 通过控制面板卸载
打开"控制面板" → "程序" → "程序和功能"
找到Anaconda并右键选择"卸载"
按照向导完成卸载过程
2.2 清理残留文件
卸载后，手动删除以下目录（如果存在）：
C:\Users\你的用户名\anaconda3
C:\ProgramData\Anaconda3
检查环境变量中是否还有Anaconda相关路径
三、安装Miniforge（附件里也有~但未必是最新的）
3.1 下载安装包
访问Miniforge官方发布页：
GitHub Releases: https://github.com/conda-forge/miniforge/releases
清华大学镜像站: https://mirrors.tuna.tsinghua.edu.cn/github-release/conda-forge/miniforge/
选择适用于Windows的版本：
Miniforge3-Windows-x86_64.exe（最新版本）
3.2 安装步骤
双击下载的.exe文件
按照安装向导操作
重要：勾选"Add Miniforge3 to my PATH environment variable"
选择安装目录（建议使用默认路径或磁盘空间充足的路径）
完成安装
四、环境变量配置
如果安装时未自动配置环境变量，需要手动添加：
按Win + S搜索"编辑系统环境变量"
点击"环境变量"
在"用户变量"或"系统变量"中找到Path条目
点击"编辑"，然后"新建"，添加以下路径（根据实际安装目录调整）：
 
C:\Users\你的用户名\miniforge3
C:\Users\你的用户名\miniforge3\Scripts
C:\Users\你的用户名\miniforge3\Library\bin
五、验证安装
打开命令提示符可以win键+R 然后输入CMD，就可以打开命令提示符了~

打开命令提示符（CMD）或PowerShell，执行以下命令验证：
 
# 检查conda版本
conda --version
# 预期输出：conda 25.x.x 或更高版本

# 检查mamba版本
mamba --version
# 预期输出：mamba x.x.x

# 查看conda信息
conda info

六、配置国内镜像源
为了提高下载速度，建议配置国内镜像源：
6.1 配置北大镜像源




conda config --set show_channel_urls yes
在C:\Users\个人账户名，拉到下面找到.condarc文件，用记事本打开后，删除里面内容并写入以下内容即可换成北大源：

注意：这段文字内的域账号和域密码请修改成自己的！！

channels:
  - http://mirrors.pku.edu.cn/anaconda/pkgs/main
  - http://mirrors.pku.edu.cn/anaconda/pkgs/r
  - http://mirrors.pku.edu.cn/anaconda/pkgs/msys2

show_channel_urls: true

custom_channels:
  conda-forge: http://mirrors.pku.edu.cn/anaconda/cloud
  msys2: http://mirrors.pku.edu.cn/anaconda/cloud
  bioconda: http://mirrors.pku.edu.cn/anaconda/cloud
  menpo: http://mirrors.pku.edu.cn/anaconda/cloud
  pytorch: http://mirrors.pku.edu.cn/anaconda/cloud
  pytorch-lts: http://mirrors.pku.edu.cn/anaconda/cloud
  simpleitk: http://mirrors.pku.edu.cn/anaconda/cloud

proxy_servers:
  http: http://域账号:域密码@proxy.huawei.com:8080
  https: http://域账号:域密码@proxy.huawei.com:8080

ssl_verify: false

allow_other_channels: true
修改完成后，在 Anaconda Prompt 里运行 conda clean -i 清除索引缓存。

7.1 创建新环境
 你可以给自己的虚拟环境起名字，我一般会起名为Python的版本，比如PY3.11,PY3.12
# 使用conda创建环境（传统方式）
conda create -n my_env python=3.10

# 使用mamba创建环境（推荐，速度更快）
mamba create -n my_env python=3.12
7.2 激活/退出环境
# 激活环境
conda activate my_env
# 或使用mamba（在CMD中可用）
mamba activate my_env

# 退出当前环境
conda deactivate
# 或
mamba deactivate
7.3 查看所有环境
 
conda env list
# 或
mamba info --envs
 
 
 
 
7.4 删除环境
 
mamba remove -n my_env --all
# 或
conda remove -n my_env --all
 
 
八、包管理
8.1 安装包
 
# 使用conda安装
conda install numpy pandas

# 使用mamba安装（推荐，速度更快）
mamba install numpy pandas tensorflow

# 指定版本安装
mamba install tensorflow=2.15
 
 
8.2 更新包
 
# 更新单个包
mamba update numpy

# 更新所有包
mamba update --all

九、导入历史环境
如果你之前备份了Anaconda的环境，可以将其导入到Miniforge：
找到Miniforge的envs目录（通常为C:\Users\你的用户名\miniforge3\envs）
将之前备份的Anaconda环境文件夹复制到此目录
在命令行中执行conda env list查看是否成功导入
或者使用环境配置文件导入：
 
# 从之前导出的environment.yml文件创建环境
conda env create -f environment.yml
 
 
十、常见问题解决
10.1 Conda命令失效
 
# 重新初始化conda
conda init cmd.exe  # 适用于Windows命令提示符
conda init powershell  # 适用于PowerShell
 
 
10.2 关闭base环境自动激活
 
conda config --set auto_activate_base false
 
 
10.3 PowerShell中mamba激活问题
在PowerShell中，建议使用conda activate而不是mamba activate。
10.4 查看conda配置
conda config --show

10.5 常见问题：
critical libmamba Shell not initialized

'mamba' is running as a subprocess and can't modify the parent shell.
Thus you must initialize your shell before using activate and deactivate.


To automatically initialize all future (cmd.exe) shells, run:
    $ mamba shell init --shell cmd.exe --root-prefix=~/.local/share/mamba
If your shell was already initialized, reinitialize your shell with:
    $ mamba shell reinit --shell cmd.exe
Otherwise, this may be an issue. In the meantime you can run commands. See:
    $ mamba run --help

Supported shells are {bash, zsh, csh, posix, xonsh, cmd.exe, powershell, fish, nu}.

运行mamba activate XXX的时候提示报错，这个时候

这个错误是因为 mamba 没有正确初始化你的命令行环境，导致它无法修改当前 shell 的环境变量（包括激活虚拟环境所需的操作）。
问题分析
当你在 Windows cmd 中运行 mamba activate时，mamba 需要能够修改当前 shell 的环境变量来激活环境。但由于 shell 没有初始化，mamba 无法这样做。
解决方案（三选一）
方案1：永久解决（推荐）
按照错误提示初始化你的 shell：
 
mamba shell init --shell cmd.exe --root-prefix=~/.local/share/mamba
 
然后完全关闭并重新打开 cmd，之后就可以正常使用 mamba activate了。
方案2：临时解决
如果你想立即工作，可以使用 mamba run命令：
 
mamba run -n PY3.12 python your_script.py
 
或者
 
mamba run -n PY3.12 cmd.exe
 
这会启动一个新的命令窗口并在其中激活 PY3.12 环境。
方案3：如果之前已经初始化过
如果之前已经初始化过了，可能需要重新初始化：
 
mamba shell reinit --shell cmd.exe
 
然后重启 cmd。
