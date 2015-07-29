## Synopsis

    mrconnect [ options ]  image_in image_out

- *image_in*: the binary image to be labelled
- *image_out*: the labelled output image

## Description

Connected component labelling of a binary input image. Each connected component is labelled with a unique integer in order of component size.

Note that if the input image is 4D then the default behaviour is to connect components within each 3D volume (see the -axes option to change this behaviour). 


## Options

+ **-axes axes**<br>specify which axes should be included in the connected components. By default only the first 3 axes are included. The axes should be provided as a comma-separated list of values.

+ **-largest**<br>only retain the largest component

+ **-connectivity**<br>use 26 neighbourhood connectivity (Default: 6)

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

MRtrix 0.3.12-732-g65ed7a3c, built Jul 29 2015



**Author:** David Raffelt (david.raffelt@florey.edu.au)

**Copyright:** Copyright (C) 2008 Brain Research Institute, Melbourne, Australia.
This is free software; see the source for copying conditions.
There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

