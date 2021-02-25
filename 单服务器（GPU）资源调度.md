# 要求

1. 可以运行Python，在本地运行与在服务器运行基本相同，不需要改写现有程序，不需要导入特有类库。
2. 资源分配无需硬编码，最大化使用服务器资源，unused resources are wasted resources。最好的情况是，在服务器空闲时尽量多得分配资源给用户或任务；在资源紧张时采用其他策略。
3. 允许渐进增强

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

```
sudo ufw allow 6817
sudo ufw allow from 172.25.9.11
# 或者可以设 SrunPortRange https://slurm.schedmd.com/slurm.conf.html#OPT_SrunPortRange
```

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

## 运行一个长期（后台）作业
先创建一个python程序，该程序会运行很长时间
```bash
touch test-long-term.py
chmod +x test-long-term.py
```
用你喜欢的编辑器打开test-long-term.py，贴入以下代码
```python
#! /usr/bin/python3

# 设置job名称，注意不能有空格
#SBATCH --job-name=long-term-job-test

# 在一个节点运行
#SBATCH --nodes=1

# 把输出重定向到文件，%j表示任务编号。其他写法参见 https://slurm.schedmd.com/sbatch.html 之 filename pattern
#SBATCH --output=%j.out

# 使用1个GPU、1个CPU
#SBATCH --gres=gpu:1
#SBATCH --cpus-per-task=1

# 设置此任务的最长运行时间为7小时56分钟。其他写法参见 https://slurm.schedmd.com/sbatch.html
##SBATCH --time=7:55:44
#SBATCH --time=01:00

import datetime
import time
import signal

def handler(signum, frame):
    print('Signal handler called with signal', signum, flush=True)
    exit()


if __name__ == '__main__':
    signal.signal(signal.SIGTERM, handler)
    signal.signal(signal.SIGINT, handler)
    print('start', flush=True)
    while True:
        str = datetime.datetime.fromtimestamp(time.time())
        time.sleep(1)
        print(str, flush=True)
```
你如果用vim编辑，vim会提示上述代码写错的地方，如图。

![](https://user-images.githubusercontent.com/614159/107931085-ca146f80-6fb6-11eb-8d6a-ef6184d81054.png)

先证明该程序可以正常运行：
```
$ ./test-long-term.py
start
2021-02-15 17:42:07.012034
2021-02-15 17:42:08.013271
2021-02-15 17:42:09.014486
2021-02-15 17:42:10.015690
Signal handler called with signal 2
```
该程序不会停止，你需要按ctrl-c，程序收到信号后会打印出Signal handler called with signal，然后退出。你也可以尝试用htop或其他方法向其发送TERM信号，查看输出。

下面通过sbatch向slurm提交test-long-term.py这个长期后台作业。

```
$ sbatch test-long-term.py
Submitted batch job 366
```

在另一个窗口运行`watch -n 1 squeue`，发现job 366运行一分多钟后便退出了，与期望不符。当前目录多出了366.out文件，里面有

```
start
2021-02-15 17:46:08.321932
2021-02-15 17:46:09.323193
...
2021-02-15 17:47:19.407581
slurmstepd-localhost: error: *** JOB 366 ON localhost CANCELLED AT 2021-02-15T17:47:21 DUE TO TIME LIMIT ***
Signal handler called with signal 15
```

仔细查看test-long-term.py，原来里面限制了运行时长为1分钟，时间到了之后slurm就发出了TERM信号，test-long-term.py收到信号后做了一些收尾工作。

**小结**
本次演练展示了用sbatch提交python作业的方法。sbatch可以提交任何编程语言的作业，如python、bash、可执行文件等。如果不想要`#SBATCH`指令污染python源代码，可以把它们写在bash文件中，bash文件里再运行python。


# Hadoop
虽然YARN善于资源调度，但Hadoop疑似要求程序被写成map-reduce范式，不满足要求1。[ref](https://stackoverflow.com/questions/60071346/is-it-possible-to-run-any-application-or-program-with-hadoop-yarn/60071509?noredirect=1#comment116530209_60071509)

follow https://phoenixnap.com/kb/install-hadoop-ubuntu

/opt is a directory for installing unbundled packages

# [determined](https://github.com/determined-ai/determined)
代码必须调用专用Python包，必须写成专门的范式。

# [Kubernetes](https://kubernetes.io/)
Kubernetes是容器化的解决方法，依赖[docker](https://www.docker.com/)。根据先前调查，没有人在用docker。