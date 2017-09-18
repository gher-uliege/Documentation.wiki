General
-------

[Jupyter](http://jupyter.org/) notebooks are open-source web
applications that allows you to create and share documents that contain

-   live code,
-   equations,
-   visualizations and
-   explanatory text.

A similar tool is [beaker](beaker "wikilink"), which allows user to have
different languages inside the same document.   
Let's keep an eye on it!

Installation
------------

### Prerequisite

Python has to be installed on the machine.

### Procedure

-   Easy way: use [Anaconda](https://docs.continuum.io/anaconda/)
-   Other way: pip tool:

```bash
pip3 install --upgrade pip
pip3 install jupyter
```

Add new Kernels
---------------

-   [python3](https://ipython.readthedocs.io/en/latest/install/kernel_install.html#kernels-for-python-2-and-3):

1.  Install python3
2.  Install jupyter using pip:

`sudo -H pip3.6 install jupyter`

where the flag **-H** requests that the security policy set the HOME
environment variable to the home directory specified by the target
user's password database entry. If you don't have sudo privileges:

`pip install --user jupyter `

-   [kernels for different
    environments](https://ipython.readthedocs.io/en/latest/install/kernel_install.html#kernels-for-different-environments):
    there are many available kernels (Julia, Matlab, Octave, ... Bash),
    see <https://github.com/jupyter/jupyter/wiki/Jupyter-kernels>\

### Bash

```
pip install bash_kernel
python -m bash_kernel.install
```

### Julia

In a julia session, type:

```julia
julia> Pkg.add("IJulia")
```
then open a notebook:
```bash
jupyter-notebook
```
If you need to install different versions of julia (e.g., 0.5.1 and 0.6.0) in the notebook, simply run the previous command in different julia session.
and select the Julia Kernel.

### R

In R (assumed it's already installed):

```R
install.packages(c('repr', 'IRdisplay', 'evaluate', 'crayon', 'pbdZMQ', 'devtools', 'uuid', 'digest'))
devtools::install_github('IRkernel/IRkernel')
IRkernel::installspec()
```

![jupyter-r](https://user-images.githubusercontent.com/11868914/27576545-a8bc4d46-5b1d-11e7-96f4-0391d762447f.png)

**Source:** <https://irkernel.github.io/installation/>

### Python with virtualenv

Use the following commands with the obvious substitutions of *env_name*
and *Display_name*:

```bash
workon env_name
pip install ipykernel
python -m ipykernel install --user --name env_name --display-name "Display_name"
```

then restart jupyter-notebook. The new Kernel should be visible in the
list.  
**Source:**
<http://stackoverflow.com/questions/37891550/jupyter-notebook-running-kernel-in-different-env>

### Python interface with Julia

```bash
cd ~/.julia/v0.6/Conda/deps/usr/bin
pip install ipykernel
python2.7 -m ipykernel install --user --name 'pythonjulia' --display-name "python-julia"
```
The last command should return
```bash
Installed kernelspec pythonjulia in /home/ctroupin/.local/share/jupyter/kernels/pythonjulia
```
and the new kernel is available when you open a notebook.


Export notebooks
----------------

Can be exported in various formats directly from the environment.

### Generate presentation

Output: HTML slideshow

-   In **View | Cell toolbar**, select **Slideshow** (see image below)

![notebooks_slide](https://user-images.githubusercontent.com/11868914/27576582-c5756c4c-5b1d-11e7-80ff-06a19e6488b1.png)

-   For each cell of the notebook, select the desired type

![slideshow](https://user-images.githubusercontent.com/11868914/27576624-e9369a84-5b1d-11e7-91aa-da659ef7f2e8.png)

-   In a terminal, type

```bash
jupyter nbconvert your_slides.ipynb --to slides --post serve
```

-   It will open a web-server on port 8000 and your web-browser with the slides. If the port is already used, you can specify an alternative port.

```bash
jupyter nbconvert your_slides.ipynb --to slides --ServePostProcessor.port=8001 --post serve
```


**Source:**
* <http://www.damian.oquanta.info/posts/make-your-slides-with-ipython.html>
* https://github.com/jupyter/nbconvert/issues/102

Configuration
-------------

### Plots

Usually matplotlib reads a file called matplotlibrc to know the
parameters for the plot (see
<http://matplotlib.org/users/customizing.html> for details).\
However, when one uses a notebook, there is also a file inside
ipykernel/pylab/config.py that overrides the initial values for some of
the parameters when the command

`%matplotlib `

is issued.

Note that such a `config.py` file exists for each kernel and virtual
environment. For example:

```bash
/usr/local/lib/python3.6/site-packages/ipykernel/pylab/config.py`
${HOME}/.julia/v0.5/Conda/deps/usr/pkgs/ipykernel-4.5.2-py27_0/lib/python2.7/site-packages/ipykernel/pylab/config.py`
${HOME}/.julia/v0.5/Conda/deps/usr/lib/python2.7/site-packages/ipykernel/pylab/config.py`
```

Source:
<http://stackoverflow.com/questions/42656668/matplotlibrc-rcparams-modified-for-jupyter-inline-plots>


<!--  LocalWords:  Jupyter wikilink jupyter sudo Matlab julia IJulia
 -->
<!--  LocalWords:  repr IRdisplay pbdZMQ devtools uuid IRkernel env
 -->
<!--  LocalWords:  virtualenv workon ipykernel cd pythonjulia ipynb
 -->
<!--  LocalWords:  kernelspec slideshow nbconvert ServePostProcessor
 -->
<!--  LocalWords:  matplotlib matplotlibrc config py
 -->
