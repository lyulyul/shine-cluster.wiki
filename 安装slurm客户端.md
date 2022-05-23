## slurm相关工具

```
cd /shine-clusters/tools/randomize-gpu
git submodule init
git submodule update
```

按照https://github.com/gqqnbig/randomize-gpu 的安装教程

## slurm重启

似乎因为启动顺序不对，重启aha后要重启slurm.

查看slurm状态:

`sudo systemctl status slurmctld.service`

如果Active是failed：

`sudo systemctl status munge.service`

`sudo systemctl restart slurmctld.service`

再次检查status即可。

