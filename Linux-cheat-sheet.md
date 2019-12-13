# Frequently Used

## File manipulation
### Clear trailing spaces
`awk '{$1=$1};1' <filename>`

### Convert tabs to 4 spaces
`find <filename> -type f -exec sed -i 's/\t/    /g' {} \;`

### Finding Text Within Files
`grep <this_word> <this_file.txt>`

### Read from the file file.txt and output the tenth line to stdout.
`sed -n '10p' < file.txt`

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

* A command that will look for files with an extension "c", and has the occurrence of the string "apple" in it.

 `find ./ -name "*.c" | xargs grep –i "apple"`

# Linux terms library
* **Process with controlling terminal**\
With controlling terminal, process is able to tell kernel which process group is foreground process group (in same session). If there is a foreground process group for a terminal, we can control the foreground process group via the terminal, e.g., Ctrl-C/Ctrl-\ to terminate the foreground process group. (A terminal may have only one foreground process group, or may not have any. To put it precisely, a terminal can only be associated with one process session.)With controlling terminal, kernel is aware of where to deliver terminal-generated signal and terminal input if they are expected by someone. [[Source](https://unix.stackexchange.com/questions/404555/what-is-the-purpose-of-the-controlling-terminal)]
