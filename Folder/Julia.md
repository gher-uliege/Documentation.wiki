Home page: <http://julialang.org/>    
Source code: <https://github.com/JuliaLang/julia>

Installation
------------

### Proposed installation

Julia: <http://julialang.org/downloads/>

Anaconda: <https://www.continuum.io/downloads>

Then via

` Pkg.add("IJulia") `

etc in Julia add, via for example Pkg.add("Plots")

` IJulia, Plots, Interpolations, PyPlot`

### From source (only if you do not want the precompiled version mentioned above)

```bash
git clone git@github.com:JuliaLang/julia.git
git checkout release-0.5
make
```

-   release-0.5 may have to be adapted, according to the most recent
    stable version.
-   **make** can take a while (i.e., hours) to be completed.

You need to have a recent version of
[cmake](https://cmake.org/download/).

### Package management

-   Summary of the packages installed:

```julia
Pkg.status()
```

-   Summary, in dictionnary form:

```julia
Pkg.installed()
```

-   Add new:

```julia
Pkg.add(NewPackageName)
```

- Updating Julia itself (not a package):

```download binaries and install as usual in your OS.
Run in JULIA (not IJulia of Jupyter): Pkg.build("IJulia") or  Pkg.add("IJulia")

Then in IJulia Pkg.update()
```

-   Install from github:

```julia
Pkg.clone(URL);
Pkg.build(PackageName);
```

-   Get the latest versions of your packages (or a single package):

```julia
Pkg.update()
Pkg.update("package_name")
```

-   If you're working with different branches on github and you want to use a given branch:
```julia
Pkg.checkout("package_name","branch_name")
```

Running Julia
-------------

### Command line

Open a terminal and type

`julia`

now issue the Julia commands:

```julia
julia> exp(sin(pi))
1.0000000000000002
```

### Notebook

Check this page: <https://github.com/JuliaLang/IJulia.jl>

In terminal, start Julia then type

```julia
Pkg.add("IJulia")
```

Next time you launch a jupyter notebook, the Julia kernel corresponding
to your Julia version will appear. Other possibility: directly from
Julia terminal:

```julia
julia> using IJulia
julia> notebook()
```

### Without installing

Try https://www.juliabox.com/, to run Julia from your browser.

To use divand
-------------

If you want to use
[divand](https://github.com/gher-ulg/divand.jlhttps://github.com/gher-ulg/divand.jl)

```julia
Pkg.clone("https://github.com/gher-ulg/divand.jl")
```

or if you have a local working/development copy

```julia
Pkg.clone("divand")
```

Alex's introduction to Julia with Jupyter:    
<http://tinyurl.com/juliatut>

Recommanded packages
--------------------

General documentation for the packages:
<http://docs.julialang.org/en/release-0.4/manual/packages/>

-   [logging](https://github.com/kmsquire/Logging.jl)
-   [netCDF](https://github.com/JuliaGeo/NetCDF.jl)


Testing
-------

Addition information on [testing julia code](Julia-Testing).

Troubleshooting
---------------

### Using PyPlot

**Error message:**

```
The pyimport exception was: PyError (:PyImport_ImportModule) <type 'exceptions.ImportError'>
ImportError('No module named matplotlib',)
```

**Origin:** it seems Julia is looking for matplotlib in Python2.7. In my
case I had it installed only with Python3.6.

**Solution**:

`pip2.7 install matplotlib`
