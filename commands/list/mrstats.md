## Synopsis

    mrstats [ options ]  image

- *image*: the input image from which statistics will be computed.

## Description

compute images statistics.


## Options

+ **-output field**<br>output only the field specified. Multiple such options can be supplied if required. Choices are: mean, median, std, min, max, count. Useful for use in scripts.

+ **-mask image**<br>only perform computation within the specified binary brain mask image.

+ **-voxel pos**<br>only perform computation within the specified voxel, supplied as a comma-separated vector of 3 integer values (multiple voxels can be included).

+ **-histogram file**<br>generate histogram of intensities and store in specified text file. Note that the first line of the histogram gives the centre of the bins.

+ **-bins num**<br>the number of bins to use to generate the histogram (default = 100).

+ **-dump file**<br>dump the voxel intensities to a text file.

+ **-position file**<br>dump the position of the voxels in the mask to a text file.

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

