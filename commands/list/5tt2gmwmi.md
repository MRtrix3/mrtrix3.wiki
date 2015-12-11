## Synopsis

    5tt2gmwmi [ options ]  5tt_in mask_out

- *5tt_in*: the input 5TT segmented anatomical image
- *mask_out*: the output mask image

## Description

Generate a mask image appropriate for seeding streamlines on the grey matter - white matter interface


## Options

+ **-mask_in image**<br>Filter an input mask image according to those voxels that lie upon the grey matter - white matter boundary. <br>If no input mask is provided, the output will be a whole-brain mask image calculated using the anatomical image only.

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

Smith, R. E.; Tournier, J.-D.; Calamante, F. & Connelly, A. Anatomically-constrained tractography: Improved diffusion MRI streamlines tractography through effective use of anatomical information. NeuroImage, 2012, 62, 1924-1938

---

MRtrix 0.3.12-1056-g72603c8e, built Dec 11 2015



**Author:** Robert E. Smith (r.smith@brain.org.au)

**Copyright:** Copyright (C) 2008 Brain Research Institute, Melbourne, Australia.
This is free software; see the source for copying conditions.
There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

