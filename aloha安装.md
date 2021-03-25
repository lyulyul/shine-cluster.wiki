请先安装[公共配置](https://github.com/gqqnbig/mpi-servers/blob/master/setup.sh)

# 安装Apache Subversion

```bash
sudo apt-get install -y subversion
sudo apt-get install libapache2-mod-svn
```

https://www.atlantic.net/vps-hosting/how-to-install-apache-subversion-on-ubuntu-18-04/

```bash
sudo ln -s ~/mpi-servers/svn-git.conf /etc/apache2/sites-available/svn-git.conf
```

https://dev.to/mohammadaltaleb/serving-a-git-repository-over-http-35ff

https://linuxhint.com/git_server_http_ubuntu/

```bash
sudo ln -s ~/mpi-servers/aloha-index.html /var/www/html/index.html
sudo chown www-data:www-data /var/www/html/index.html
```
