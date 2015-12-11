## Synopsis

    dwi2tensor [ options ]  dwi tensor

- *dwi*: the input diffusion-weighted image.
- *tensor*: the output diffusion tensor image.

## Description

convert diffusion-weighted images to tensor images.

The following five algorithms are available to perform the fit:loglinear: standard log-linear least-squares fit.nonlinear: non-linear least-squares fit, with positivity constraint on diagonal elements of tensor.sech: non-linear fit assuming a sech() noise model, with positivity constraint on diagonal elements of tensor. This method has improved robustness to outliers.rician: non-linear fit assuming a Rician noise model, with positivity constraint on diagonal elements of tensor.


## Options

+ **-mask image**<br>only perform computation within the specified binary brain mask image.

+ **-method name**<br>select method used to perform the fitting (Valid choices are: loglinear, nonlinear, sech, rician. Default: non-linear)

+ **-regularisation term**<br>specify the strength of the regularisation term on the magnitude of the tensor elements (default = 5000). This only applies to the non-linear methods.

#### DW gradient table import options

+ **-grad encoding**<br>specify the diffusion-weighted gradient scheme used in the acquisition. The program will normally attempt to use the encoding stored in the image header. This should be supplied as a 4xN text file with each line is in the format [ X Y Z b ], where [ X Y Z ] describe the direction of the applied gradient, and b gives the b-value in units of s/mm^2.

+ **-fslgrad bvecs bvals**<br>specify the diffusion-weighted gradient scheme used in the acquisition in FSL bvecs/bvals format.

+ **-bvalue_scaling mode**<br>specifies whether the b-values should be scaled by the square of the corresponding DW gradient norm, as often required for multi-shell or DSI DW acquisition schemes. The default action can also be set in the MRtrix config file, under the BValueScaling entry. Valid choices are yes/no, true/false, 0/1 (default: true).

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

