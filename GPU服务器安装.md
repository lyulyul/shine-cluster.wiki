请先安装[公共配置](https://github.com/gqqnbig/mpi-servers/wiki/%E6%9C%8D%E5%8A%A1%E5%99%A8%E5%AE%89%E8%A3%85)

# 安装软件
```
sudo apt install -y htop git zsh

# 安装GPU驱动
sudo apt install -y ubuntu-drivers-common
sudo ubuntu-drivers autoinstall
sudo reboot

# 监视GPU温度几分钟
watch nvidia-smi

# 如果GPU温度超过40C，开始persistent mode，再监视几分钟
sudo nvidia-smi -pm 1
watch nvidia-smi


# check https://www.anaconda.com/products/individual
wget https://repo.anaconda.com/archive/Anaconda3-2020.11-Linux-x86_64.sh
chmod +x Anaconda3-2020.11-Linux-x86_64.sh
./Anaconda3-2020.11-Linux-x86_64.sh
# 在安装过程中会提示修改安装路径，设置安装路径为 /opt/anaconda3
source /opt/anaconda3/bin/activate
# 添加 source /opt/anaconda3/bin/activate 到 /etc/skel/.bashrc
```

测试GPU（tensorflow）
```
conda create --yes -n tf
conda activate tf
conda install --yes -c anaconda 'tensorflow-gpu>=2.3'

cd ~/mpi-servers/slurm-examples
./tf
```
如果安装了2.2版本的tensorflow-gpu, 也可以测试以下脚本：
```bash
import tensorflow as tf
print(tf.__version__)
print(tf.config.list_physical_devices("GPU"))
print(tf.test.is_gpu_available())
```

安装GPU资源调度请参见[[单服务器（GPU）资源调度]]。

查看用户所在组
```bash
groups # 查看当前用户所在的用户组
groups username # 查看username所在的用户组
```

