## Synopsis

    mrfilter [ options ]  input filter output

- *input*: the input image.
- *filter*: the type of filter to be applied
- *output*: the output image.

## Description

Perform filtering operations on 3D / 4D MR images. For 4D images, each 3D volume is processed independently.

The available filters are: fft, gradient, median, smooth.

Each filter has its own unique set of optional parameters.


## Options

#### Options for FFT filter

+ **-axes list**<br>the axes along which to apply the Fourier Transform. By default, the transform is applied along the three spatial axes. Provide as a comma-separate list of axis indices.

+ **-inverse**<br>apply the inverse FFT

+ **-magnitude**<br>output a magnitude image rather than a complex-valued image

+ **-centre_zero**<br>re-arrange the FFT results so that the zero-frequency component appears in the centre of the image, rather than at the edges

#### Options for gradient filter

+ **-stdev sigma**<br>the standard deviation of the Gaussian kernel used to smooth the input image (in mm). The image is smoothed to reduced large spurious gradients caused by noise. Use this option to override the default stdev of 1 voxel. This can be specified either as a single value to be used for all 3 axes, or as a comma-separated list of 3 values, one for each axis.

+ **-greyscale**<br>output the image gradient as a greyscale image, rather than the default x,y,z components

+ **-scanner**<br>compute the gradient with respect to the scanner coordinate frame of reference.

#### Options for median filter

+ **-extent size**<br>specify extent of median filtering neighbourhood in voxels. This can be specified either as a single value to be used for all 3 axes, or as a comma-separated list of 3 values, one for each axis (default: 3x3x3).

#### Options for smooth filter

+ **-stdev mm**<br>apply Gaussian smoothing with the specified standard deviation. The standard deviation is defined in mm (Default 1 voxel). This can be specified either as a single value to be used for all axes, or as a comma-separated list of the stdev for each axis.

+ **-fwhm mm**<br>apply Gaussian smoothing with the specified full-width half maximum. The FWHM is defined in mm (Default 1 voxel * 2.3548). This can be specified either as a single value to be used for all axes, or as a comma-separated list of the FWHM for each axis.

+ **-extent voxels**<br>specify the extent (width) of kernel size in voxels. This can be specified either as a single value to be used for all axes, or as a comma-separated list of the extent for each axis. The default extent is 2 * ceil(2.5 * stdev / voxel_size) - 1.

#### Stride options

+ **-stride spec**<br>specify the strides of the output data in memory, as a comma-separated list. The actual strides produced will depend on whether the output image format can support it.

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



**Author:** Robert E. Smith (r.smith@brain.org.au), David Raffelt (d.raffelt@brain.org.au) and J-Donald Tournier (jdtournier@gmail.com)

**Copyright:** Copyright (C) 2008 Brain Research Institute, Melbourne, Australia.
This is free software; see the source for copying conditions.
There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

