## Synopsis

    shconv [ options ]  SH response SH

- *SH*: the input spherical harmonics coefficients image.
- *response*: the convolution kernel (response function)
- *SH*: the output spherical harmonics coefficients image.

## Description

perform a spherical convolution


## Options

+ **-mask image**<br>only perform computation within the specified binary brain mask image.

#### Stride options

+ **-stride spec**<br>specify the strides of the output data in memory, as a comma-separated list. The actual strides produced will depend on whether the output image format can support it.

#### Standard options

+ **-info**<br>display information messages.

+ **-quiet**<br>do not display information messages or progress status.

+ **-debug**<br>display debugging messages.

+ **-force**<br>force overwrite of output files.

+ **-nthreads number**<br>use this number of threads in multi-threaded applications

+ **-failonwarn**<br>terminate program if a warning is produced

+ **-help**<br>display this information page and exit.

+ **-version**<br>display version information and exit.

---

MRtrix 0.3.12-1056-g72603c8e, built Dec 11 2015



**Author:** David Raffelt (d.raffelt@brain.org.au)

**Copyright:** Copyright (C) 2008 Brain Research Institute, Melbourne, Australia.
This is free software; see the source for copying conditions.
There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

