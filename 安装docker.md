https://docs.docker.com/engine/install/ubuntu/


安装最新版就好
```
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io
```

运行`sudo docker run hello-world`验证

## 准备rootless docker

https://docs.docker.com/engine/security/rootless/

```
sudo apt-get install -y dbus-user-session
sudo systemctl disable --now docker.service docker.socket
```

## cgroup and GPU
add `systemd.unified_cgroup_hierarchy=1`
sudo update-grub

运行`docker info | grep Cgroup`  Cgroup Version应该是2。




## 测试

从aha登陆，用sit或srun进入计算节点。



### 第一次运行
```bash
loginctl enable-linger $USER
dockerd-rootless-setuptool.sh install
```

`dockerd-rootless-setuptool.sh install`运行成功的话会输出两句`export PATH=???`和`export DOCKER_HOST=???`的话，记住这两句话，后面要用。

### 每次运行
```bash
loginctl enable-linger $USER
export PATH=???
export DOCKER_HOST=???
```

## Design Decisions

rootless docker Usage有两种模式With systemd (Highly recommended)和Without systemd。

用户依赖slurm进入计算节点，是不经过pam_systemd的。这时候如果直接运行`dockerd-rootless-setuptool.sh install`会报错“systemd not detected, dockerd daemon needs to be started manually”。参见https://unix.stackexchange.com/q/587674/77141

有三种选择：
1. run without systemd
2. login with pam_systemd
3. enable user lingering

我们一开始采用的是方法1（[https://github.com/gqqnbig/shine-cluster/issues/116#issuecomment-1094205685](https://github.com/gqqnbig/shine-cluster/issues/116#issuecomment-1094205685)），每次进入计算节点用户都要重新创建$XDG_RUNTIME_DIR，否则dockerd-rootless.sh会报错。有时甚至重新创建还是报错。

方法2：
> pam_systemd.so is known to not play nice with Slurm's usage of cgroups. It is
>  recommended that you disable it or possibly add pam_slurm_adopt.so after
>  pam_systemd.so.

https://gitlab.unige.ch/hpc/slurm/-/tree/aa61233bb271fd09774c614b94edc2b71062f538/contribs/pam_slurm_adopt
https://slurm.schedmd.com/pam_slurm_adopt.html

看起来有点难搞

方法3：
enable user lingering会令服务器一开机，该用户的用户级systemd自动启动，即使用户还没有登录。这个模式会加重服务器负担。

以后如果问题明显，考虑类似 https://github.com/gqqnbig/shine-cluster/blob/migrate/login/lib/systemd/system/free-memory.timer 的自动清理。

