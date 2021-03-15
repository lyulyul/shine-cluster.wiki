计算节点总共有10块GPU。目前，由于管理员懒惰，并没有配置用户级别的资源限制。用sbatch提交GPU任务时，请使用[--nice]((https://slurm.schedmd.com/sbatch.html))，参见下面的示例。请不要提交过多任务，阻塞他人。If you have any concerns, let me know。

# 基本检测

登录aha

```bash
ashlyn@aha:~$ sinfo
PARTITION AVAIL  TIMELIMIT  NODES  STATE NODELIST
speedy*      up    6:00:00      1    idle eureka
normal       up 3-00:00:00      1    idle eureka
# 目前有两个分区, 默认为speedy, 任务运行时间最长为6小时，normal分区的最长运行时间为72小时。
# 更多时候，你会看到STATE=mix，mix表示eureka节点正在执行任务，且有能力接受更多任务。


ashlyn@aha:~$ srun hostname
eureka
# 说明hostname程序在eureka执行。你也可以尝试srun df -h等其他命令。
```

# 配置运行环境
我们在aha登录，但在eureka执行程序，aha的环境不会自动复制到eureka。当提交计算任务时，我们可能需要配置运行环境。

```bash
# 开启交互性bash
# 你若没有sinteractive，请检查 https://github.com/gqqnbig/mpi-servers/blob/99b9770c1516a5fc18ae5a87417533b2fb035f26/login/etc/skel/.bash_aliases
ashlyn@aha:~$ sinteractive
# 确保已经登陆到eureka
(base) ashlyn@eureka:~$ hostname
eureka
(base) ashlyn@eureka:~$ conda info

     active environment : base
    active env location : /opt/anaconda3
            shell level : 1
       user config file : /home/ashlyn/.condarc
 populated config files : /home/ashlyn/.condarc
          conda version : 4.9.2
    conda-build version : 3.20.5
         python version : 3.8.5.final.0
       virtual packages : __cuda=11.2=0
                          __glibc=2.31=0
                          __unix=0=0
                          __archspec=1=x86_64
       base environment : /opt/anaconda3  (read only)
           channel URLs : https://repo.anaconda.com/pkgs/main/linux-64
                          https://repo.anaconda.com/pkgs/main/noarch
                          https://repo.anaconda.com/pkgs/r/linux-64
                          https://repo.anaconda.com/pkgs/r/noarch
          package cache : /home/ashlyn/shared/.conda/pkgs
                          /opt/anaconda3/pkgs
       envs directories : /home/ashlyn/shared/.conda/envs
                          /opt/anaconda3/envs
                          /home/ashlyn/.conda/envs
               platform : linux-64
             user-agent : conda/4.9.2 requests/2.24.0 CPython/3.8.5 Linux/5.4.0-66-generic ub
                UID:GID : 5001:5000
             netrc file : None
           offline mode : False
```
注意命令提示符上的`(base)`，conda自动启动了。如果不想要conda自动启动，请编辑`~/.bashrc`。注意conda的package cache和envs directories，它们都指向`~/shared/.conda`。`~/shared`是集群共享目录，比较大。

下面在计算节点上配置`tf`虚拟环境。
```bash
conda create --name tf python=3.7
conda activate tf
conda install --yes -c anaconda tensorflow-gpu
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

## 运行一个长期（后台）作业（方法1）
在~/shared，应该已经有了slurm-examples文件夹。

```
~/shared/slurm-examples$ ls -l
total 12K
-rw-rw-r-- 1 qiqig qiqig   2 2021-03-03 11:55 data.txt
-rw-rw-r-- 1 qiqig qiqig 625 2021-03-08 11:43 job.slurm
-rwxrwxr-x 1 qiqig qiqig 641 2021-03-03 11:55 ml.py
```


## 运行一个长期（后台）作业（方法2）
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

# 使用1个GPU、1个CPU。如果你用GPU，请使用--nice，这是为了谦让CPU程序。
#SBATCH --gres=gpu:1
#SBATCH --nice
#SBATCH --cpus-per-task=1

# 指定为normal分区
#SBATCH --partition=normal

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

# 高级用法

进入作业环境

```bash
# 提交slurm作业后，记住作业id。
20:26:41 qiqig@aha:~$ sbatch ~/mpi-servers/slurm-examples/job.slurm
Submitted batch job 483
# 如果作业进入了running state，则你可以用以下命令进入作业环境
# 你若没有sinteractive，请检查 https://github.com/gqqnbig/mpi-servers/blob/99b9770c1516a5fc18ae5a87417533b2fb035f26/login/etc/skel/.bash_aliases
20:27:08 qiqig@aha:~$ sinteractive --jobid 483
# 这里验证了当前机器为eureka
20:27:18 qiqig@eureka:~$ hostname
eureka
# 你可以使用htop、gpustat、nvidia-smi等所有命令。
20:27:23 qiqig@eureka:~$ htop
20:27:27 qiqig@eureka:~$ gpustat
```