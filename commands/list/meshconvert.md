## Synopsis

    meshconvert [ options ]  input output

- *input*: the input mesh file
- *output*: the output mesh file

## Description

convert meshes between different formats, and apply transformations.


## Options

+ **-binary**<br>write the output file in binary format

#### Options for applying spatial transformations to vertices

+ **-transform_first2real image**<br>transform vertices from FSL FIRST's native corrdinate space to real space

+ **-transform_real2first image**<br>transform vertices from FSL real space to FIRST's native corrdinate space

+ **-transform_voxel2real image**<br>transform vertices from voxel space to real space

+ **-transform_real2voxel image**<br>transform vertices from real space to voxel space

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



**Author:** Robert E. Smith (r.smith@brain.org.au)

**Copyright:** Copyright (C) 2008 Brain Research Institute, Melbourne, Australia.
This is free software; see the source for copying conditions.
There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

