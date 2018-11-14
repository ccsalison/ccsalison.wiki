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
* File creation `cat > <file>`
* `cat <file1> > <file2>`
`>` std output of <file1> is directed to <file2> aka copy content of <file1> into <file2>

* `cat <file3> >> <file4>`\
`>>` appends content of <file3> at the end of <file4>