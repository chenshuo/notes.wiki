# Install
1. Install Debian 11 with legacy BIOS, leave about 40G disk space unallocated.
2. Install FreeBSD 13 on spare space.

```shell
freebsd# pkg install sudo gmake tree ncdu git boost-lib vim-console
```

# Add FreeBSD to grub.

Edit `/etc/grub.d/40_custom`

```
menuentry 'FreeBSD' {
  insmod ufs2
  set root='(hd0,msdos3)'
  chainloader +1
}
```

Then `sudo update-grub`.

## To switch to FreeBSD for one-time

`sudo grub-reboot 2`

# Enable serial console in grub and linux

Add following lines to `/etc/default/grub`:

```
GRUB_CMDLINE_LINUX_DEFAULT=""
GRUB_CMDLINE_LINUX="console=tty0 console=ttyS0,115200n8"
 
GRUB_TERMINAL=serial
GRUB_SERIAL_COMMAND="serial --speed=115200 --unit=0 --word=8 --parity=no --stop=1"
```

# Enable serial console in FreeBSD

Add following lines to `/boot/loader.conf`:

```
boot_multicons="YES"
boot_serial="YES"
comconsole_speed="115200"
console="comconsole,vidconsole"
```

# Reference
* <https://hauweele.net/~gawen/blog/?p=2252>