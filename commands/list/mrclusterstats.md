## Synopsis

    mrclusterstats [ options ]  input design contrast mask output

- *input*: a text file containing the file names of the input images, one file per line
- *design*: the design matrix, rows should correspond with images in the input image text file
- *contrast*: the contrast matrix, only specify one contrast as it will automatically compute the opposite contrast.
- *mask*: a mask used to define voxels included in the analysis.
- *output*: the filename prefix for all output.

## Description

Voxel-based analysis using permutation testing and threshold-free cluster enhancement.


## Options

+ **-negative**<br>automatically test the negative (opposite) contrast. By computing the opposite contrast simultaneously the computation time is reduced.

+ **-nperms num**<br>the number of permutations (default = 5000).

+ **-threshold value**<br>the cluster-forming threshold to use for a standard cluster-based analysis. This disables TFCE, which is the default otherwise.

+ **-tfce_dh value**<br>the height increment used in the TFCE integration (default = 0.1)

+ **-tfce_e value**<br>TFCE height parameter (default = 2)

+ **-tfce_h value**<br>TFCE extent parameter (default = 0.5)

+ **-connectivity**<br>use 26 neighbourhood connectivity (Default: 6)

+ **-nonstationary**<br>perform non-stationarity correction (currently only implemented with tfce)

+ **-nperms_nonstationary num**<br>the number of permutations used when precomputing the empirical statistic image for nonstationary correction (Default: 5000)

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

* If not using the -threshold command-line option:<br>Smith, S. M. & Nichols, T. E. Threshold-free cluster enhancement: Addressing problems of smoothing, threshold dependence and localisation in cluster inference. NeuroImage, 2009, 44, 83-98

* If using the -nonstationary option:Salimi-Khorshidi, G. Smith, S.M. Nichols, T.E. Adjusting the effect of nonstationarity in cluster-based and TFCE inference. <br>Neuroimage, 2011, 54(3), 2006-19<br>

---

MRtrix 0.3.12-1056-g72603c8e, built Dec 11 2015



**Author:** David Raffelt (david.raffelt@florey.edu.au)

**Copyright:** Copyright (C) 2008 Brain Research Institute, Melbourne, Australia.
This is free software; see the source for copying conditions.
There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

