Documentation
=============

### Web

-   <http://docs.python.org/tut/>
-   <https://developers.google.com/edu/python/introduction?hl=en>
    (tutorial + exercises)
-   <http://www.python-course.eu>
-   <http://www.learnpython.org> (with online code execution)
-   <https://pythonprogramming.net>

### Learning platforms

-   [Programming Foundations with Python Learn Object-Oriented
    Programming](https://www.udacity.com/course/programming-foundations-with-python--ud036)
    (7 weeks)
-   [Code Academy](https://www.codecademy.com/learn/python) (13 hours)

### Youtube

-   [Python Beginner
    Tutorial](https://www.youtube.com/watch?v=cpPG0bKHYKc) (For
    Absolute Beginners) (4 parts)
-   [Google Python Class](https://www.youtube.com/watch?v=tKTZoB2Vjuk)
    (7 X 30 minutes)
-   [Zero to Hero with
    Python](https://www.youtube.com/watch?v=9uq3w6JJS00) (11 hours)

### Books

-   [*Learn Python the hard
    way*](http://learnpythonthehardway.org/book/), Z.A. Shaw, 2013
-   *Learning Python*, 5th Edition, M. Lutz, 2013
-   *Python Programming: An Introduction to Computer Science*, J.M.
    Zelle, 2002

Complete list: <https://wiki.python.org/moin/PythonBooks>

Installation
============

General python
--------------

Depends mainly on the Operating System and on the user ability.

### Hard way

Download source and compile: <https://www.python.org/downloads/>

For Python 3.6.0:

```bash
./configure --enable-optimizations
make 
make test
sudo make install
```

Note that the *make* step can take a while.

### Normal way

Use installer or package manager

-   [Windows](https://www.python.org/downloads/windows/)
-   [Mac OS](https://www.python.org/downloads/mac-osx/)
-   Linux: package manager:

python2.x and python2.x-dev packages

### Easy way

Python distributions such as:

-   [Anaconda](https://www.continuum.io/downloads) (free)
-   [Enthought Canopy](https://www.enthought.com/products/canopy/) (free
    and commercial)
-   [Python(x,y)](http://python-xy.github.io/) (free, Windows only)

among other possibilities.

Modules
-------

Example: [SciPy](http://www.scipy.org/): mathematics, science, and
engineering

### Easy way

Windows, Linux, Mac: use Scientific Python distribution

### Intermediate

-   Linux: package manager
-   Mac: [MacPorts](https://www.macports.org/),
    [Homebrew](http://brew.sh/)

### Harder

Build from source

`python setup.py install`

### General

-   Use [pip](https://pypi.python.org/pypi/pip) tool whenever
    possible
-   Use virtualenv (virtual environment) to deal with different versions
    of packages
-   Avoid mixing installation methods within a given machine

Using pip to manage modules
---------------------------

*pip* = recommended tool for installing Python packages

### Installation

-   Included in recent Python version
-   Otherwise: download and run
    get-pip.py (https://pip.pypa.io/en/stable/installing/#install-pip)

`python get-pip.py`

### Usage

See the full [documentation for pip](https://pip.pypa.io/en/stable/). A
few basic examples:

-   Install latest version + dependencies:

`pip install PackageName`

-   Specify exact version:

`pip install PackageName==x.y.z`

-   Specify minimum version:

`pip install 'Package>=x.y.z'`

-   Uninstall packages:

`pip uninstall`

-   List installed packages:

`pip list`

Example of output:

```bash
aptoncd (0.1.98-bzr117-1.2)
...
xhtml2pdf (0.0.6)
zope.interface (3.6.1)
```

-   Output installed packages in requirements format:

`pip freeze`

Example of output:

```bash
aptoncd===0.1.98-bzr117-1.2
...
zope.interface==3.6.1
```


-   Show information about installed packages:

`pip show numpy`

will return something like:

```bash
---`
Metadata-Version: 2.0
Name: numpy
Version: 1.11.1
Summary: NumPy: array processing for numbers, strings, records, and objects.
Home-page: `[`http://www.numpy.org`](http://www.numpy.org)
```

Useful modules
==============

Science and numeric
-------------------

-   [numpy](http://www.numpy.org/): scientific computing,
-   [scipy](http://scipy.org/scipylib/index.html): scientific and
    technical computing.

Data analysis
-------------

-   [pandas](http://pandas.pydata.org/): data structures and data
    analysis tools.

Graphical User Interface
------------------------

-   Tkinter

Plotting
--------

-   [matplotlib](http://matplotlib.org/): 2D plotting library,
-   [bokeh](http://bokeh.pydata.org/en/latest/): interactive
    visualisation,
-   [plotly](https://plot.ly/python/): browser-based plotting and
    analytics platform,
-   [Basemap toolkit](http://matplotlib.org/basemap/): library for
    plotting 2D data on maps.

For notebooks
-------------

-   [ndime](https://github.com/jupyter/nbdime): Notebook Diff and Merge
    tools

Running python code
===================

Bash
----

Edit, then run in a shell:
```bash
python mycode.py
```

or if the *shebang* \#!/usr/bin/python is present at the 1st line
```bash
mycode.py
```

Interactive python
------------------

[ipython](http://ipython.org/) provides auto-completion, exploring
objects, ... And the so-called [*magic*
functions](https://ipython.org/ipython-doc/3/interactive/magics.html):

-   %run: Run the named file inside IPython as a program
-   %timeit: Time execution of a Python statement or expression
-   %who: Print all interactive variables, with some minimal formatting

Integrated Development Environments (IDE)
-----------------------------------------

Editor + build automation tools + debugger

-   [Atom](https://atom.io/)
-   [Eclipse](https://eclipse.org/downloads/)
-   [PyCharm](https://www.jetbrains.com/pycharm/)

Complete list: <https://wiki.python.org/moin/PythonEditors>

Virtual environments (venv)
---------------------------

**Goal:** to keep the dependencies required by different projects in
separate places:     
http://docs.python-guide.org/en/latest/dev/virtualenvs/

### Installation

See <https://virtualenvwrapper.readthedocs.io/en/latest/install.html>
for details

-   Install modules

```bash
pip install virtualenv
pip install virtualenvwrapper
```

-   Create a directory where the environments will be stored

`mkdir ~/Envs`

-   Assign the variable WORKON\_HOME, PROJECT\_HOME and source
    virtualenvwrapper.sh
```bash
export WORKON_HOME=/home/ctroupin/Software/Python/Envs
export PROJECT_HOME=/home/ctroupin/Projects/Python
source /usr/local/bin/virtualenvwrapper.sh
```
These 3 lines can be added in the *.bashrc* file.

### Removal

If you have virtualenvwrapper installed:

`rmvirtualenv`

otherwise remove recursively the folder containing the environment.

### venv usage

-   First, create a new environment

`mkvirtualenv Diva`

You know that you are inside the environment because of the *(Diva)*
written before your username:

`(Diva) ctroupin@gher13 ~ $`

-   To close the session:

`deactivate`

-   To work on a given environment, no need to create it, just type:

`workon Diva`

### venv with different python versions

One can specify the python version using the **-p** flag of
*mkvirtualenv*, for example:

`mkvirtualenv -p python3.6 Diva-python3.6`

### Configure matplotlib with virtualenv

The file **matplotlibrc** can be edited in order to customize the
plots:\
<http://matplotlib.org/users/customizing.html>

To find its location:

```python
import matplotlib
`matplotlib.matplotlib_fname()
```
If you work with a virtual environment, there is an additional file
located in

`${ENVDIR}/lib/python3.6/site-packages/matplotlib/mpl-data`

where ENVDIR is the path to the main directory of the environment.

[Jupyter notebooks](Jupyter_notebooks "wikilink")
-------------------------------------------------

Web application that allows you to create and share documents that
contain live code, equations, visualizations and explanatory text.

Troubleshooting
===============

Install QT4 with python 3
-------------------------

Error message:

```bash
...
from PyQt4 import QtCore, QtGui
ModuleNotFoundError: No module named 'PyQt4'

Follow instructions from:\
<http://stackoverflow.com/questions/7942887/how-to-configure-pyqt4-for-python-3-in-ubuntu>

Install mpl\_toolkits in virtualenv
-----------------------------------

Sometimes it is not possible to install via pip, in these cases one has
to resort to other methods.\
<https://gist.github.com/yosemitebandit/91b4143ffad899aebef8>

Other Python tools
==================

[Django](Django "wikilink")
---------------------------