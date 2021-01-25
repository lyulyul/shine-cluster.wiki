因为服务器可能要重装，所以在此记录一下安装后配置环境的命令。命令不需要完全自动化，所以本文不是一个`.sh`脚本。

设置root密码
```bash
sudo -i
passwd
```

显示pci总线设备信息
```bash
lspci | grep -i nvidia
```


安装GPU驱动
```bash
sudo apt update
sudo apt upgrade
sudo ubuntu-drivers autoinstall # 自动安装的驱动是最新的460版本，后改为，改成450
```

文件服务（同步）
- scp命令
- NFS
- FTP
- [syncthing](https://syncthing.net/)

虚拟机/沙盒
- docker ce && nvidia-docker2

内网穿透服务
- Double SSH
- frp 反向代理

远程编码
- VSCode
- PyCharm

