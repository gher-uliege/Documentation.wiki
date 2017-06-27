General
-------

R is a free software environment for statistical computing and graphics.

Installation
------------

Get source from the *Comprehensive R Archive Network*
([CRAN](https://cran.r-project.org/)), then the perform usual steps:
```bash
./configure
make
(sudo) make install
```
**Note:** had to install *libpcre3-dev*.

Package managements
-------------------

The packages are available from   
<https://cran.r-project.org/web/packages/index.html>    
and the procedure is detailed here:    
<https://cran.r-project.org/doc/manuals/r-release/R-admin.html#Installing-packages>

To install:

```R
install.packages("ggplot2")
```
you will be asked to select:

-   a local directory where the package will be installed,
-   a mirror from which the package is downloaded.

### Search package

```R
help.search("ggplot2")
```

Tutorials
---------

-   R by example: <http://www.mayin.org/ajayshah/KB/R/>
-   R-bloggers: <https://www.r-bloggers.com/installing-r-packages/>
