[gdb](http://www.gnu.org/software/gdb/) is an incredibly powerful debugging tool. It allows you to step through your code line by line, check/set variable values, set break points, ... 

###Tutorial
[This](http://www.unknownroad.com/rtfm/gdbtut/gdbtoc.html) tutorial is a very good starting point. 

### QuickStart
1. Compile your code:  Make sure you use the `-g` option for gcc (assuming this is c++ being compiled with gcc).
2. Load the program into gdb: `gdb some_program`
3. In the interactive gdb session, type: `run`.  Your program will now be running.
4. Quit the program by using `CTRL-D`, or typing `quit`.

### Useful Commands
* `run [PROGRAM-ARGUMENTS]` - Pass PROGRAM-ARGUMENTS to the program being called in gdb.
* `info local` - displays the local variables and their values currently in scope.
* `call FUNCTION()` - Calls the function called `FUNCTION`.
*  `break` - Define breakpoints
* `info breakpoints` - Displays the currently set breakpoints.
* `watch FUNCTION()` - 
* `frame ID` - 

###Links
* [This](http://www.unknownroad.com/rtfm/gdbtut/gdbtoc.html) tutorial is a very good starting point
