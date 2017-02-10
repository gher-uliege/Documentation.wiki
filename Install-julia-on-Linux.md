
It is quite simple to install Julia, the programming language, but in order to be productive you probably need to installed several other packages. The instructions here were tested on Ubuntu 14.04.

# Python

First, adapt the environment variable `PATH`:

```bash
export PATH="$HOME/opt/julia-0.5.0/bin:$HOME/.local/bin:$PATH"
```

Install python and upgrade pip:

```bash
sudo apt-get install python3 python3-dev python3-pip libzmq-dev libffi-dev python3-tk
/usr/bin/pip3 install --user --upgrade pip
$HOME/.local/bin/pip3 install --user  packaging==16.0
```

* libzmq-dev for jupyter notebook
* libffi-dev: for carioffi required by matplotlib on python3

`pip3 --version` should return 9.0.1 (or higher).

Install matplotlib and jupyter:

```
pip3 install --user cairocffi
pip3 install --user matplotlib
pip3 install --user jupyter
```

Test the installation by entering these command in a python 3 shell (which you can start with the command `python3`):

```python
import matplotlib.pyplot
import jupyter
```

There should be no error.

## Configure matplotlib

In `$HOME/.local/lib/python3.4/site-packages/matplotlib/mpl-data/matplotlibrc`

```
backend      : GTK3Agg
```

If your backend is just `agg`, then your figures will not be visible.

# Julia

Here we install Julia in `~/opt/julia-0.5.0`:

```bash
mkdir ~/opt
cd ~/opt
wget https://julialang.s3.amazonaws.com/bin/linux/x64/0.5/julia-0.5.0-linux-x86_64.tar.gz
tar -xvf julia-0.5.0-linux-x86_64.tar.gz
mv julia-3c9d75391c julia-0.5.0
rm julia-0.5.0-linux-x86_64.tar.gz
```


Launch julia by issuing `~/opt/julia-0.5.0/bin/julia` and install the following additional packages:

```julia
Pkg.add("PyPlot")
Pkg.add("IJulia")
Pkg.add("NetCDF")
Pkg.add("MAT")

```

# Setup the environment

Add the following to your file `~/.bashrc` (create the file if it does not exist):

```bash
export PATH="$HOME/opt/julia-0.5.0/bin:$HOME/.local/bin:$PATH"
```

Assuming that you plan to put all your julia code in `~/Julia`, create a file `.juliarc.jl` with the following content:

```
cat > $HOME/.juliarc.jl <<EOF
ENV["PYTHON"] = "/usr/bin/python3"
ENV["JUPYTER"] = joinpath(ENV["HOME"],".local/bin/jupyter")
push!(LOAD_PATH, joinpath(ENV["HOME"],"Julia"))
EOF

julia --eval 'Pkg.init()'
julia --eval 'Pkg.add("IJulia")'
julia --eval 'Pkg.add("MAT")'
julia --eval 'Pkg.add("NetCDF")'
julia --eval 'Pkg.add("Interpolations")'
julia --eval 'Pkg.add("PyPlot")'
```

# Troubleshooting


* Installation for jupyter fails. Make sure to use python 3 instead of python 2 (and pip3 instead of pip2 or pip).

```
  File "/tmp/.../jinja2/jinja2/asyncfilters.py", line 7
    async def auto_to_seq(value):
            ^
SyntaxError: invalid syntax
```

* If you get the following error, may have forgotten to upgrade pip:

```
  File "/usr/bin/pip3", line 5, in <module>
    from pkg_resources import load_entry_point
  File "/home/aalvera/.local/lib/python3.4/site-packages/pkg_resources/__init__.py", line 70, in <module>
    import packaging.version
ImportError: No module named 'packaging'
```

For example pip version 1.5.4 (default on ubuntu 14.04) cannot install all the dependencies of `jupyter` (http://jupyter.readthedocs.io/en/latest/install.html)


* Downgrade the packaging package

```
File "/home/abarth/.local/lib/python3.4/site-packages/packaging/requirements.py", line 59, in <module>
    MARKER_EXPR = originalTextFor(MARKER_EXPR())("marker")
TypeError: __call__() missing 1 required positional argument: 'name'
```

<!--  LocalWords:  sudo dev libzmq libffi tk jupyter carioffi pyplot
 -->
<!--  LocalWords:  matplotlib cairocffi backend GTK Agg agg mkdir cd
 -->
<!--  LocalWords:  wget xvf mv julia PyPlot IJulia NetCDF bashrc EOF
 -->
<!--  LocalWords:  ENV joinpath eval init async SyntaxError ubuntu
 -->
<!--  LocalWords:  ImportError EXPR originalTextFor TypeError
 -->
