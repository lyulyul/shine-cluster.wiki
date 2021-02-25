基本上按照 https://www.digitalocean.com/community/tutorials/how-to-set-up-an-nfs-mount-on-ubuntu-20-04

/etc/fstab

aha:/home/share /home/share nfs auto,nofail,noatime,nolock,intr,tcp,actimeo=1800 0 0


https://www.freeipa.org/page/Main_Page