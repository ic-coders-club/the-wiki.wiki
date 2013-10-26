[gdb](http://www.gnu.org/software/gdb/) is an incredibly powerful debugging tool. It allows you to step through your code line by line, check/set variable values, set break points, ... 

###Tutorial
__This tutorial is a very good starting point: http://www.unknownroad.com/rtfm/gdbtut/gdbtoc.html__


### QuickStart
1. Compile your code:  Make sure you use the `-g` option for gcc (assuming this is c++ being compiled with gcc).
2. Load the program into gdb: `gdb some_program`
3. In the interactive gdb session, type: `run`.  Your program will now be running.
4. Quit the program by using `CTRL-D`, or typing `quit`.

### Useful Commands
* `run <program-arguments>` - Pass `<program-arguments>` to the program being called in gdb.
* `backtrace` aka `bt` - Print the backtrace (useful after hitting a seg fault)
* `info locals` - Displays the local variables and their values currently in scope.
* `call FUNCTION()` - Calls the function called `FUNCTION`.
*  `break <file-name>:<line-number>` or `break <function-name>` - Define breakpoints
* `info breakpoints` - Displays the currently set breakpoints.
* `watch <variable-name>` - See where the variable is changed
* `frame <id>` - Move to frame <id> as indicated by `backtrace`