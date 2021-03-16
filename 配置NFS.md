基本上按照 https://www.digitalocean.com/community/tutorials/how-to-set-up-an-nfs-mount-on-ubuntu-20-04

```
sudo apt install -y nfs-common
sudo mkdir /home/shared
echo "aha.ipm.edu.mo:/home/shared /home/shared nfs auto,nofail,noatime,nolock,intr,tcp,actimeo=1800 0 0" | sudo tee -a /etc/fstab
```

修复uid、gid（ID mapping）

https://unix.stackexchange.com/a/464950/77141

但是要求aha和eureka上的账户名相同。


https://www.freeipa.org/page/Main_Page

run `sudo visudo`, add the following
```
# admin on aha will use ssh to access this node and create user
# NOPASSWD makes this process automatable
%sudo ALL=(ALL) NOPASSWD: /usr/sbin/adduser
```

https://toroid.org/sudoers-syntax


```
sudo mkdir /home/shared
sudo chmod 755 /home/shared
```