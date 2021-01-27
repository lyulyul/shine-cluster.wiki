# 要求

1. 可以运行Python，在本地运行与在服务器运行基本相同，不需要改写现有程序，不需要导入特有类库。
2. 资源分配无需硬编码，最大化使用服务器资源，unused resources are wasted resources。最好的情况是，在服务器空闲时尽量多得分配资源给用户或任务；在资源紧张时采用其他策略。
3. 允许渐进增强

# Hadoop
虽然YARN善于资源调度，但Hadoop疑似要求程序被写成map-reduce范式，不满足要求1。[ref](https://stackoverflow.com/questions/60071346/is-it-possible-to-run-any-application-or-program-with-hadoop-yarn/60071509?noredirect=1#comment116530209_60071509)

follow https://phoenixnap.com/kb/install-hadoop-ubuntu

/opt is a directory for installing unbundled packages

# [determined](https://github.com/determined-ai/determined)
已安装

# Slurm
```bash
sudo apt install slurm-wlm  slurm-wlm-doc
```

Make sure cgroups works.
```bash
sudo apt install cgroup-tools
```
then follow https://zhuanlan.zhihu.com/p/81668069


```
sudo -u slurm /usr/sbin/slurmctld
sudo munged --force
sudo slurmd
``` 
https://github.com/Azure/azure-quickstart-templates/issues/1796#issuecomment-224030950