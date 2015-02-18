While MRtrix3 is intended primarily to be used for the analysis of diffusion
MRI data, at its fundamental level it is designed as a general-purpose library
for analysis of _any_ type of MRI data. As such, it provides a back-end to
simplify a large number of operations, many of which will be invisible to the
end-user (but make developers' lives much easier - see the [doxygen-generated
documentation](http://jdtournier.github.io/mrtrix3-dev-doc/) if you're
interested in using MRtrix3 for software development). 

The features that are relevant to the end user are:

- a [consistent command-line interface](#Command-line-usage), with inline
  documentation for each application;

- [universal support for import/export of range of data
  formats](Supported-image-file-formats) across all MRtrix3 applications (if
  _any_ MRtrix3 application can read images in a given format, _all_ MRtrix3
  applications can read these images, no need to convert them to any particular
  format). 

- ability to [load multiple images as a single multi-dimensional
  volume](Combining-multiple-images-into-one-dataset);

- efficient use of [Unix pipelines for complex workflows](#Unix-pipelines);

- high performance on modern multi-core systems, with multi-threading used
  extensively throughout MRtrix3;

- availability on all common modern operating systems (GNU/Linux, MacOSX,
  MicroSoft Windows);

- a [consistent coordinate system](#coordinate-system), with most operations performed in
  scanner/world coordinates where possible.


## Command-line usage

MRtrix3 generally follows a relatively standard Unix syntax, namely: 

> **command** _\[options\]_ argument1 argument2 ...

There are however a few notable differences:

- options do not need to be provided in full, as long as the initial part of
  the option provided is sufficient to unambiguously identify it. For example:
    
        $ mrconvert -debug in.mif out.nii.gz

    is the same as:

        $ mrconvert -de in.mif out.nii.gz

    but will conflict with the `-datatype` option if shortened any further:

        $ mrconvert -d in.mif out.nii.gz 
        mrconvert: [ERROR] several matches possible for option "-d": "-datatype, "-debug"


## Coordinate system

All MRtrix applications will consistently use the same coordinate system. Note
that this frame of reference differs from the DICOM standard. The convention
followed by MRtrix applications is as follows:

 dimensional | description 
 ---- | ---- 
0 (x) | increasing from left to right
1 (y) | increasing from posterior to anterior
2 (z) | increasing from inferior to superior

All coordinates or vector components supplied to MRtrix applications should be
provided with reference to this coordinate system.




