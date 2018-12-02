# OS vs kernel
The operating system is the software package that communicates directly to the hardware and our application. The kernel is the lowest level of the operating system. The kernel is the main part of the operating system and is responsible for translating the command into something that can be understood by the computer.
![](https://image.slidesharecdn.com/m-161223111705/95/mca-sem-ii-operating-systems-41-638.jpg?cb=1482491849)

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

# Shell
![](https://cdn-images-1.medium.com/max/600/1*zEv6mAa2wzHnz4a5uWW4gw.png)
**The kernel** is a program that controls all other programs on the computer, talking to the hardware and software, highly involved in resource management.

## What happens in the background when you type `ls -l` and `ENTER` in the keyboard?
1. shell reads the command `ls -l` from the `getline()` function's STDIN
2. shell checks if `ls` is an alias, then replaces it with its value; if not, checks if the word is a build-in command
**Env is copied and passed to new process**
3. look for program file of the command where all the executable files are in the system, specifically `$PATH` variable (is a list of directories the shell searches every time a command is entered), using `=` as a _delimiter_ like comma separating elements (try `printenv`)
4. once the `$PATH` is identified, all the directories in `$PATH` are tokenized, parsed further using ‘:’ as a delimiter
5. `ls` binary exe file will be located in the `/usr` directory as in `/usr/bin`
6. to execute it, 3 system calls are made: `fork`, `execve`, `wait`
* `fork` duplicate child process from (shell) parent process
* `execve` does 3 things
  * stops parent
  * load up new program
  * starts (new program) `.execve()` replacing defining parts of the child's memory stack with the new stuff loaded from the `ls` executable `execve(“/bin/ls”, {“ls” or “/bin/ls”, “-l”, NULL}, NULL);` = `/bin/ls -l` by tokenizing the line
* parent process continues to do other things, including keeping track of its children, using system call `wait()`, if executable bin DNE, error will be printed
7. `ls -l` executed, shell execute shutdown commands, frees up memory, exits, and re-prompts the user for input

# References
1. [Kernel Linux File System Youtube video 1](https://www.youtube.com/watch?v=mHB0Z-HUauo)
2. [Kernel Web source 1](https://www.thegeekstuff.com/2011/02/linux-boot-process/)
3. [Kernel Web source 2](http://www.debianadmin.com/the-lniux-boot-process-explained.html)
4. [Shell Web source 1](https://medium.com/meatandmachines/what-really-happens-when-you-type-ls-l-in-the-shell-a8914950fd73)