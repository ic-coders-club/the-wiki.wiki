## Commands
### Basic commands
* __`mv`__  - move files
* __`rm`__  - remove files
* __`cp`__  - copy files
* __`ln`__  - create links ("shortcuts" in windows speak), best used with -s flag
* __`ls`__  - list directory contents
* __`tar`__ - create tar archive
* __`top`__ - list of currently running processes, cpu usage, etc
* __`time`__ - prefix any command with this to see how long it takes to run
* __`screen`__ - allows job persistence after log out 
* __`kill`__ - kill a process, use -9 flag if it resists you
* __`pushd, popd, dirs`__  
* __`cd (-)`__  - change directory, - flag moves to previous directory
* __`echo`__  - print to screen, good for use with environment variables
* __`ctrl-r`__
* __`ctrl-c`__ - kill the current process
* __`ctrl-z`__ - move the current process to the background

### Viewing files
* __`cat`__  - print file to screen
* __`less`__ - print file to screen 
* __`vim`__  - file editor
* __`gv`__  
* __`a2ps`__  
* __`head`__  
* __`tail`__  - monitor a file, printing additions to screen in real time

### Networking
* __`ssh`__ - ssh shell
* __`scp`__ - secure shell copy
* __`wget`__ - pull a file from a url
* __`users`__ - list currents users logged in to a machine
* __`finger`__ - display information about a user
* __`ping`__ - check a connection to a remote machine
* __`netstat`__ - display a list of current network connections

### Advanced commands, techniques
* __`grep`__  - search for text in a file
* __[`sed`](sed)__  - command driven text editor
* __`touch`__  
* __`find`__  - find files matching a pattern
* __`piping, tee, /dev/null`__  
* __`for ...; do ...; done`__  
* __`if ...; then ...; fi`__  
* __`cut`__  
* __`sort`__  
* __`uniq`__  
* __`paste`__  
* __`split`__  
* __`wc`__  
* __`od`__ 
* __` gs -dNOPAUSE -sDEVICE=pdfwrite -sOUTPUTFILE=combinedpdf.pdf -dBATCH 1.pdf 2.pdf 3.pdf`__ - combine multiple pdfs into one using ghostscript
