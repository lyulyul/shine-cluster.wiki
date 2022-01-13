## About LDAP
https://wiki.debian.org/LDAP/NSS
 
## 配置 LDAP Server
我们使用Synology NAS作为LDAP的服务提供者。

首先，在 Synology NAS 中找到`Package Center`，然后搜索 `LDAP Server`并点击安装。

安装完成后，打开 LDAP Server 的设置界面，启用 LDAP Server选择, 输入 FQDN & Password，最后应用设置即可。

详细操作可参考 [Synology LDAP Server Settings](https://kb.synology.com/en-br/DSM/help/DirectoryServer/ldap_server?version=6)。

这里我们会获取到认证信息，其中包括了 Base DN 和 Bind DN。该信息配置客户端时需要提供。

## 配置 LDAP Client
请注意，目前我们的计算节点的操作系统均为 Ubuntu 20.04.
输入以下命令，以获取最新的 OpenLDAP Client 软件，安装时，终端提供交互界面以进行初始配置。
```bash
sudo apt-get update
sudo apt -y install libnss-ldapd libpam-ldapd ldap-utils nslcd 
```
**Note**: libnss-ldap 与 [libnss-ldapd](https://arthurdejong.org/nss-pam-ldapd/)是不同的包，我们使用的是后者。

安装完成后，我们需要修改以下文件：
```bash
/etc/nsswitch.conf 

/etc/pam.d/common-password
/etc/pam.d/common-session
/etc/nslcd.conf
```
5. Update conf. & restart service
- sudo service nscd restart (TODO: update)
- sudo service nslcd restart (TODO: update)
6. CMD [`ldapsearch`](http://manpages.ubuntu.com/manpages/focal/en/man1/ldapsearch.1.html) 
