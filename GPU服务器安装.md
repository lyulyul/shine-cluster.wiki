请先安装[公共配置](https://github.com/gqqnbig/mpi-servers/wiki/公共配置/)

设置root密码
```bash
sudo -i
passwd
```

修改hostname



# 安装软件
```
sudo apt install -y htop p7zip-full libpam-pwquality

# 安装GPU驱动
sudo apt install -y ubuntu-drivers-common
sudo ubuntu-drivers autoinstall
sudo reboot

# check https://www.anaconda.com/products/individual
wget https://repo.anaconda.com/archive/Anaconda3-2020.11-Linux-x86_64.sh
chmod +x Anaconda3-2020.11-Linux-x86_64.sh
./Anaconda3-2020.11-Linux-x86_64.sh
# 设置安装路径为 /opt/anaconda3
source /opt/anaconda3/bin/activate
# 添加 source /opt/anaconda3/bin/activate 到 /etc/skel/.bashrc
```

测试GPU（tensorflow）
```
conda create --yes -n tf python=3.7
conda activate tf
conda install --yes -c anaconda tensorflow-gpu
```

把以下代码保存为tf-GPU-test.py
```python
import tensorflow as tf

print(f'tensorflow version is {tf.__version__}.')
print()

print("Number of physical GPUs: ", len(tf.config.experimental.list_physical_devices('GPU')))
print('If the number is different than expected, check tensorflow log if it has something like "Ignoring visible gpu device. The minimum required count is ..."')

tf.debugging.set_log_device_placement(True)
devices = tf.config.list_logical_devices('GPU')
print("Number of logical GPUs: ", len(devices))

for device in devices:
	with tf.device(device.name):
		print()
		print(f'Testing {device.name}')
		a = tf.constant([[1.0, 2.0, 3.0], [4.0, 5.0, 6.0]])
		b = tf.constant([[1.0, 2.0], [3.0, 4.0], [5.0, 6.0]])

		c = tf.matmul(a, b)
		print(c)
```
```bash
TF_CPP_MIN_LOG_LEVEL=2 python tf-GPU-test.py
# or
export TF_CPP_MIN_LOG_LEVEL=2
python tf-GPU-test.py
```

暂时不需要用技术手段限制用户必须使用slurm。

安装GPU资源调度请参见[[单服务器（GPU）资源调度]]。

查看用户所在组
```bash
groups # 查看当前用户所在的用户组
groups username # 查看username所在的用户组
```

软RAID
- 设置 raid10


内网穿透服务
- Double SSH （首选）
- frp 反向代理 https://github.com/fatedier/frp