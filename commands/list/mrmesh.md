## Synopsis

    mrmesh [ options ]  input output

- *input*: the input image.
- *output*: the output mesh file.

## Description

Generate a mesh file from an image.


## Options

+ **-blocky**<br>generate a 'blocky' mesh that precisely represents the voxel edges

+ **-threshold value**<br>manually set the intensity threshold at which the mesh will be generated (if omitted, a threshold will be determined automatically)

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

