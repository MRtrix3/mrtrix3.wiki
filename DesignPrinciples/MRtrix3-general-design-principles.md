While MRtrix3 is intended primarily to be used for the analysis of diffusion
MRI data, at its fundamental level it is designed as a general-purpose library
for analysis of _any_ type of MRI data. As such, it provides a back-end to
simplify a large number of operations, many of which will be invisible to the
end-user (but makes developers' lives much easier - see the [doxygen-generated
documentation](http://jdtournier.github.io/mrtrix3-dev-doc/) if you're
interested in using MRtrix3 for software development). 

The features that are relevant to the end user are:

- a [consistent command-line interface](#Command-line-usage), with inline
  documentation for each application;

- [universal support for import/export of a range of data
  formats](Supported-image-file-formats) across all MRtrix3 applications (if
  _any_ MRtrix3 application can read images in a given format, _all_ MRtrix3
  applications can read these images, no need to convert them to any particular
  format). 

- ability to [load multiple images as a single multi-dimensional
  dataset](Supported-image-file-formats#multi-file-numbered-image-support);

- efficient use of [Unix pipelines for complex workflows](Unix-pipelines);

- high performance on modern multi-core systems, with multi-threading used
  extensively throughout MRtrix3;

- availability on all common modern operating systems (GNU/Linux, MacOSX,
  MicroSoft Windows);

- a [consistent coordinate system](#coordinate-system), with most operations performed in
  scanner/world coordinates where possible.


## Command-line usage

MRtrix3 generally follows a relatively standard Unix syntax, namely: 

```ShellSession
$ command [options] argument1 argument2 ...
```

If you need to become familiar with using the command-line, there are plenty of tutorials online to get you started (e.g. [this tutorial at LinuxCommand](http://linuxcommand.org/lc3_learning_the_shell.php)). 

There are however a few notable features specific to MRtrix, which are outlined below.

##### Using short option names

Options do not need to be provided in full, as long as the initial part of
the option provided is sufficient to unambiguously identify it. For example:

```ShellSession
$ mrconvert -debug in.mif out.nii.gz
```

is the same as:

```ShellSession
$ mrconvert -de in.mif out.nii.gz
```

but will conflict with the `-datatype` option if shortened any further:

```ShellSession
$ mrconvert -d in.mif out.nii.gz 
mrconvert: [ERROR] several matches possible for option "-d": "-datatype, "-debug"
```

##### Ordering of options on the command-line

Options can typically occur anywhere on the command-line, in any order - they do not usually need to precede the arguments. However, there are a few commands where the order does matter, particularly [[mrcalc]].

##### Number sequences and floating-point lists

Options often expect arguments in the form of _number sequences_ or _floating-point lists of numbers_. The former consists or a series of integers separated by commas or colons (no spaces), with colons indicating a range, optionally with an increment (if different from 1). For example:

- `1,4,8` &#8658; [ 1 4 8 ]
- `3,6:12,2` &#8658; [ 3 6 7 8 9 10 11 12 2 ]
- `1:3:10,8:2:0` &#8658; [ 1 4 7 10 8 6 4 2 0 ]
   
Note that the sign of the increment does not matter, it will always run in the direction required.

Likewise, floating-point lists consist of a comma-separated list of numbers, for example:

- `2.47,-8.2223,1.45e-3`

## Coordinate system

All MRtrix applications will consistently use the same coordinate system, which is identical to the [NIfTI](http://nifti.nimh.nih.gov/nifti-1) standard. Note that this frame of reference differs from the [DICOM standard](https://www.dabsoft.ch/dicom/3/C.7.6.2.1.1/) (typically the x & y axis are reversed). The convention followed by MRtrix applications is as follows:

 dimensional | description 
 ---- | ---- 
0 (x) | increasing from left to right
1 (y) | increasing from posterior to anterior
2 (z) | increasing from inferior to superior

All coordinates or vector components supplied to MRtrix applications should be
provided with reference to this coordinate system.