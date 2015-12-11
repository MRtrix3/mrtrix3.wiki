## Synopsis

    5ttedit [ options ]  input output

- *input*: the 5TT image to be modified
- *output*: the output modified 5TT image

## Description

manually set the partial volume fractions in an ACT five-tissue-type (5TT) image using mask images


## Options

+ **-cgm image**<br>provide a mask of voxels that should be set to cortical grey matter

+ **-sgm image**<br>provide a mask of voxels that should be set to sub-cortical grey matter

+ **-wm image**<br>provide a mask of voxels that should be set to white matter

+ **-csf image**<br>provide a mask of voxels that should be set to CSF

+ **-path image**<br>provide a mask of voxels that should be set to pathological tissue

+ **-none image**<br>provide a mask of voxels that should be cleared (i.e. are non-brain); note that this will supersede all other provided masks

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

