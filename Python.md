Be aware that Python is constantly developing and some of the functions/packages mentioned here may not work on older versions of Python. In particular the default version installed on the HEP PC's is 2.4 and in some cases 2.6 (lx04). You can always check Python's [official website](http://www.python.org) for the latest versions if you wanted to install your own Python version locally.

### Useful functions
* [argparse](http://docs.python.org/2.7/library/argparse.html) for very great command line parsing (Need python 2.7 or greater)
* [optparse](http://docs.python.org/2.6/library/optparse.html) Similar to ArgParse, but works in 2.6 (as on lx04)
* [pprint](http://docs.python.org/2/library/pprint.html) to print e.g. dictionaries nicely

### Useful packages
* [pip](https://pypi.python.org/pypi/pip) very good package manager. Allows to install any of the packages below.
* [numpy](http://wiki.scipy.org/Tentative_NumPy_Tutorial), [scipy](http://www.scipy.org/), [matplotlib](http://matplotlib.org) go hand in hand an make your life easy if you want to do anything that involves arrays, data, potting, interpolation, probability distributions... In other words, these three packages turn python in to MATLAB.  
* [rootplot](https://pypi.python.org/pypi/rootplot) with the important module [`root2matplotlib`](http://pythonhosted.org/rootplot/root2matplotlib.html#module-root2matplotlib). [Click here for documentation](http://pythonhosted.org/rootplot/)

### Useful commands
* `dir(module_name)`  - list the contents of a module
* `len(object)` - return the length of a container
* `numpy.loadtxt('mytext.txt')` - for loading text files into numpy arrays. [Click here for documentation](http://docs.scipy.org/doc/numpy/reference/generated/numpy.loadtxt.html). Hint: use `usecols`  - option.

### Useful Links
* [the Python Package Index](https://pypi.python.org/pypi)
* [Python2 vs Python3](http://wiki.python.org/moin/Python2orPython3)
* [Difference between pylab and matplotlib](http://stackoverflow.com/questions/11469336/difference-pylab-and-pyplot)
* [Gallery of plots ](http://matplotlib.org/gallery.html).
* Very good [numpy tutorial](http://wiki.scipy.org/Tentative_NumPy_Tutorial)
* Python can be used as an interpreter for ROOT, instead of the standard CINT interpreter.  Although this fits less naturally with ROOT in some ways, you do gain the advantage of having a far far better interpreter to work with.  Well worth a look: [pyroot](http://root.cern.ch/drupal/content/pyroot)
* A superb site written specifically for scientists who programme, which uses Python to demonstrate the principles described [Software Carpentry](http://software-carpentry.org/)