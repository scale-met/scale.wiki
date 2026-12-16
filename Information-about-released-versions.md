# **Notice: SCALE website temporarily unavailable**
The SCALE website has been unreachable since December 11, 2026.
Until it is restored, please obtain the source code and the users guide from [[here|Notice: SCALE website temporarily unavailable]].

If you have any questions or requests, please contact us at <img src="https://raw.githubusercontent.com/wiki/scale-met/scale/scale_address_MF.gif" width="150" alt="contact address" />

# ver. 5.5.x
### MPI Fortran08 binding interface (5.5.2 and later)
SCALE now uses the MPI Fortran08 binding interface (mod_f08) starting with 5.5.1.
If your are using an MPI compiler that does not support the mod_f08 interface, use the envorinmental variable ```SCALE_COMPAT_MPI``` at compile time.

e.g.,

```make -j 4 SCALE_COMPAT_MPI=T```


### Stack size (5.5.4 and later)
For versions 5.5.4 and later, it is strongly recommended to set the stack size to unlimited using the Intel compiler to avoid a segmentation fault due to stack overflow, as follows:

```ulimit -s unlimited```


### Namelist file to read FNL data
The plev list in the namelist file (namelist.grads_boundary.FNL.2021032212-present) used to read FNL data contained an error: 1500 and 2000 Pa were in the wrong order. If you are reading data from 12 UTC on March 22, 2021 onward, please use the namelist file shown below.
<br/>
[namelist.grads_boundary.FNL.2021032212-present](https://scale.riken.jp/archives/wiki/5.4.x/namelist.grads_boundary.FNL.2021032212-present)

### Compiling problem when using recent versions of NetCDF library (e.g., NetCDF 4.9.3)
scalelib/src/file/scale_file_netcdf.c uses _FillValue macro defined in the NetCDF library. However, because it has been replaced with the new NC_FillValue macro in recent versions of NetCDF library, a compiling error can occur. To avoid it, older versions of NetCDF library should be used. We have corrected this problem in develop branch.

### Building SCALE using the LLVM-based Intel compiler (ifx)
Intel® Fortran Compiler Classic (ifort) is now discontinued in oneAPI 2025 release. When ifx is used, please use the following Makedef file.
[Makedef.Linux64-llvm-intel-impi](https://github.com/user-attachments/files/18313679/Makedef.Linux64-llvm-intel-impi.txt)

# ver. 5.4.x
### A shell script to convert FNL grib files to binary files for SCALE init

`convert_FNL-grib2grads.sh` provided in ver. 5.4.x can not be applicable to FNL data later than 12 UTC March 22, 2021. The users who want to use the data after 12 UTC March 22, 2021, download the below `convert_FNL-grib2grads.sh` and replace one in ver. 5.4.x. The below `convert_FNL-grib2grads.sh` is also corresponds to 26-levels RH data after 06 UTC January 14, 2015. The users who want to use these data, download the following `namelist.grads_boundary.FNL.*` files as well as the downloaded `convert_FNL-grib2grads.sh`.

[convert_FNL-grib2grads.sh](https://scale.riken.jp/archives/wiki/5.4.x/convert_FNL-grib2grads.sh)
<br/>
[namelist.grads_boundary.FNL.2005053112-2015011400](https://scale.riken.jp/archives/wiki/5.4.x/namelist.grads_boundary.FNL.2005053112-2015011400)
<br/>
[namelist.grads_boundary.FNL.2015011406-2016051106](https://scale.riken.jp/archives/wiki/5.4.x/namelist.grads_boundary.FNL.2015011406-2016051106)
<br/>
[namelist.grads_boundary.FNL.2016051112-2021032206](https://scale.riken.jp/archives/wiki/5.4.x/namelist.grads_boundary.FNL.2016051112-2021032206)
<br/>
[namelist.grads_boundary.FNL.2021032212-present](https://scale.riken.jp/archives/wiki/5.4.x/namelist.grads_boundary.FNL.2021032212-present)

### GNU compiler
SCALE cannot be compiled on gfortran versions 10 and above.


# ver. 5.3.x
### Intel compiler
SCALE-5.3.x cannot be compiled with the intel compiler version 19.0.3.199 or later due to a bug in the compiler. Download [Makefile](https://scale.riken.jp/archives/Makefile) and replace scalelib/src/Makefile with the file to compile by the intel compiler.


# ver. 5.2.x
### Radiation parameter file
Parameter input files MSTRNX parameter files (scale/scale-rm/test/data/rad) were updated in version 5.2. It is recommended to use the new parameter files provided in the source code, when using the version 5.2 or later.

