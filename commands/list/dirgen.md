## Synopsis

    dirgen [ options ]  ndir dirs

- *ndir*: the number of directions to generate.
- *dirs*: the text file to write the directions to, as [ az el ] pairs.

## Description

generate a set of uniformly distributed directions using a bipolar electrostatic repulsion model.


## Options

+ **-power exp**<br>specify exponent to use for repulsion power law (default: 2).

+ **-niter num**<br>specify the maximum number of iterations to perform (default: 10000).

+ **-unipolar**<br>optimise assuming a unipolar electrostatic repulsion model rather than the bipolar model normally assumed in DWI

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

#### References

* Jones, D.; Horsfield, M. & Simmons, A. Optimal strategies for measuring diffusion in anisotropic systems by magnetic resonance imaging. Magnetic Resonance in Medicine, 42: 515-525 (1999).

* Papadakis, N. G.; Murrills, C. D.; Hall, L. D.; Huang, C. L.-H. & Adrian Carpenter, T. Minimal gradient encoding for robust estimation of diffusion anisotropy. Magnetic Resonance Imaging, 18: 671-679 (2000).

---

MRtrix 0.3.12-1056-g72603c8e, built Dec 11 2015



**Author:** J-Donald Tournier (jdtournier@gmail.com)

**Copyright:** Copyright (C) 2008 Brain Research Institute, Melbourne, Australia.
This is free software; see the source for copying conditions.
There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

