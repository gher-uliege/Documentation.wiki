NetCDF stands for Network Common Data Form. It is self-describing, machine-independent data format, frequently used in ocean and atmospheric sciences.

## General

* Home page: http://www.unidata.ucar.edu/software/netcdf/
* What is NetCDF: http://www.unidata.ucar.edu/software/netcdf/docs/faq.html#whatisit

## Visualization of NetCDF files

There are several ways to have a quick view of the content of a NetCDF file:

* [ncBrowse](http://www.epic.noaa.gov/java/ncBrowse/) (very easy to install on any platform, if you can get hands on the installer software; the ftp site seems to be down)
* [Ncview](http://meteora.ucsd.edu/~pierce/ncview_home_page.html) (easy on Linux, tricky on Windows), installation detailed [http://modb.oce.ulg.ac.be/mediawiki/index.php/NcView here]
* [Ferret](http://ferret.pmel.noaa.gov/Ferret/): an interactive computer visualization and analysis environment.
* [ODV](http://odv.awi.de/): lets you explore and visualize CF, COARDS, GDT and CDC compliant netCDF datasets.
* [Panoply](http://www.giss.nasa.gov/tools/panoply/): the NASA data viewer for netCDF, HDF and GRIB data.

## Installation of the NetCDF library 

### Use a package manager to download libraries
See for example https://launchpad.net/ubuntu/+source/netcdf for Ubuntu distribution.

### Build from source
Follow the instruction from http://www.unidata.ucar.edu/software/netcdf/docs/getting_and_building_netcdf.html

## Operations on NetCDF files

### ncdump 

The command `ncdump` allows users to examine the content of a NetCDF file.

Examples are available here: http://www.unidata.ucar.edu/software/netcdf/workshops/2011/utilities/NcdumpExamples.html

#### Display header information

```bash
ncdump -h time file.nc
```

#### Display a given variable

```bash
ncdump -v time file.nc
```
#### netCDF Operator (NCO)

NetCDF Operator ([NCO](http://nco.sourceforge.net/)) is a set of command-line programs that take netCDF files as input and perform operations on their content.

#### Ncclamp

[ncclamp](http://ncclamp.sourceforge.net/) is another command-line tool for the replacement of values in files.

Note that you may have to modify the '''makefile''' before compilation of the code.
```bash
ncclamp northsea_TSM.nc TSM nan -999 eq
replaces all the NaN's by -999
```

#### CDO 

[CDO](https://code.zmaw.de/projects/cdo) stands for Climate Data Operator. A collection of command line Operators to manipulate and analyse Climate and NWP model Data.
