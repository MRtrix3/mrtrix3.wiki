## Synopsis

    mrthreshold [ options ]  input output

- *input*: the input image to be thresholded.
- *output*: the output binary image mask.

## Description

create bitwise image by thresholding image intensity. By default, an optimal threshold is determined using a parameter-free method. Alternatively the threshold can be defined manually by the user or using a histogram-based analysis to cut out the background.


## Options

+ **-abs value**<br>specify threshold value as absolute intensity.

+ **-histogram**<br>define the threshold by a histogram analysis to cut out the background. Note that only the first study is used for thresholding.

+ **-percentile value**<br>threshold the image at the ith percentile.

+ **-top N**<br>provide a mask of the N top-valued voxels

+ **-bottom N**<br>provide a mask of the N bottom-valued voxels

+ **-invert**<br>invert output binary mask.

+ **-toppercent N**<br>provide a mask of the N%% top-valued voxels

+ **-bottompercent N**<br>provide a mask of the N%% bottom-valued voxels

+ **-nan**<br>use NaN as the output zero value.

+ **-ignorezero**<br>ignore zero-values input voxels.

+ **-mask image**<br>compute the optimal threshold based on voxels within a mask.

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

If not using the -abs option:<br>Ridgway, G. R.; Omar, R.; Ourselin, S.; Hill, D. L.; Warren, J. D. & Fox, N. C. Issues with threshold masking in voxel-based morphometry of atrophied brains. NeuroImage, 2009, 44, 99-111

---

MRtrix 0.3.12-1056-g72603c8e, built Dec 11 2015



**Author:** J-Donald Tournier (jdtournier@gmail.com)

**Copyright:** Copyright (C) 2008 Brain Research Institute, Melbourne, Australia.
This is free software; see the source for copying conditions.
There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

