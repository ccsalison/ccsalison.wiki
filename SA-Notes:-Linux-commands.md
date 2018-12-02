# System Admin Use

## Cat command
* default: std output of file content to CLI
* File creation `cat > <file>`
* `cat <file1> > <file2>`\
`>` std output of <file1> is directed to <file2> aka copy content of <file1> into <file2>
* `cat >> <file>`\
Whatever that was input by user after hitting ENTER, will be append to the end of <file>.
* `cat <file3> >> <file4>`\
`>>` appends content of <file3> at the end of <file4>

## MISC

### `more` vs `less`
* `more` forward movement viewing of file but `less` supports both forward and backward viewing movement.
* `less` doesn't read entire input file before starting. Hence, `less` start up faster than `vi` for large input files.
* However, SPACE goes forward screenful, and b goes backward screenful.

### Check disk space
`df -h .`
> `-h` human readable

### History
`history` or look up `.history` file

### uname
* prints system information
* `-a` prints `-s`(Kernel name), `-n`(nodename), `-r`(kernel release), `v`(kernel version), `-m`(machine hardware name), `-p`, `-i`, `-o`(OS name)\
* `-r` prints kernel release

### ps
* process status with std output
* `ps aux` complete information about the process
> `-a` list processes of all users except group leaders\
> `-u` detail info of each process\
> `-x` process that no controlling terminal, ie. daemon\

### pstree
* display processes/`ps` in tree format

### bg
* prints background job(s)\
* `%1` specifies job want to run in background

### fg
* prints foreground job(s)\
* %job_id in integer bring that job to foreground, ie. `fg 1`

### jobs
* list jobs that are currently running or suspended in the background

### top
* displays dynamic real-time view of running system

### passwd
* change password information

### xlock
* lock server until password being key in

### chown
* change owner

### chmod
* change each file mode

### grep (globally search a regex and print)
* case sensitive
* searching a pattern within a file

### find
* search for files and directories at system level

### lsof (list of open files)

### telnet
* command used for interactive communication with another host using TELNET  protocol
* default port number 23

### man -k
`apropos` 

### More lookup commands
`which` `whereis` `locate` `findutils`

### wget
* non-interactive network downloader

### apt-get
* APT package util

### ls
* has all alphabets as parameter except j,e,y

### curl
* tool to transfer data from/to a server using one of the supported protocols

### netstat
* print network connections, routing tables, interface statistics, masquerade connections, and multicast memberships
* network socket, listening, ports, 
> `-t` TCP
> `-u` UDP
> `-l` only listening sockets

### watch 
* execute program periodically, showing output fullscreen, `-n` for intervals in seconds

### free
* display amount of free and used memory in the system

### kill9
* forcefully kill

### pgrep, pkill
* look up or signal processes based on name and other attributes

### kill vs killall
* `kill` kill process with PID
* `killall` kill process with name

### ifconfig
* interface config
* eth0: ethernet
* lo: loopback
* Flg
> B = A broadcast address has been set.\
> L = This interface is a loopback device.\
> M = Supports multicast\
> O = ARP is turned off for this interface.\
> P = This is a point-to-point connection.\
> R = Interface is running.\
> U = Interface is up.

### ip addr show
* newer version of `ifconfig`

### man
* see who's log on

### uptime
* tell how long the system has been running

### tty
* print the file name of the terminal connected to standard input

# Piping
### bc/expr
* basic calculator

### wc
* word count

### fuser
* identify processes using files or sockets *(ipv4/6)

### du -sh <directory name>
* check size of directory's contents on disk
> `-h`: human readable
> `-s`: separate directories

# MISC
1. What alphabets(s) is/are not parameter for `ls`? \
e,j,y

2. What's my system default page size?
`getconf PAGESIZE`

3. `ipconfig -s` = `netstat -i`


# Good references
[netstat](http://www.tldp.org/LDP/nag2/x-087-2-iface.netstat.html)