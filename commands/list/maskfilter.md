## Synopsis

    maskfilter [ options ]  input filter output

- *input*: the input image.
- *filter*: the type of filter to be applied
- *output*: the output image.

## Description

Perform filtering operations on 3D / 4D mask images.

The available filters are: dilate, erode, lcc, median.

Each filter has its own unique set of optional parameters.


## Options

#### Options for dilate / erode filters

+ **-npass value**<br>the number of times to repeatedly apply the filter

#### Options for largest connected-component filter

+ **-neighbour26**<br>use 26 adjacent voxels for determining connectivity rather than 6

#### Options for median filter

+ **-extent voxels**<br>specify the extent (width) of kernel size in voxels. This can be specified either as a single value to be used for all axes, or as a comma-separated list of the extent for each axis. The default is 3x3x3.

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

MRtrix 0.3.12-365-ged27dfbe, built Apr 27 2015



**Author:** Robert E. Smith (r.smith@brain.org.au), David Raffelt (d.raffelt@brain.org.au) and J-Donald Tournier (jdtournier@gmail.com)

**Copyright:** Copyright (C) 2008 Brain Research Institute, Melbourne, Australia.
This is free software; see the source for copying conditions.
There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

