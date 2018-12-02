# Boot process

![](https://static.thegeekstuff.com/wp-content/uploads/2011/02/linux-boot-process.png)

### BIOS-Basic Input/Output system
* first program
* runs from ROM
* handles POST-power-on self-test
  * checks if there are storage device connected
  * make sure there is video display
  * fundamental check of the basic hardware of the computer
* Boot OS from a storage device-proceed through the list till it finds a MBR

### MBR-Master Boot Record
* first sector of a disk state that it is a boot-able device, examples: `/dev/hda` or `/dev/sda`
* ***Bootloader*** resides in MBR, examples of bootloader: LILO (Linux loader), GRUB
* create an initial ramdisk `initrd` image
* RAM based

### GRUB-Grand Unified Bootloader
* `/boot/vmlinuz` 
* execute kernel and `initrd` images
* decompressed the kernel (since kernel might be a compressed file)
* after hitting enter at end of typing the password
* has knowledge of the filesystem
* GRUB cfg file: `/boot/grub/grub.conf` (`/etc/grub.conf` is a link to this)
  * contains kernel and `initrd` image

### Kernel
* gets the hardware running, optionally loads `initrd` (initial RAM disk)
* initialize devices: making sure PCIE bus are running
* `initrd` disk gets dismounted, then use the real disk (root filesystem)
* after filesystem mounted, kernel runs init in `linuxrc` linux run command


### Init 
* run boot scripts
* run programs specified in `/etc/inittab`

### Run Level
* Default is defined in `/etc/inittab`
> 0 halt\
> 1 single user\
> 2 Full Multi-User mode (default)\
> 3-5 Same as 2\
> 6 Reboot

# File system
* `/bin/` binary
* `/boot/` files where kernels needs to boot, bootloader stays here
* `/usr/` universal system resources

## FS References
1. [Linux File System Youtube video 1](https://www.youtube.com/watch?v=mHB0Z-HUauo)
2. [Web source 1](https://www.thegeekstuff.com/2011/02/linux-boot-process/)
3. [Web source 2](http://www.debianadmin.com/the-lniux-boot-process-explained.html)