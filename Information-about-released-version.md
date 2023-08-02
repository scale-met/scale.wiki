### ver. 5.4.x

* A shell script to convert FNL grib files to binary files for SCALE init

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

* gcc version for compiling

Regarding to GNU (gcc/gfortran) compiler, version 4.3 or earlier are not supported and the series with version 4.4.x sometimes issues a warning as informed in SCALE users manual. In addition, the series with version 10.x.x and 11.x.x are also not recommended.
