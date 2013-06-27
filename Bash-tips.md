### Installing code to the home directory

In many cases a BASH / Unix user will be connecting to a remote server to which they do not have root access.  What if there is some code you want to install but you don't have write access to /usr/bin, etc?  An effective way to deal with this is to install code into the home directory instead.

- Create the following directories in the home directory:
  * bin
  * lib
  * include
- Make a directory to hold the new software, located on some suitably large disk
- Unix code which is built from source often follows the same build steps: 
  * run a configure script ```./configure```
  * run ```make -jX``` where X is the number of cores or cpu threads at your disposal
  * run ```make install```
- In order to install specifically to the home directory simply add a flag to the configure script ```./configure --prefix=/home/username/``` with the obvious substitution.  ```make install``` will then put links to the executables in the bin directory made earlier, libraries in the lib directory, and header files in the include directory. NB: Many build scripts work this way but not all, check with the code's documentation first. 
-  Lastly, we need to tell BASH to search in the directories when looking for executables and libraries. .bashrc in the home directory is the file used by BASH to set up the shell environment. Add the following lines at the bottom of the .bashrc file:
  * ```export PATH=${HOME}/bin:${PATH}```
  * ```export LD_LIBRARY_PATH=${HOME}/lib:${LD_LIBRARY_PATH}```
 
 These may need enclosing ```if``` - ```fi``` statements if they are previously unset.

Test by sourcing the .bashrc then typing the name of the code's executable.

A good example of this procedure can be found when installing ROOT from source.