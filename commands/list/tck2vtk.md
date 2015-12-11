## Synopsis

    tck2vtk [ options ]  in.tck out.vtk

- *in.tck*: the input track file.
- *out.vtk*: the output vtk file name (use .vtk as suffix)

## Description

convert a track file to a vtk format, cave: coordinates are in XYZ coordinates not reference


## Options

+ **-voxel reference**<br>if specified, the properties of this image will be used to convert track point positions from real (scanner) coordinates into voxel coordinates.

+ **-image reference**<br>if specified, the properties of this image will be used to convert track point positions from real (scanner) coordinates into image coordinates (in mm).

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



**Author:** Philip Broser (philip.broser@me.com), J-Donald Tournier (jdtournier@gmail.com)

**Copyright:** Copyright (C) 2008 Brain Research Institute, Melbourne, Australia.
This is free software; see the source for copying conditions.
There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

