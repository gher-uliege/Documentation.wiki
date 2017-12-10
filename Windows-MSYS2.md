

* Install MSYS2 from http://www.msys2.org/
* Update repositories

```bash
pacman -Syu

```


```
 pacman -Ss gfortran

```


``` pacman -S git
pacman -S mingw64/mingw-w64-x86_64-netcdf
pacman -S mingw64/mingw-w64-x86_64-gcc-fortran mingw64/mingw-w64-x86_64-gcc
pacman -S mingw64/mingw-w64-x86_64-lapack mingw64/mingw-w64-x86_64-blas
pacman -S mingw64/mingw-w64-x86_64-arpack
pacman -S msys/tar
pacman -S msys/colordiff

```

In a directory without a space (otherwise installation will fail)


```bash
wget ftp://ftp.unidata.ucar.edu/pub/netcdf/netcdf-fortran-4.4.4.tar.gz
tar -zxvf netcdf-fortran-4.4.4.tar.gz 
cd netcdf-fortran-4.4.4
./configure
```
Still outstanding issue:
https://github.com/Unidata/netcdf-c/issues/554

