The object of this page is to describe the tools can be used to
visualize the output of models or data analysis software (DIVA, DINEOF)

Plotting tools
--------------

Here is a list of tools able to generate images (vector or bitmap
formats) using numerical information (generally ascii or binary files).

### Programming languages

-   [python](http://www.python.org/) +
    [matplotlib](http://matplotlib.sourceforge.net/). It doesn't aim to
    be compatible with matlab, but its syntax is quite close. The
    quality of graphics is excellent. A large number of add-ons is
    also available. For interactive use, ipython is very useful.

-   [matlab](http://www.mathworks.com) (proprietary software) produces
    figures of good quality in combination with the 
    [m\_map](http://www.eos.ubc.ca/~rich/map.html) toolbox.

-   [octave](http://www.octave.org): The scripting language is almost
    entirely compatible with matlab. In most cases, the code can run
    unchanged except for figures. But the downside is that the
    visualization of octave is quite simple compared to matlab. It is
    based on gnuplot and has thus the same limitations. Octave can be
    extended using packages available at
    <http://octave.sourceforge.net/>. In particular you can add NetCDF
    support ([netcdf](http://octave.sourceforge.net/netcdf/index.html)).

### Software

-   [gnuplot](http://www.gnuplot.info/) is free software and available
    on numerous platforms. It supports many output formats, among others
    eps and png. However, some user find the figures of gnuplot not
    very pretty. To my knowledge, it cannot read NetCDF files directly.

-   [ferret](http://ferret.wrc.noaa.gov) can read NetCDF files and has
    good visualization capabilities. It may take some time to understand
    the ferret language.

-   [Ocean Data View](http://odv.awi.de/) is a graphical program that
    allows one to visualize variables in various ways. It is not a
    programming environment like the previous ones and it thus easier to
    use for new users. However, it can also be used in scripts. It is
    free to use for research and educational purposes.

### Color palettes

Software like Matlab, Octove or Python already offer various color
palettes. Here are some like to get more.

-   Data graphics research program:
    [<http://geography.uoregon.edu/datagraphics/index.htm>](http://geography.uoregon.edu/datagraphics/index.htm)

-   ColorBrewer: selecting schemes for maps:
    [<http://www.personal.psu.edu/cab38/ColorBrewer/ColorBrewer.html>](http://www.personal.psu.edu/cab38/ColorBrewer/ColorBrewer.html)

-   MakeColorMap: matlab script for preparing colormaps:
    [<http://www.mathworks.com/matlabcentral/fileexchange/17552>](http://www.mathworks.com/matlabcentral/fileexchange/17552)

-   cpt-city: archive of colormaps:
    [<http://soliton.vm.bytemark.co.uk/pub/cpt-city/>](http://soliton.vm.bytemark.co.uk/pub/cpt-city/)

Drawing tools
-------------

Drawing tools are useful for creating diagrams, logos, or any image that
is not based on a numerical file. They also can be employed to improve
the images obtained with the plotting tools.

### GIMP

[GIMP](http://www.gimp.org/) stands for GNU Image Manipulation Program.
It can be used for many kinds of image editing. Here we describe a few
examples of useful commands.

#### Creation of a rectangle with rounded corners

1.  Make a rectangle selection
2.  Chose the option *rounded corners*
3.  Use Select -&gt; To Path
4.  Use Edit -&gt; Stroke Selection and chose the thickness of
    the rectangle.

**Source:** <http://forums.macrumors.com/showthread.php?t=378936>

#### Move a selection

`Alt + Ctrl. `

**Source:** <http://docs.gimp.org/nl/gimp-using-selections.html>

#### Resize a selection

1.  Make a selection.
2.  Select &gt; Float (or Shift+Ctrl+L).
3.  Select the *Scale* tool and drag the floating selection to resize it
    (or type numbers in the *Scale* dialogue box).
4.  When you're happy with the result, just click the *Anchor* the
    floating layer button in the Layers Dialog.

**Source:** <http://ubuntuforums.org/showthread.php?t=989865>

#### Draw arrows

Follow this link:
<http://maketecheasier.com/draw-arrows-in-gimp/2010/12/25>

Save file **arrow.scm** in /home/username/.gimp-2.6/scripts/

#### Remove cables or other things

Use the **clone** tool.
<http://tech4tea.com/blog/2011/01/09/cloning-out-distractions-using-gimp-part-9-of-14/>

### Xfig

[xfig](http://epb.lbl.gov/xfig/) is a drawing tool that enables the user
to easily create simple vector figures with latex formulas and text.
Various output formats are available: eps, pdf, svg, and all the bitmap
formats (png, tiff, jpg etc).

![xfig1](https://user-images.githubusercontent.com/11868914/27579638-846e837c-5b28-11e7-88bd-0720110db0d8.png)

### TeXgraph

<http://texgraph.tuxfamily.org/>

Image viewing
-------------

Here the objective is simply to display a set of images on the screen,
without needing to click several times.

### feh

[feh](http://feh.finalrewind.org/) is fast image viewer based on command
line.

-   To display the content of a directory (containing images):

`feh name_of_the_directory`

-   display images in the first level subdirectories filtered by keyword
    in the filename (for example datestamp):

`feh */*`<keyword>`*.png`

-   display images from all subdirectories filtered by keyword in the
    filename:

`find . -name "*`<keyword>`*" | xargs feh`

-   position and resize the images within the fixed window size:

`find -g 950x950+970+0 `<file_list>

-   ... many other useful features:

`man feh`

Interactive maps
----------------

[Leaflet](Leaflet "wikilink") is an open-source JavaScript library for
mobile-friendly interactive maps.