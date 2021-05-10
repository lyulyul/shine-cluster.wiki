计算节点总共有10块GPU。目前，由于管理员懒惰，并没有配置用户级别的资源限制。提交GPU任务时，请使用[--nice]((https://slurm.schedmd.com/sbatch.html))，参见下面的示例。请不要提交过多任务，阻塞他人。If you have any concerns, let me know。

# 基本检测

登录aha

```bash
ashlyn@aha:~$ sinfo
PARTITION AVAIL  TIMELIMIT  NODES  STATE NODELIST
speedy*      up    6:00:00      2   idle eureka,tatooine
normal       up 4-00:00:00      2   idle eureka,tatooine
# 目前有两个分区, 默认为speedy, 任务运行时间最长为6小时，normal分区的最长运行时间为4天。
# 更多时候，你会看到STATE=mix，mix表示该节点正在执行任务，且有能力接受更多任务。


ashlyn@aha:~$ srun hostname
eureka
# 说明hostname程序在eureka执行。你也可以尝试srun df -h等其他命令。
```

# 配置运行环境
我们在登录节点登录，但在计算节点计算，登陆节点的环境不会自动复制到计算节点。当提交计算任务时，我们可能需要配置运行环境。

注：sit默认使用1个CPU、0个GPU。**sit -g**默认使用1个CPU、1个GPU。若要使用更多资源，请参考[.bash_aliases](https://github.com/gqqnbig/mpi-servers/blob/99b9770c1516a5fc18ae5a87417533b2fb035f26/login/etc/skel/.bash_aliases)和Slurm官方文档。
```bash
# 先看一下slurm队列情况
ashlyn@aha:~$ squeueF

# 开启交互性bash
# 你若没有sit，请检查 https://github.com/gqqnbig/mpi-servers/blob/530501d3fe0dfe10db129076c886736f4fdb7e27/login/etc/skel/.bash_aliases
ashlyn@aha:~$ sit
# slurm自动选了一个计算节点，发现hostname已经不一样了。
(base) ashlyn@eureka:~$ hostname
eureka
```
注意命令提示符上的`(base)`，conda自动启动了。如果不想要conda自动启动，请编辑`~/.bashrc`。注意conda的package cache和envs directories，它们都指向`~/shared/.conda`。`~/shared`是集群共享目录，比较大。

## 安装Pytorch
下面在计算节点上配置pytorch运行环境，并运行。

```bash
conda create --name torch
conda activate torch
conda install -c pytorch -c conda-forge pytorch=1.8 python=3.7
```
你当然也可以指定其他的pytorch和python版本，但如果在安装时，发现cudatoolkit版本为10，就可以提早退出了，因为必然出错。

![putty_e3NMfjAPn6](https://user-images.githubusercontent.com/614159/113274411-40bfbf00-9310-11eb-8ff4-eab22159131e.png)

出错效果如图，发现pytorch.py输出CUDA版本为10，和conda报告的相符。接着程序便卡住了。按ctrl-z可以把它放入后台，等6小时后slurm会结束它。

![putty_HJAnuLyjq0](https://user-images.githubusercontent.com/614159/113274669-867c8780-9310-11eb-80fb-828e8c4f036c.png)

**以下是错误写法：**
```bash
conda create --name torch python=3.7
conda activate torch
conda install -c pytorch pytorch=1.8
```

把python版本和pytorch一起指定，使conda更好地确定CUDA版本，不容易装错。

```
# 如果你没有slurm-examples或没有pytorch.py，或pytorch.py缺少输出，请检查 https://github.com/gqqnbig/mpi-servers/tree/migrate/slurm-examples
$ cd ~/shared/slurm-examples/
$ ./pytorch.py
Python version is 3.7.10 | packaged by conda-forge | (default, Feb 19 2021, 16:07:37)
[GCC 9.3.0].
pytorch version is 1.8.1.
CUDA version is 11.1.

Number of physical GPUs:  1
tensor([0.8444, 0.9193, 0.8549, 0.5437], device='cuda:0')
```

## 安装Tensorflow
截至2021年4月，anaconda上的所有tensorflow版本都不能解析到cudatoolkit 11。另见[Install Tensorflow-gpu 2.4.0 with Cuda 11.0 and CuDnn 8 Using Anaconda](https://medium.com/analytics-vidhya/install-tensorflow-gpu-2-4-0-with-cuda-11-0-and-cudnn-8-using-anaconda-8c6472c9653f)

为减少折腾，如果你在tatooine，建议你退出，`sit -g -w eureka`进入到eureka计算节点。然后用常规方式安装tensorflow。

在Tatooine上运行Tensorflow的出错消息是：`tensorflow.python.framework.errors_impl.InternalError: CUDA runtime implicit initialization on GPU:0 failed. Status: device kernel image is invalid`。

https://www.reddit.com/r/tensorflow/comments/jbp2sh/tensorflow_with_rtx_3080_extremely_slow/



```bash
# 显示所有作业
scontrol show job
```

# 运行一个长期后台作业
有两种方法编写一个后台作业。法1将后台作业指令与Python代码混合在一起，可能污染了Python的纯洁性。法2将后台作业指令与Bash代码混合在一起，因为我们不那么熟悉Bash，所以可能看起来还好。

## 法1
先创建一个python程序，该程序会运行很长时间
```bash
# what is `!#:1`? See https://unix.stackexchange.com/q/236382/77141
touch test-long-term.py && chmod +x !#:1
```
用你喜欢的编辑器打开test-long-term.py，贴入以下代码
```python
#! /usr/bin/env python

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

## 法2
在~/shared，应该已经有了slurm-examples文件夹。

```
~/shared/slurm-examples$ ls -l
total 12K
-rw-rw-r-- 1 qiqig qiqig   2 2021-03-03 11:55 data.txt
-rw-rw-r-- 1 qiqig qiqig 625 2021-03-08 11:43 job.slurm
-rwxrwxr-x 1 qiqig qiqig 641 2021-03-03 11:55 ml.py
```

**若你要运行Tensorflow程序，必须有一个名叫tf的Conda环境，该环境里必须已经安装Tensorflow。若你要运行Pytorch程序，必须有一个名叫torch的Conda环境，该环境里必须已经安装Pytorch。**



**小结**
本次演练展示了用sbatch提交python作业的方法。sbatch可以提交任何编程语言的作业，如python、bash、可执行文件等。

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

注意，你无法用srun进入另一个srun启动的任务。