# 要求

1. 可以运行Python，在本地运行与在服务器运行基本相同，不需要改写现有程序，不需要导入特有类库。
2. 资源分配无需硬编码，最大化使用服务器资源，unused resources are wasted resources。最好的情况是，在服务器空闲时尽量多得分配资源给用户或任务；在资源紧张时采用其他策略。
3. 允许渐进增强

# Hadoop
虽然YARN善于资源调度，但Hadoop疑似要求程序被写成map-reduce范式，不满足要求1。[ref](https://stackoverflow.com/questions/60071346/is-it-possible-to-run-any-application-or-program-with-hadoop-yarn/60071509?noredirect=1#comment116530209_60071509)

follow https://phoenixnap.com/kb/install-hadoop-ubuntu

/opt is a directory for installing unbundled packages

# [determined](https://github.com/determined-ai/determined)
代码必须调用专用Python包，必须写成专门的范式。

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


slurm允许在多个节点运行同一份程序，如`srun -N2 hostname`就是要求hostname这个程序在两个节点运行。目前我们只有一台计算引擎，这样的做法只能令上述job陷入无限等待。如果有多台计算引擎，在多个节点运行同一份程序的好处是无法在单机容纳的程序可以利用多台服务器的资源，并且用[Message Passing Interface](https://en.wikipedia.org/wiki/Open_MPI)实现节点间通信。比如，一个程序需要1000G内容1000CPU，计算集群有10个200G内存200个CPU的计算引擎，单台机器无法完成上述计算任务，那么该程序势必要分成5分在5台计算引擎上运行，单份程序内存限制为200G以下，用MPI实现通信。

运行tf-GPU-test.py并要求4个GPU。
```bash
srun --gres=gpu:4 python tf-GPU-test.py

# 显示所有作业
scontrol show job

# 默认情况下slurm只分配1个CPU。虽然程序能探测到真实CPU数量，但无法使用。
# 你需要用-c4（或者--cpus-per-task=4），或者--cpus-per-gpu=?，
srun -c4 --gres=gpu:4 python tf-GPU-test.py
```

# [Kubernetes](https://kubernetes.io/)
Kubernetes是容器化的解决方法，依赖[docker](https://www.docker.com/)。根据先前调查，没有人在用docker。