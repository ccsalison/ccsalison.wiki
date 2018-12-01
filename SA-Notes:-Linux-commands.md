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