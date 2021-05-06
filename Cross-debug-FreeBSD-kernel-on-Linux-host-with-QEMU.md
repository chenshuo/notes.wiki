## Debug stock FreeBSD-13 kernel

1. Build GDB from source

```shell
linux$ wget http://ftp.gnu.org/gnu/gdb/gdb-10.2.tar.xz
linux$ tar xf gdb-10.2.tar.xz
linux$ cd gdb-10.2
linux$ ./configure --target=x86_64-portbld-freebsd13.0 --prefix $HOME/usr [--enable-source-highlight]
linux$ make -j8
linux$ make install
```

Find `x86_64-portbld-freebsd13.0-gdb` in `$HOME/usr/bin`.

2. Setup FreeBSD in QEMU

```shell
linux$ wget https://download.freebsd.org/ftp/releases/VM-IMAGES/13.0-RELEASE/amd64/Latest/FreeBSD-13.0-RELEASE-amd64.qcow2.xz
linux$ xz -d FreeBSD-13.0-RELEASE-amd64.qcow2.xz
linux$ qemu-img resize FreeBSD-13.0-RELEASE-amd64.qcow2 20G
linux$ qemu-system-x86_64 -m 1024 -hda FreeBSD-13.0-RELEASE-amd64.qcow2 -machine accel=kvm:tcg -cpu host
```

2.a. Enable SSH and serial console

```
freebsd# echo 'console="comconsole"' >> /boot/loader.conf
freebsd# echo 'sshd_enable="YES"' >> /etc/rc.conf
freebsd# vi /etc/ssh/sshd_config  # enable root login
freebsd# passwd  # change root password

freebsd# uname -a
FreeBSD freebsd 13.0-RELEASE FreeBSD 13.0-RELEASE #0 releng/13.0-n244733-ea31abc261f: Fri Apr  9 04:24:09 UTC 2021     root@releng1.nyi.freebsd.org:/usr/obj/usr/src/amd64.amd64/sys/GENERIC  amd64
```

2.b. Resize root file system:
https://gist.github.com/zg/38a3afa112ddf7de4912aafc249ec82f#resizing-and-growing-disks

```shell
root@freebsd:~ # gpart show
=>       3  10552571  ada0  GPT  (20G) [CORRUPT]
         3       127     1  freebsd-boot  (64K)
       130     66584     2  efi  (33M)
     66714   2097152     3  freebsd-swap  (1.0G)
   2163866   8388708     4  freebsd-ufs  (4.0G)

root@freebsd:~ # gpart recover ada0
ada0 recovered

root@freebsd:~ # gpart show
=>       3  41943029  ada0  GPT  (20G)
         3       127     1  freebsd-boot  (64K)
       130     66584     2  efi  (33M)
     66714   2097152     3  freebsd-swap  (1.0G)
   2163866   8388708     4  freebsd-ufs  (4.0G)
  10552574  31390458        - free -  (15G)

root@freebsd:~ # gpart resize -i 4 ada0
ada0p4 resized

root@freebsd:~ # gpart show
=>       3  41943029  ada0  GPT  (20G)
         3       127     1  freebsd-boot  (64K)
       130     66584     2  efi  (33M)
     66714   2097152     3  freebsd-swap  (1.0G)
   2163866  39779166     4  freebsd-ufs  (19G)

root@freebsd:~ # growfs /
Device is mounted read-write; resizing will result in temporary write suspension for /.
It's strongly recommended to make a backup before growing the file system.
OK to grow filesystem on /dev/gpt/rootfs, mounted on /, from 4.0GB to 19GB? [yes/no] yes
super-block backups (for fsck_ffs -b #) at:
 8963328, 10243776, 11524224, 12804672, 14085120, 15365568, 16646016, 17926464, 19206912, 20487360, 21767808, 23048256, 24328704,
 25609152, 26889600, 28170048, 29450496, 30730944, 32011392, 33291840, 34572288, 35852736, 37133184, 38413632, 39694080

root@freebsd:~ # df -h
Filesystem         Size    Used   Avail Capacity  Mounted on
/dev/gpt/rootfs     18G    3.2G     14G    19%    /
devfs              1.0K    1.0K      0B   100%    /dev
/dev/gpt/efiesp     32M    878K     31M     3%    /boot/efi
```

2.c. Build packetdrill in FreeBSD

```shell
freebsd# pkg install git bison vim-console
freebsd# git clone https://github.com/nplab/packetdrill.git
freebsd# ./configure && make
freebsd# sysctl -w vm.old_mlock=1
freebsd# echo "vm.old_mlock=1" >> /etc/sysctl.c
```

3. Download FreeBSD source code and kernel.debug

```shell
linux$ wget http://ftp.freebsd.org/pub/FreeBSD/releases/arm64/13.0-RELEASE/src.txz
linux$ wget http://ftp.freebsd.org/pub/FreeBSD/releases/arm64/13.0-RELEASE/kernel-dbg.txz
linux$ tar xf src.txz
linux$ tar xf kernel-gdb.txz
```

4. Restart QEMU with no acceleration, no graphic

```shell
linux$ qemu-system-x86_64 -m 1024 -hda FreeBSD-13.0-RELEASE-amd64.qcow2 -nographic -echr 17 \
         -device virtio-net-pci,netdev=n0 -netdev tap,id=n0 -s
```

