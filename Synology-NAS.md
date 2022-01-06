把用户系统维护的文件放在Storage Pool 2 -> Volume 5 (Files)。

若把文件从Windows传到Synology，在资源管理器输入\\bespin\Files，然后输入你在Synology的账号密码。

传大文件（几百MB）可能不稳定。

## Virtual Machines

Synology Virtual Machine似乎跟VMWare不一样，Synology Virtual Machine不可以用本地的方式读取Synology的文件夹，它必须用NAS、SAMBA等方式远程读取。