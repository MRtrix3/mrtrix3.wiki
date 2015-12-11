## Synopsis

    mrmath [ options ]  input [ input ... ] operation output

- *input*: the input image(s).
- *operation*: the operation to apply, one of: mean, median, sum, product, rms, var, std, min, max, absmax, magmax.
- *output*: the output image.

## Description

compute summary statistic on image intensities either across images, or along a specified axis for a single image. Supported operations are:

mean, median, sum, product, rms (root-mean-square value), var (unbiased variance), std (unbiased standard deviation), min, max, absmax (maximum absolute value), magmax (value with maximum absolute value, preserving its sign).

See also 'mrcalc' to compute per-voxel operations.


## Options

+ **-axis index**<br>perform operation along a specified axis of a single input image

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

