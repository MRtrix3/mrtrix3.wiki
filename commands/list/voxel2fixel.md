## Synopsis

    voxel2fixel [ options ]  image_in fixel_in fixel_out

- *image_in*: the input image.
- *fixel_in*: the input fixel image.
- *fixel_out*: the output fixel image.

## Description

map the scalar value in each voxel to all fixels within that voxel. This could be used to enable connectivity-based smoothing and enhancement to be performed on voxel-wise measures


## Options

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

