_an instrumentation framework for building dynamic analysis tools_

Designed to help debug memory, cache and threading errors through run time analysis of your executables.
The default tool is Memcheck - the one most commonly used and perfect for finding Segfaults!

### Links
* The Valgrind home page. Where else would you start? http://valgrind.org/
* Possibly more useful - a Quick Start Guide: http://valgrind.org/docs/manual/QuickStart.html

### Hints and Tips
* Don't use Memcheck with python! It is possible but it involves recompiling the python binaries with different options, and a suppression file with to clean up the errors. Python runs _everything_ on the heap and does not use the standard _new_ or _delete_ functions, hence Valgrind struggles to track the memory usage.
* There are multiple tools within Valgrind. Give 'em a go! ( Memcheck, Cachegrind, Callgrind, Massif, Helgrind, DRD)