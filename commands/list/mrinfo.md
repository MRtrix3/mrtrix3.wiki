## Synopsis

    mrinfo [ options ]  image [ image ... ]

- *image*: the input image(s).

## Description

display header information, or extract specific information from the header.

By default, all information contained in each image header will be printed to the console in a reader-friendly format.

Alternatively, command-line options may be used to extract specific details from the header(s); these are printed to the console in a format more appropriate for scripting purposes or piping to file. If multiple options and/or images are provided, the requested header fields will be printed in the order in which they appear in the help page, with all requested details from each input image in sequence printed before the next image is processed.

The command can also write the diffusion gradient table from a single input image to file; either in the MRtrix or FSL format (bvecs/bvals file pair; includes appropriate diffusion gradient vector reorientation)


## Options

+ **-norealign**<br>do not realign transform to near-default RAS coordinate system (the default behaviour on image load). This is useful to inspect the transform and strides as they are actually stored in the header, rather than as MRtrix interprets them.

#### Options to print only specific information from the image header

+ **-format**<br>image file format

+ **-ndim**<br>number of image dimensions

+ **-dimensions**<br>image dimensions along each axis

+ **-vox**<br>voxel size along each image dimension

+ **-datatype_long**<br>data type used for image data storage (long description)

+ **-datatype_short**<br>data type used for image data storage (short specifier)

+ **-stride**<br>data strides i.e. order and direction of axes data layout

+ **-offset**<br>image intensity offset

+ **-multiplier**<br>image intensity multiplier

+ **-comments**<br>any comments embedded in the image header

+ **-properties**<br>any text properties embedded in the image header

+ **-transform**<br>the image transform

+ **-dwgrad**<br>the diffusion-weighting gradient table

#### Options to export the diffusion weighting gradient table to file

+ **-export_grad_mrtrix path**<br>export the diffusion-weighted gradient table to file in MRtrix format

+ **-export_grad_fsl bvecs_path bvals_path**<br>export the diffusion-weighted gradient table to files in FSL (bvecs / bvals) format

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

MRtrix 0.3.11-267-g100badaa, built Feb 17 2015



**Author:** Robert Smith (r.smith@brain.org.au) and J-Donald Tournier (d.tournier@brain.org.au)

**Copyright:** Copyright (C) 2008 Brain Research Institute, Melbourne, Australia.
This is free software; see the source for copying conditions.
There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

