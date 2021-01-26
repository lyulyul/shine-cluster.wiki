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


# 安装GPU驱动
```bash
sudo apt update
sudo apt upgrade
sudo ubuntu-drivers autoinstall
sudo reboot

# check https://www.anaconda.com/products/individual
wget https://repo.anaconda.com/archive/Anaconda3-2020.11-Linux-x86_64.sh
chmod +x Anaconda3-2020.11-Linux-x86_64.sh
./Anaconda3-2020.11-Linux-x86_64.sh
# 设置安装路径为 /opt/anaconda3
source /opt/anaconda3/bin/activate
```

测试GPU
```
conda create --yes -n tf python=3.7
conda activate tf
conda install --yes -c anaconda tensorflow-gpu
```




显示pci总线设备（显卡）信息
```bash
lspci | grep -i nvidia
```


添加用户
```bash
sudo adduser qiqig
sudo usermod -aG sudo qiqig
```


软RAID
- 设置 raid10

文件服务（同步）
- scp命令
- NFS
- FTP
- [syncthing](https://syncthing.net/)

虚拟机/沙盒
- docker ce
- nvidia-docker2 （在docker中使用显卡的插件）

内网穿透服务
- Double SSH
- frp 反向代理

远程编码
- VSCode
- PyCharm

