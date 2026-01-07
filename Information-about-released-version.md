### The namelist file to read FNL data

There was an error in the plev entry in the namelist file used to read FNL data.
If you are reading data from 12 UTC on March 22, 2021 onward, please use the namelist file shown below.

* File

scale-*/scale-rm/test/tutorial/real/data/namelist.grads_boundary.FNL.2021032212-present

* Correction

`&GrADS_ITEM  name='plev', dtype='levels', lnum=41, lvars=100000,...,15000,20000,...,1 /`

↓

`&GrADS_ITEM  name='plev', dtype='levels', lnum=41, lvars=100000,...,20000,15000,...,1 /`
