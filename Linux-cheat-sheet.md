# Frequently Used

## File manipulation
### Clear trailing spaces
`awk '{$1=$1};1' <filename>`

### Convert tabs to 4 spaces
`find <filename> -type f -exec sed -i 's/\t/    /g' {} \;`

### Finding Text Within Files
`grep <this_word> <this_file.txt>`

## System
### Check disk space
`df -h .`
> `-h` human readable

### Device or resource busy
`lsof +D <path>`\
`kill <job ID>`

### Transferring file from a server to another server
1. Tar the file to compress\
`tar -cvf foo.tar <path to the folder I want to tar>`
2. Transfer file with SCP\
`scp foo.tar xxxx1234.xxxx.com:<directory in destination server you want to save the file in>`

### grep with highlight
`ag debug --verilog` find debug keyword in verilog or .sv files

### Sort with unique
`sort -u allerrors.rules.txt`

### Recover files with snapshot
`cd .snapshot`

### Unzip a gz file
`gunzip <file>`

### Symbolic/soft link
`ln -s {target-filename} {symbolic-filename}`

### Updating symbolic link
`ln -sfn <destination> <source>`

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