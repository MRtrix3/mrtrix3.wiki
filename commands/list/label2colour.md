## Synopsis

    label2colour [ options ]  nodes_in colour_out

- *nodes_in*: the input node parcellation image
- *colour_out*: the output colour image

## Description

convert a parcellated image (where values are node indices) into a colour image (many software packages handle this colouring internally within their viewer program; this binary explicitly converts a parcellation image into a colour image that should be viewable in any software)


## Options

#### Options for importing information from parcellation lookup tables

+ **-lut_basic path**<br>get information from a basic lookup table consisting of index / name pairs

+ **-lut_freesurfer path**<br>get information from a FreeSurfer lookup table (typically "FreeSurferColorLUT.txt")

+ **-lut_aal path**<br>get information from the AAL lookup table (typically "ROI_MNI_V4.txt")

+ **-lut_itksnap path**<br>get information from an ITK-SNAP lookup table (this includes the IIT atlas file "LUT_GM.txt")

+ **-config file**<br>If the input parcellation image was created using labelconfig, provide the connectome config file used so that the node indices are converted correctly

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

