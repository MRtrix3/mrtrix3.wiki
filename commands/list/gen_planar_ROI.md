## Synopsis

    gen_planar_ROI [ options ]  point1 point2 point3 template ROI

- *point1*: a point on the plane, supplied as comma-separated 3-vector of floating-point values, corresponding to the real/scanner coordinates of the point in mm.
- *point2*: a point on the plane, supplied as comma-separated 3-vector of floating-point values, corresponding to the real/scanner coordinates of the point in mm.
- *point3*: a point on the plane, supplied as comma-separated 3-vector of floating-point values, corresponding to the real/scanner coordinates of the point in mm.
- *template*: a template image used to compute the required extent of the ROI.
- *ROI*: the output ROI image.

## Description

generate a planar ROI.


## Options

+ **-vox size**<br>the desired (isotropic) voxel size (default is same as template).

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

MRtrix 0.3.12-304-g9979917d, built Apr  1 2015



**Author:** J-Donald Tournier (jdtournier@gmail.com)

**Copyright:** Copyright (C) 2008 Brain Research Institute, Melbourne, Australia.
This is free software; see the source for copying conditions.
There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

