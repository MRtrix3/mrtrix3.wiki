## Synopsis

    dirorder [ options ]  input output

- *input*: the input directions file
- *output*: the output directions file

## Description

reorder a set of directions to ensure near-uniformity upon truncation - i.e. if the scan is terminated early, the acquired directions are still close to optimal


## Options

+ **-cartesian**<br>Output the directions in Cartesian coordinates [x y z] instead of [az el].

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

