## Synopsis

    mrconvert [ options ]  input output

- *input*: the input image.
- *output*: the output image.

## Description

perform conversion between different file types and optionally extract a subset of the input image.

If used correctly, this program can be a very useful workhorse. In addition to converting images between different formats, it can be used to extract specific studies from a data set, extract a specific region of interest, or flip the images.


## Options

+ **-coord axis coord**<br>extract data from the input image only at the coordinates specified.

+ **-vox sizes**<br>change the voxel dimensions of the output image. The new sizes should be provided as a comma-separated list of values. Only those values specified will be changed. For example: 1,,3.5 will change the voxel size along the x & z axes, and leave the y-axis voxel size unchanged.

+ **-axes axes**<br>specify the axes from the input image that will be used to form the output image. This allows the permutation, ommission, or addition of axes into the output image. The axes should be supplied as a comma-separated list of axes. Any ommitted axes must have dimension 1. Axes can be inserted by supplying -1 at the corresponding position in the list.

+ **-scaling values**<br>specify the data scaling parameters used to rescale the intensity values. These take the form of a comma-separated 2-vector of floating-point values, corresponding to offset & scale, with final intensity values being given by offset + scale * stored_value. By default, the values in the input image header are passed through to the output image header when writing to an integer image, and reset to 0,1 (no scaling) for floating-point and binary images. Note that his option has no effect for floating-point and binary images.

#### Stride options

+ **-stride spec**<br>specify the strides of the output data in memory, as a comma-separated list. The actual strides produced will depend on whether the output image format can support it.

#### Data type options

+ **-datatype spec**<br>specify output image data type. Valid choices are: float32, float32le, float32be, float64, float64le, float64be, int64, uint64, int64le, uint64le, int64be, uint64be, int32, uint32, int32le, uint32le, int32be, uint32be, int16, uint16, int16le, uint16le, int16be, uint16be, cfloat32, cfloat32le, cfloat32be, cfloat64, cfloat64le, cfloat64be, int8, uint8, bit.

#### DW gradient table import options

+ **-grad encoding**<br>specify the diffusion-weighted gradient scheme used in the acquisition. The program will normally attempt to use the encoding stored in the image header. This should be supplied as a 4xN text file with each line is in the format [ X Y Z b ], where [ X Y Z ] describe the direction of the applied gradient, and b gives the b-value in units of s/mm^2.

+ **-fslgrad bvecs bvals**<br>specify the diffusion-weighted gradient scheme used in the acquisition in FSL bvecs/bvals format.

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



**Author:** J-Donald Tournier (jdtournier@gmail.com)

**Copyright:** Copyright (C) 2008 Brain Research Institute, Melbourne, Australia.
This is free software; see the source for copying conditions.
There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

