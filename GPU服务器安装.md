因为服务器可能要重装，所以在此记录一下安装后配置环境的命令。命令不需要完全自动化，所以本文不是一个`.sh`脚本。

设置root密码
```bash
sudo -i
passwd
```

修改hostname

禁止GUI
```bash
sudo vim /etc/apt/preferences.d/block-gui
```
输入以下内容
```
Explanation: disallow gnome packages, which mainly are GUI ones.
Package: gnome*
Pin: release *
Pin-Priority: -1
```
ref: https://askubuntu.com/a/76075/703866

# 检查启动模式
```bash
$ sudo systemctl get-default
graphical.target
$ sudo systemctl isolate multi-user.target #立即运行multi-user.target，禁用其他target
$ sudo systemctl set-default multi-user.target #开机启动至multi-user.target
# 确保开机进入CLI
$ sudo reboot
$ sudo systemctl get-default
multi-user.target
```

# 安装软件
```
sudo update-grub
sudo apt update
sudo apt upgrade
sudo apt install htop

# 安装GPU驱动
sudo ubuntu-drivers autoinstall
sudo reboot

# check https://www.anaconda.com/products/individual
wget https://repo.anaconda.com/archive/Anaconda3-2020.11-Linux-x86_64.sh
chmod +x Anaconda3-2020.11-Linux-x86_64.sh
./Anaconda3-2020.11-Linux-x86_64.sh
# 设置安装路径为 /opt/anaconda3
source /opt/anaconda3/bin/activate
```

测试GPU（tensorflow）
```
conda create --yes -n tf python=3.7
conda activate tf
conda install --yes -c anaconda tensorflow-gpu
```

把以下代码保存为tf-GPU-test.py
```python
import tensorflow as tf

print(f'tensorflow version is {tf.__version__}.')
print()

print("Number of physical GPUs: ", len(tf.config.experimental.list_physical_devices('GPU')))
print('If the number is different than expected, check tensorflow log if it has something like "Ignoring visible gpu device. The minimum required count is ..."')

tf.debugging.set_log_device_placement(True)
devices = tf.config.list_logical_devices('GPU')
print("Number of logical GPUs: ", len(devices))

for device in devices:
	with tf.device(device.name):
		print()
		print(f'Testing {device.name}')
		a = tf.constant([[1.0, 2.0, 3.0], [4.0, 5.0, 6.0]])
		b = tf.constant([[1.0, 2.0], [3.0, 4.0], [5.0, 6.0]])

		c = tf.matmul(a, b)
		print(c)
```
```bash
TF_CPP_MIN_LOG_LEVEL=2 python tf-GPU-test.py
# or
export TF_CPP_MIN_LOG_LEVEL=2
python tf-GPU-test.py
```
注：`TF_CPP_MIN_LOG_LEVEL=2 python tf-GPU-test.py`为simple command，按照[The Open Group Base Specifications Issue 7, 2018 edition](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/V3_chap02.html#tag_18_09_01) “It is unspecified:... Whether or not the variables gain the export attribute during the execution of the function”。但是按照[Bash Reference Manual](https://www.gnu.org/software/bash/manual/bash.html#Environment) “The environment for any simple command or function may be augmented temporarily by prefixing it with parameter assignments, as described in Shell Parameters. These assignment statements affect only the environment seen by that command.” 所以把TF_CPP_MIN_LOG_LEVEL和python写在同一行就不用加export。




显示pci总线设备（显卡）信息
```bash
lspci | grep -i nvidia
```

NVIDIA显卡信息管理接口
[nvidia-smi](https://developer.download.nvidia.com/compute/DCGM/docs/nvidia-smi-367.38.pdf)

添加用户
```bash
sudo adduser qiqig
sudo usermod -aG sudo qiqig
sudo passwd qiqig
su qiqig
```

查看用户所在组
```bash
groups # 查看当前用户所在的用户组
groups username # 查看username所在的用户组
```

软RAID
- 设置 raid10

SSH工具：
- putty https://www.putty.org/
- FinalShell https://www.hostbuf.com/

文件服务（同步）
- scp命令
- NFS
- FTP
- [syncthing](https://syncthing.net/)
- 使用FianlShell工具附带的文件传输功能

虚拟机/沙盒
- docker ce
- nvidia-docker2 （在docker中使用显卡的插件）

内网穿透服务
- Double SSH
- frp 反向代理 https://github.com/fatedier/frp

运行环境搭建与远程编码
- Conda 安装
```bash

sudo apt update --yes
sudo apt upgrade --yes

wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh -O ~/miniconda.sh
bash ~/miniconda.sh -b -p ~/miniconda 
rm ~/miniconda.sh

export PATH=~/miniconda/bin:$PATH
```
- Conda 常用命令
```bash
conda list
conda env list or conda info -e
conda create -n your_env_name(虚拟环境名称) python=X.X(如3.7)
source activate your_env_name 
conda install -n your_env_name [package]
conda remove -n your_env_name --all
conda remove --name your_env_name  package_name
```
- 配置深度学习环境
```bash
# 需要注意 python, torch/torchvision, tensorflow, cuda 等版本依赖关系
conda install pytorch torchvision tensorflow-gpu cudatoolkit -c pytorch
```
远程编码
- VSCode https://code.visualstudio.com/docs/remote/ssh
- PyCharm https://www.jetbrains.com/help/pycharm/creating-a-remote-server-configuration.html#config

