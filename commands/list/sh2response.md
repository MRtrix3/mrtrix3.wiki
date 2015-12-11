## Synopsis

    sh2response [ options ]  SH mask directions response

- *SH*: the spherical harmonic decomposition of the diffusion-weighted images
- *mask*: the mask containing the voxels from which to estimate the response function
- *directions*: a 4D image containing the direction vectors along which to estimate the response function
- *response*: the output axially-symmetric spherical harmonic coefficients

## Description

generate an appropriate response function from the image data for spherical deconvolution


## Options

+ **-lmax value**<br>specify the maximum harmonic degree of the response function to estimate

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



**Author:** J-Donald Tournier (jdtournier@gmail.com)

**Copyright:** Copyright (C) 2008 Brain Research Institute, Melbourne, Australia.
This is free software; see the source for copying conditions.
There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

