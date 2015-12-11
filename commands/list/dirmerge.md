## Synopsis

    dirmerge [ options ]  subsets bvalue files [ bvalue files ... ] out

- *subsets*: the number of subsets (phase-encode directions) per b-value
- *bvalue files*: the b-value and sets of corresponding files, in order
- *out*: the output directions file, with each row listing the X Y Z gradient directions, the b-value, and an index representing the phase encode direction

## Description

splice or merge sets of directions over multiple shells into a single set, in such a way as to maintain near-optimality upon truncation.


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



**Author:** J-Donald Tournier (jdtournier@gmail.com)

**Copyright:** Copyright (C) 2008 Brain Research Institute, Melbourne, Australia.
This is free software; see the source for copying conditions.
There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

