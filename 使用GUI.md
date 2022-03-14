# Windows
Google：Use Linux Graphical Softwares on Windows via X11 Forwarding

下载 https://sourceforge.net/projects/vcxsrv/

不推荐XMing，免费版太老，缩放窗口有问题。

![](https://user-images.githubusercontent.com/614159/111776997-a2823100-88ed-11eb-822e-e5e1316467a7.png)

Additional parameters里输入`-dpi 108`。这是窗口缩放系数，可以根据自己的视力调整。

按照上图的要求，记得在Linux命令行输入`export LIBGL_ALWAYS_INDIRECT=1`。

# Linux
Google：[run GUI program over ssh on Linux](https://www.google.com/search?q=run+GUI+program+over+ssh+on+Linux)

# GUI软件
以下GUI软件在aha上提供
* gvim
* pcmanfm
* gpicview
* virtualbox (See [虚拟机（实验性）](https://github.com/gqqnbig/shine-cluster/wiki/虚拟机（实验性）))
* partitionmanager

以下GUI软件在tatooine上提供
* firefox
* partitionmanager


```bash
# 允许sudo程序forward X11
# https://blog.mobatek.net/post/how-to-keep-X11-display-after-su-or-sudo/
sudo xauth add $(xauth -f ~/.Xauthority list|tail -1)
```