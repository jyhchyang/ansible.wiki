1. Create [Alpine Linux VM](https://github.com/jyhchyang/container-os/wiki/Alpine-Linux-as-Container-Host)

2. Run a system update and upgrade
```
# apk update && apk upgrade --available 
fetch http://download.nus.edu.sg/mirror/alpine/v3.17/main/x86_64/APKINDEX.tar.gz
v3.17.2-300-g742ab8b6a3a [http://download.nus.edu.sg/mirror/alpine/v3.17/main]
OK: 4999 distinct packages available
(1/5) Upgrading alpine-conf (3.15.1-r0 -> 3.15.1-r1)
(2/5) Upgrading libcrypto3 (3.0.8-r0 -> 3.0.8-r2)
(3/5) Upgrading libssl3 (3.0.8-r0 -> 3.0.8-r2)
(4/5) Upgrading linux-virt (5.15.103-r0 -> 5.15.104-r0)
(5/5) Upgrading openssl (3.0.8-r0 -> 3.0.8-r2)
Executing busybox-1.35.0-r29.trigger
Executing kmod-30-r1.trigger
Executing mkinitfs-3.7.0-r0.trigger
==> initramfs: creating /boot/initramfs-virt
Executing syslinux-6.04_pre1-r11.trigger
/boot is device /dev/sda1
OK: 64 MiB in 69 packages
```

3. Install the latest version of Python i.e 3.x from the following command:
```
# apk add --update python3
(1/9) Installing libbz2 (1.0.8-r4)
(2/9) Installing libexpat (2.5.0-r0)
(3/9) Installing gdbm (1.23-r0)
(4/9) Installing libgcc (12.2.1_git20220924-r4)
(5/9) Installing libstdc++ (12.2.1_git20220924-r4)
(6/9) Installing mpdecimal (2.5.1-r1)
(7/9) Installing readline (8.2.0-r0)
(8/9) Installing sqlite-libs (3.40.1-r0)
(9/9) Installing python3 (3.10.10-r0)
Executing busybox-1.35.0-r29.trigger
OK: 117 MiB in 78 packages
```

4. Verify the installed Python version
```
server1:~$ python3 -V
Python 3.10.10
```

5. Enable SSH root login
```
vi /etc/ssh/sshd_config
```
Set PermitRootLogin to yes
 
```
PermitRootLogin yes
```

6. Restart Openssh
```
service sshd restart
```




