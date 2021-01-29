aloha的硬盘使用[RAID6](https://zh.wikipedia.org/wiki/RAID#RAID_6)。背后几块硬盘不知道，反正RAID之后变成一块硬盘，大小为12.2T。

从`lsblk`命令可看到，sda就是那块RAID后的硬盘，有12.2T。sda分为三个区，即sda1、sda2、sda3。其中sda3被LVM管理。LVM将sda3再分成三个区。loop是回环设备。

```
$ lsblk
NAME                      MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
loop0                       7:0    0   55M  1 loop /snap/core18/1880
loop1                       7:1    0 29.9M  1 loop /snap/snapd/8542
loop2                       7:2    0 71.3M  1 loop /snap/lxd/16099
loop3                       7:3    0 55.4M  1 loop /snap/core18/1944
loop4                       7:4    0 31.1M  1 loop /snap/snapd/10707
loop5                       7:5    0 69.8M  1 loop /snap/lxd/19032
sda                         8:0    0 12.2T  0 disk
├─sda1                      8:1    0  512M  0 part /boot/efi
├─sda2                      8:2    0    1G  0 part /boot
└─sda3                      8:3    0 12.2T  0 part
  ├─ubuntu--vg-ubuntu--lv 253:0    0  1.5T  0 lvm  /
  ├─ubuntu--vg-home--lv   253:1    0  4.3T  0 lvm  /home
  └─ubuntu--vg-var--lv    253:2    0  6.4T  0 lvm  /var
```

