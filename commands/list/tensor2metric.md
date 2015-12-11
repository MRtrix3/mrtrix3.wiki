## Synopsis

    tensor2metric [ options ]  tensor

- *tensor*: the input diffusion tensor image.

## Description

generate maps of tensor-derived parameters.


## Options

+ **-adc image**<br>compute the mean apparent diffusion coefficient (ADC) of the diffusion tensor.

+ **-fa image**<br>compute the fractional anisotropy of the diffusion tensor.

+ **-num image**<br>specify the desired eigenvalue/eigenvector(s). Note that several eigenvalues can be specified as a number sequence. For example, '1,3' specifies the major (1) and minor (3) eigenvalues/eigenvectors (default = 1).

+ **-vector image**<br>compute the selected eigenvector(s) of the diffusion tensor.

+ **-value image**<br>compute the selected eigenvalue(s) of the diffusion tensor.

+ **-mask image**<br>only perform computation within the specified binary brain mask image.

+ **-modulate spec**<br>specify how to modulate the magnitude of the eigenvectors. Valid choices are: none, FA, eval (default = FA).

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

Basser, P. J.; Mattiello, J. & Lebihan, D. MR diffusion tensor spectroscopy and imaging. Biophysical Journal, 1994, 66, 259-267

---

MRtrix 0.3.12-1056-g72603c8e, built Dec 11 2015



**Author:** J-Donald Tournier (jdtournier@gmail.com)

**Copyright:** Copyright (C) 2008 Brain Research Institute, Melbourne, Australia.
This is free software; see the source for copying conditions.
There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