```shell
freebsd# ifconfig vtnet0 192.168.0.213
```

```shell
linux$ sudo ifconfig tap0 192.168.0.42
linux$ ssh root@192.168.0.213
```

5. Attach GDB to it

```shell
linux$ x86_64-portbld-freebsd13.0-gdb usr/lib/debug/boot/kernel/kernel.debug
(gdb) target remote :1234: 
(gdb) b tcp_input
(gdb) b tcp_output
(gdb) c
```

## Build a custom `-O0` kernel for debugging

Fortunately, FreeBSD kernel can be built with `-O0` (on Linux), and step through it is much easier.

1. Edit `kern.pre.mk`, replace `-O2` with `-O0`.

```diff
--- a/usr/src/sys/conf/kern.pre.mk     2021-05-02 14:07:33 -0700
+++ b/usr/src/sys/conf/kern.pre.mk     2021-05-02 14:57:21 -0700
@@ -58,7 +58,7 @@
 .else
 _COPTFLAGS_EXTRA=
 .endif
-COPTFLAGS?=-O2 -pipe ${_COPTFLAGS_EXTRA}
+COPTFLAGS?=-O0 -pipe ${_COPTFLAGS_EXTRA}
 .if !empty(COPTFLAGS:M-O[23s]) && empty(COPTFLAGS:M-fno-strict-aliasing)
 COPTFLAGS+= -fno-strict-aliasing
 .endif
```

2. Cross build FreeBSD kernel on Linux, following steps in `usr/src/.github/workflows/cross-bootstrap-tools.yml`.

https://docs.freebsd.org/en_US.ISO8859-1/books/handbook/kernelconfig-config.html

```shell
linux$ cd usr/src
linux$ mkdir ../build
linux$ export MAKEOBJDIRPREFIX=${PWD%/*}/build
linux$ export EXTRA_BUILD_ARGS=--cross-bindir=/usr/lib/llvm-10/bin
linux$ ./tools/build/make.py --debug $EXTRA_BUILD_ARGS TARGET=amd64 TARGET_ARCH=amd64 -n 
linux$ ./tools/build/make.py --debug $EXTRA_BUILD_ARGS TARGET=amd64 TARGET_ARCH=amd64 kernel-toolchain -s -j4
linux$ echo -e "include GENERIC\nident   DEBUG" > sys/amd64/conf/DEBUG
linux$ ./tools/build/make.py --debug $EXTRA_BUILD_ARGS TARGET=amd64 TARGET_ARCH=amd64 KERNCONF=DEBUG buildkernel -j4
```

After building, find `kernel`, `kernel.debug` and `*.ko` files in `../build`.

3. Install new kernel on FreeBSD guest.

3.a. Find out what kernel modules are used in FreeBSD.

```shell
freebsd#  kldstat 
Id Refs Address                Size Name
 1    5 0xffffffff80200000  29f4890 kernel
 2    1 0xffffffff82f18000     3218 intpm.ko
 3    1 0xffffffff82f1c000     2180 smbus.ko

freebsd# mkdir /boot/kernel.debug
```

3.b. Install `kernel` on FreeBSD guest.

```shell
linux$ cd ../build
linux$ scp kernel root@192.168.0.213:/boot/kernel.debug
linux$ scp $(find . -name smbus.ko -type f) root@192.168.0.213:/boot/kernel.debug
linux$ scp $(find . -name intpm.ko -type f) root@192.168.0.213:/boot/kernel.debug
```

3.c. Reboot FreeBSD and boot `kernel.debug`.

```shell
freebsd# uname -a
FreeBSD freebsd 13.0-RELEASE FreeBSD 13.0-RELEASE #1: Sun May  2 15:07:48 PDT 2021     kernel@linux:/home/kernel/freebsd/usr/build/home/kernel/freebsd/usr/src/amd64.amd64/sys/DEBUG  amd64
```

4. Debug `-O0` kernel from Linux

```shell
linux$ ~/usr/bin/x86_64-portbld-freebsd13.0-gdb $(find . -name kernel.debug)
(gdb) target remote :1234
```

## Tune some kernel parameters before benchmarking on real hardware

<https://fasterdata.es.net/host-tuning/freebsd/> suggests

```text
   # set to at least 16MB for 10GE hosts
   kern.ipc.maxsockbuf=16777216
   # set autotuning maximum to at least 16MB too
   net.inet.tcp.sendbuf_max=16777216  
   net.inet.tcp.recvbuf_max=16777216
   # enable send/recv autotuning
   net.inet.tcp.sendbuf_auto=1
   net.inet.tcp.recvbuf_auto=1
   # increase autotuning step size 
   net.inet.tcp.sendbuf_inc=16384 
   net.inet.tcp.recvbuf_inc=524288 
   # set this on test/measurement hosts
   net.inet.tcp.hostcache.expire=1
   # Set congestion control algorithm to Cubic or HTCP
   # Make sure the module is loaded at boot time - check loader.conf
   # net.inet.tcp.cc.algorithm=cubic  
   net.inet.tcp.cc.algorithm=htcp
```

More tunings: <https://calomel.org/freebsd_network_tuning.html>

