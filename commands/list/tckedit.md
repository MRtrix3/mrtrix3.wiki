## Synopsis

    tckedit [ options ]  tracks_in [ tracks_in ... ] tracks_out

- *tracks_in*: the input track file(s)
- *tracks_out*: the output track file

## Description

perform various editing operations on track files.


## Options

#### Region Of Interest processing options

+ **-include spec**<br>specify an inclusion region of interest, as either a binary mask image, or as a sphere using 4 comma-separared values (x,y,z,radius). Streamlines must traverse ALL inclusion regions to be accepted.

+ **-exclude spec**<br>specify an exclusion region of interest, as either a binary mask image, or as a sphere using 4 comma-separared values (x,y,z,radius). Streamlines that enter ANY exclude region will be discarded.

+ **-mask spec**<br>specify a masking region of interest, as either a binary mask image, or as a sphere using 4 comma-separared values (x,y,z,radius). If defined, streamlines exiting the mask will be truncated.

#### Streamline length threshold options

+ **-maxlength value**<br>set the maximum length of any streamline in mm

+ **-minlength value**<br>set the minimum length of any streamline in mm

#### Streamline resampling options

+ **-upsample ratio**<br>increase the density of points along the length of the streamline by some factor (may improve mapping streamlines to ROIs, and/or visualisation)

+ **-downsample ratio**<br>increase the density of points along the length of the streamline by some factor (decreases required storage space)

+ **-out_ends_only**<br>only output the two endpoints of each streamline

#### Streamline count truncation options

+ **-number count**<br>set the desired number of selected streamlines to be propagated to the output file

+ **-skip count**<br>omit this number of selected streamlines before commencing writing to the output file

#### Thresholds pertaining to per-streamline weighting

+ **-maxweight value**<br>set the maximum weight of any streamline

+ **-minweight value**<br>set the minimum weight of any streamline

+ **-inverse**<br>output the inverse selection of streamlines based on the criteria provided, i.e. only those streamlines that fail at least one criterion will be written to file.

+ **-test_ends_only**<br>only test the ends of each streamline against the provided include/exclude ROIs

+ **-tck_weights_in path**<br>specify a text scalar file containing the streamline weights

+ **-tck_weights_out path**<br>specify the path for an output text scalar file containing streamline weights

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

