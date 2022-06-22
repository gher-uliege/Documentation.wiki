Welcome to the GHER documentation wiki!

## GHER software tools

### Interpolation

-   [DINEOF](https://github.com/aida-alvera/DINEOF) (Data Interpolating Empirical Orthogonal
    Functions): a tool for removing missing data in geophysical data
    sets
-   [DIVA](https://github.com/gher-ulg/DIVA) (Data-Interpolating Variational Analysis): a
    spatial interpolation software
-   [DINCAE](https://github.com/gher-ulg/DINCAE.jl) DINCAE (Data-Interpolating Convolutional Auto-Encoder)
is a neural network to reconstruct missing data in satellite observations.

### Data assimilation

-   [Ocean Assimilation Kit](Ocean_Assimilation_Kit "wikilink"): tool
    kit for ensemble and reduced-order assimilation
-   [Weakly Constrained Ensembles](WCE "wikilink") Method to create
    dynamically constrained ensemble perturbation for ensemble forecasts
    and data assimilation.

### Toolboxes

-   Toolboxes and packages developped by the GHER are available at: https://github.com/gher-ulg/
-   [Octave-netcdf](Octave-netcdf "wikilink"), a NetCDF interface for
    Octave
-   optiminterp, [Optimal interpolation Fortran module with Octave
    interface](Optimal_interpolation_Fortran_module_with_Octave_interface "wikilink")
-   [Filtering inertia-gravity](Filtering_inertia-gravity "wikilink")
    waves from the initial conditions of the linear shallow water
    equations
-   [Matlab/Octave scripts](Matlab/Octave_scripts "wikilink"):
    read/write GHER format + commands for figures.


### Ocean Model

-   [GHER3D](GHER3D "wikilink") Three dimensional primitive equation
    model

## Programming resources

### Julia

- [Short guide on Julia](Julia "wikilink")
- [Julia on CECI-HPC clusters](Julia-CECI-HPC "wikilink")
- [Testing of Julia code](Julia-Testing "wikilink")

### Python

-   [Python](Python "wikilink"): an object-oriented,
    multi-purpose language.
-   [matplotlib](matplotlib  "wikilink")

### Solvers 

Solvers for Ax = b where A is symmetric and positive definite.

Methods
* (preconditioned) conjugate gradient
* Cholesky decomposition
* Multigrid method

Software

* [MUMPS](http://mumps.enseeiht.fr/)
* SuiteSparse
* PETSc
 
### Others

-   [Octave](Octave "wikilink"): high-level interpreted language for
    scientific computing.
-   [JavaScript](JavaScript "wikilink"): dynamic programming language.
-   [R](R "wikilink"): statistical computing and graphic.
-   [Tcl/Tk](Tcl/Tk "wikilink"): a scripting language for GUIs
    (among others).




## Other software tools

Another set of tools useful in oceanography and numerical modeling.


### Version control systems

-   [git](https://github.com/gher-ulg/Documentation/wiki/Git), a distributed version control system
-   [Subversion](Subversion "wikilink") (SVN), a version control system

### Editors and word processors

-   [LaTeX](LaTeX "wikilink"), a document preparation system.
-   [Pandoc](http://pandoc.org/), a universal document converter.

### Presentations

-   [Impress](https://github.com/bartaz/impress.js/): a javascript tool
    for presentations *à la* Prezi, but needs editing of hml5/css pages.
    Install on your machine if you want to be able to make
    presentations off-line.

### Linux

-   [Linux tips](Linux_tips "wikilink"): useful commands for particular
    tasks in Linux
-   [Debugging in LINUX/UNIX](Debugging_in_LINUX/UNIX "wikilink")
-   [Debugging in Matlab/Octave](Debugging_in_Matlab/Octave "wikilink")
-   [Advanced Bash-Scripting Guide](http://tldp.org/LDP/abs/html/)

### Cloud storage and large file exchange

-   [Google drive](http://drive.google.com/): useful when several simultaneous editors.
-   [DOX](https://dox.ulg.ac.be/index.php/login): storage service for the ULg staff. 
-   [Dropbox](https://www.dropbox.com): useful when having to share very large files, or to make a backup. 
-   [ULg merci](https://edc.ulg.ac.be/merci/upload.pl): in-house service; login necessary; especially useful for messages involving very large files.

### Remote access and desktop virtualization

-   [XMing](http://www.straightrunning.com/XmingNotes/): open-source
    alternative to x-win, remote x-windows over ssh
-   [NXclient](http://www.nomachine.com/download.php): quicker than SSH,
    no need to have XWin, session management
-   [OPeNDAP](http://opendap.org/) [How to use
    OPeNDAP](How_to_use_OPeNDAP "wikilink")
-   [Xvfb](Xvfb "wikilink") virtual X server

**Note:** if keyboard problem (e.g., azerty vs. qwerty), type

`setxkbmap be`

(where 'be' has to be changed accordingly to your keyboard)

You may also need to type

`setxkbmap -model evdev -layout be`

in order to avoid unwanted keyboard behavior (ex: upward arrow launches
snapshot tool)

### Misc

-   [ Visualization and drawing ](Programs_for_visualization "wikilink")
-   [Simple Linux Utility for Resource
    Management](Simple_Linux_Utility_for_Resource_Management "wikilink"):
    SLURM
-   [Manipulations on pdf files](Manipulations_on_pdf_files "wikilink"):
    tools that allow for modifications on pdf files.
-   [Mathjax](http://www.mathjax.org/): a javascript collection to be
    able to use Latex formulas (including definition of functions) in
    html pages. Note that \$ \$ needs to be replaced by $$ in
    standard configurations. Install on your machine if you want to be
    able to make presentations off-line. If you want formulas font to
    herit styles, use something like

``` html
<script type="text/javascript" src="MathJax/MathJax.js?config=TeX-AMS-MML_HTMLorMML.js">
    </script>
```




[NEMO installation](https://github.com/gher-ulg/documation/wiki/NEMO-installation)

