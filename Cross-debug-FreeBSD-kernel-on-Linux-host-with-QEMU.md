## Debug stock FreeBSD kernel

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

2. Run FreeBSD in QEMU

```shell
linux$ wget https://download.freebsd.org/ftp/releases/VM-IMAGES/13.0-RELEASE/amd64/Latest/FreeBSD-13.0-RELEASE-amd64.qcow2.xz
linux$ xz -d FreeBSD-13.0-RELEASE-amd64.qcow2.xz
linux$ qemu-img resize FreeBSD-13.0-RELEASE-amd64.qcow2 20G
linux$ qemu-system-x86_64 -m 1024 -hda FreeBSD-13.0-RELEASE-amd64.qcow2 -machine accel=kvm:tcg -cpu host
```

2.a. Enable SSH

2.b. Resize root file system:
https://gist.github.com/zg/38a3afa112ddf7de4912aafc249ec82f#resizing-and-growing-disks

2.c. Build packetdrill in FreeBSD

```shell
freebsd# pkg install git bison vim-console
freebsd# git clone https://github.com/nplab/packetdrill.git
freebsd# ./configure && make
```

3. Download FreeBSD source code and kernel.debug

```shell
linux$ wget http://ftp.freebsd.org/pub/FreeBSD/releases/arm64/13.0-RELEASE/src.txz
linux$ wget http://ftp.freebsd.org/pub/FreeBSD/releases/arm64/13.0-RELEASE/kernel-dbg.txz
linux$ tar xf src.txz
linux$ tar xf kernel-gdb.txz
```

4. Restart QEMU with no acceleration

```shell
linux$ qemu-system-x86_64 -m 1024 -hda FreeBSD-13.0-RELEASE-amd64.qcow2  -device virtio-net-pci,netdev=n0 -netdev tap,id=n0 -s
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

Fortunately, FreeBSD kernel can be built with `-O0`, and step through it is much easier.

TODO:
