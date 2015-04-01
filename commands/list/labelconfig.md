## Synopsis

    labelconfig [ options ]  path_in config_in image_out

- *path_in*: the input image
- *config_in*: the MRtrix connectome configuration file specifying desired nodes & indices
- *image_out*: the output image

## Description

prepare a parcellated image for connectome construction by modifying the image values; typically this involves making the parcellation intensities increment from 1 to coincide with rows and columns of a matrix. The configuration file passed as the second argument specifies the indices that should be assigned to different structures; examples of such configuration files are provided in src//dwi//tractography//connectomics//example_configs//


## Options

#### Options for importing information from parcellation lookup tables

+ **-lut_basic path**<br>get information from a basic lookup table consisting of index / name pairs

+ **-lut_freesurfer path**<br>get information from a FreeSurfer lookup table (typically "FreeSurferColorLUT.txt")

+ **-lut_aal path**<br>get information from the AAL lookup table (typically "ROI_MNI_V4.txt")

+ **-lut_itksnap path**<br>get information from an ITK-SNAP lookup table (this includes the IIT atlas file "LUT_GM.txt")

+ **-spine image**<br>provide a manually-defined segmentation of the base of the spine where the streamlines terminate, so that this can become a node in the connection matrix.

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

MRtrix 0.3.12-304-g9979917d, built Apr  1 2015



**Author:** Robert E. Smith (r.smith@brain.org.au)

**Copyright:** Copyright (C) 2008 Brain Research Institute, Melbourne, Australia.
This is free software; see the source for copying conditions.
There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

