### Important Files
When Bash is started several files are 'sourced'.  By placing commands in these files, the Bash environment ca be modified to your own desires more easily.  These files are normally located in the `$HOME` directory of each account. The important files are:
* `.bash_profile` - Sourced after each login.
* `.bashrc` - Sourced by each new interactive shell.
* `.inputrc` - Loaded for each interactive shell, by the `bind` command.

### Tips for customisation
__.bashrc tips__
* `alias` - can be used to create shortcut commands, or for automatically setting useful options for a common command.  For example: `alias vim='vim -O'` will make vim open multiple files in vertical splits as opposed the default horizontal splits.  Aliases are best placed in the `.bashrc` file.
Some very handy aliases that most people include are to prevent over-writing or deleting files by mistake.  Do this by aliasing in the `-i` option for rm, cp and mv:
```bash
alias rm="rm -i"
alias mv="mv -i"
alias cp="cp -i"
```
* Function definitions - For more complex commands that want to handle arguments, you can place function definitions in the .bashrc file to achieve this.
* Shell options: built-in bash shell options can be set using `shopt -s OPTION`.  See <http://wiki.bash-hackers.org/internals/shell_options> for a good list.  To view the current value of any variable, `echo $VARIABLE` will show it.  My favourites include:
  - `extglob` - allows negative globbing so `ls !(*.cpp)` will list all files that don't have `.cpp` as their extension.
 - `globstar` - allow recursive globbing. (ONLY FROM Bash >4.0 => Lx04).  With this option, `ls **` will list all files in both the current directory and all subdirectories. See <http://www.linuxjournal.com/content/globstar-new-bash-globbing-option> for more.
* Environment variables - Many aspects of Bash and Linux use variables to control their behaviour.  These should be 'export'ed from the .bashrc file.  Here are some commonly used variables:
  - `PS1` - determines how the bash prompt appears.  See <http://linuxconfig.org/bash-prompt-basics> for more info.
  - `PROMPT_COMMAND` - Use this to set commands that are executed after each command.
  - `EDITOR` - Many programs use this variable to determine which editor should be opened if a message or file is required.  For example: `EDITOR=vim` will, amongst other things, tell git to open `vim` for me to add a message for each commit.
  - `PATH` - Controls the way commands are found.  Contains a colon separated list of all directories that contain executables.  If you customise this list, the usual approach is to prepend your additions to the existing one via: `export PATH="my_addition:$PATH"`.  This forces bash to search your additions for commands before looking in the default areas.
  - `HISTIGNORE` - Control what commands are ignored from the history file.  Eg: `HISTIGNORE='ls:exit'` will tell bash not to add `ls` or `exit` commands to the history.
  - `HISTCONTROL` - Allows extended options when handling history.  For example: `HISTCONTROL="ignoredups"` will prevent consecutively repeated, identical commands from being added to the history.  See <http://aplawrence.com/Linux/bash_history.html> for more.

__.inputrc tips__

Adding commands to the inputrc file allows you to make command line navigation much easier.  See <http://unix.stackexchange.com/questions/24132/what-is-the-general-format-of-keyname-for-key-bindings-in-inputrc-file#24133> and <https://code.google.com/p/iterm2/wiki/Keybindings#External_resources> for more info.
Useful commands to add to an .inputrc file:
* Jump words left and right:
```
"\e[5C": forward-word
"\e[5D": backward-word
```
* Search up and down through history:
```
"\e[A": history-search-backward
"\e[B": history-search-forward
```
