Welcome to the GHER documentation wiki!

## GHER software tools

### Interpolation

-   [DINEOF](http://modb.oce.ulg.ac.be/mediawiki/index.php/DINEOF) (Data Interpolating Empirical Orthogonal
    Functions): a tool for removing missing data in geophysical data
    sets
-   [DIVA](https://github.com/gher-ulg/DIVA) (Data-Interpolating Variational Analysis): a
    spatial interpolation software
-   [Diva on web](http://modb.oce.ulg.ac.be/mediawiki/index.php/Diva_on_web) Diva's web-interface
-   [OceanBrowser](http://modb.oce.ulg.ac.be/mediawiki/index.php/OceanBrowser) A web-interface for
    visualizing [NetCDF](http://www.unidata.ucar.edu/software/netcdf/)
    files

### Data assimilation

-   [Ocean Assimilation Kit](Ocean_Assimilation_Kit "wikilink"): tool
    kit for ensemble and reduced-order assimilation
-   [Weakly Constrained Ensembles](WCE "wikilink") Method to create
    dynamically constrained ensemble perturbation for ensemble forecasts
    and data assimilation.

### Octave/Matlab toolboxes

-   [Octave-netcdf](Octave-netcdf "wikilink"), a NetCDF interface for
    Octave
-   [loadgrib, a GRIB decoder for
    Octave](loadgrib,_a_GRIB_decoder_for_Octave "wikilink")
-   optiminterp, [Optimal interpolation Fortran module with Octave
    interface](Optimal_interpolation_Fortran_module_with_Octave_interface "wikilink")
-   [Filtering inertia-gravity](Filtering_inertia-gravity "wikilink")
    waves from the initial conditions of the linear shallow water
    equations

### Models

-   [GHER3D](GHER3D "wikilink") Three dimensional primitive equation
    model

### Misc

-   [Matlab/Octave scripts](Matlab/Octave_scripts "wikilink"):
    read/write GHER format + commands for figures.

## Other software tools

Another set of tools useful in oceanography and numerical modeling.

### Programming languages

-   [Octave](Octave "wikilink"): high-level interpreted language for
    scientific computing.
-   [Python](Python "wikilink"): an object-oriented,
    multi-purpose language.
-   [Julia](Julia "wikilink"): a language for technical computing
    (under construction).
-   [JavaScript](JavaScript "wikilink"): dynamic programming language.
-   [R](R "wikilink"): statistical computing and graphic.
-   [GoogleEarth](GoogleEarth "wikilink"): nice stuffs to do in
    oceanography (under construction).
-   [Tcl/Tk](Tcl/Tk "wikilink"): a scripting language for GUIs
    (among others).

### Version control systems

-   [git](), a distributed version control system
-   [Subversion](Subversion "wikilink") (SVN), a version control system

### Compilers

-   [g95](http://www.g95.org): g95 has a good support for the Fortran
    1995 standard
-   [gfortran](http://gcc.gnu.org/wiki/GFortran): gfortran supports
    OpenMP
-   [ifort](http://software.intel.com/en-us/articles/non-commercial-software-download/):
    Intel compilers

### Editors and word processors

-   [LaTeX](LaTeX "wikilink"): a document preparation system.

### Linux

-   [Linux tips](Linux_tips "wikilink"): useful commands for particular
    tasks in Linux
-   [Creation of
    animations](http://modb.oce.ulg.ac.be/mediawiki/index.php/How_to_create_animation_%28Linux%29%3F):
    creation of a movie using a series of images
-   [Debugging in LINUX/UNIX](Debugging_in_LINUX/UNIX "wikilink")
-   [Debugging in Matlab/Octave](Debugging_in_Matlab/Octave "wikilink")
-   [Advanced Bash-Scripting Guide](http://tldp.org/LDP/abs/html/)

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
-   [How to use OPeNDAP](How_to_use_OPeNDAP "wikilink")
-   [List of commands for
    newbies](List_of_commands_for_newbies "wikilink")
-   [Simple Linux Utility for Resource
    Management](Simple_Linux_Utility_for_Resource_Management "wikilink"):
    SLURM
-   Optical Character Recognition: <http://www.free-ocr.com/>

Useful to convert a pdf into text, when acrobat does not recognize
properly the strings.

-   [Manipulations on pdf files](Manipulations_on_pdf_files "wikilink"):
    tools that allow for modifications on pdf files.

<!-- -->

-   [Dropbox](https://www.dropbox.com): a file hosting service. The free
    account provides 2 Gb. It offers file synchronisation. Useful when
    having to share very large files, or to make a backup. For linux,
    the packages are available at
    <https://www.dropbox.com/install?os=lnx>, or can be downloaded
    through the package manager. (But remember there is also the in
    house service [merci](https://edc.ulg.ac.be/merci)).

<!-- -->

-   [Tricider](https://tricider.com): a tool for brainstorming
    and votes. Submit one question and get ideas!

<!-- -->

-   [Impress](https://github.com/bartaz/impress.js/): a javascript tool
    for presentations à la Prezi, but needs editing of hml5/css pages.
    Install on your machine if you want to be able to make
    presentations off-line.

<!-- -->

-   [Mathjax](http://www.mathjax.org/): a javascript collection to be
    able to use Latex formulas (including definition of functions) in
    html pages. Note that \$ \$ needs to be replaced by $$ in
    standard configurations. Install on your machine if you want to be
    able to make presentations off-line. If you want formulas font to
    herit styles, use something like
    <script type="text/javascript" src="MathJax/MathJax.js?config=TeX-AMS-MML_HTMLorMML.js">
    </script>



[NEMO installation](https://github.com/gher-ulg/documation/wiki/NEMO-installation)

