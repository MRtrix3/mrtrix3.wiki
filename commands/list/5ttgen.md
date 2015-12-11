## Synopsis

    5ttgen [ options ]  in_fast_one in_fast_two in_fast_three in_first out

- *in_fast_one*: first output PVE image from FAST (should be CSF)
- *in_fast_two*: second output PVE image from FAST (should be GM)
- *in_fast_three*: third output PVE image from FAST (should be WM)
- *in_first*: summed output images from FIRST containing subcortical grey matter structures
- *out*: the output image path

## Description

concatenate segmentation results from FSL FAST and FIRST into the 5TT format required for ACT

Note: if you need to add a pathological tissue mask, use the 5ttedit command.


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



**Author:** Robert E. Smith (r.smith@brain.org.au)

**Copyright:** Copyright (C) 2008 Brain Research Institute, Melbourne, Australia.
This is free software; see the source for copying conditions.
There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

