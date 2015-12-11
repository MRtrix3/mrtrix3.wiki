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

+ **-dwgrad**<br>the diffusion-weighting gradient table, as stored in the header (i.e. without any interpretation, scaling of b-values, or normalisation of gradient vectors)

+ **-shells**<br>list the average b-value of each shell

+ **-shellcounts**<br>list the number of volumes in each shell

#### DW gradient table import options

+ **-grad encoding**<br>specify the diffusion-weighted gradient scheme used in the acquisition. The program will normally attempt to use the encoding stored in the image header. This should be supplied as a 4xN text file with each line is in the format [ X Y Z b ], where [ X Y Z ] describe the direction of the applied gradient, and b gives the b-value in units of s/mm^2.

+ **-fslgrad bvecs bvals**<br>specify the diffusion-weighted gradient scheme used in the acquisition in FSL bvecs/bvals format.

+ **-bvalue_scaling mode**<br>specifies whether the b-values should be scaled by the square of the corresponding DW gradient norm, as often required for multi-shell or DSI DW acquisition schemes. The default action can also be set in the MRtrix config file, under the BValueScaling entry. Valid choices are yes/no, true/false, 0/1 (default: true).

+ **-raw_dwgrad**<br>do not modify the gradient table from what was found in the image headers. This skips the validation steps normally performed within MRtrix applications (i.e. do not verify that the number of entries in the gradient table matches the number of volumes in the image, do not scale b-values by gradient norms, do not normalise gradient vectors)

#### DW gradient table export options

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

MRtrix 0.3.12-1056-g72603c8e, built Dec 11 2015



**Author:** Robert Smith (r.smith@brain.org.au) and J-Donald Tournier (d.tournier@brain.org.au)

**Copyright:** Copyright (C) 2008 Brain Research Institute, Melbourne, Australia.
This is free software; see the source for copying conditions.
There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

