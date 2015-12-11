## Synopsis

    5tt2vis [ options ]  input output

- *input*: the input 4D tissue-segmented image
- *output*: the output 3D image for visualisation

## Description

generate an image for visualisation purposes from an ACT 5TT segmented anatomical image


## Options

+ **-bg value**<br>image intensity of background

+ **-cgm value**<br>image intensity of cortical grey matter

+ **-sgm value**<br>image intensity of sub-cortical grey matter

+ **-wm value**<br>image intensity of white matter

+ **-csf value**<br>image intensity of CSF

+ **-path value**<br>image intensity of pathological tissue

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

