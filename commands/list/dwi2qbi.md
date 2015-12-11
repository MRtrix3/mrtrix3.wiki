## Synopsis

    dwi2qbi [ options ]  dwi SH

- *dwi*: the input diffusion-weighted image.
- *SH*: the output spherical harmonics coefficients image.

## Description

compute diffusion ODFs using Q-ball imaging


## Options

#### DW gradient table import options

+ **-grad encoding**<br>specify the diffusion-weighted gradient scheme used in the acquisition. The program will normally attempt to use the encoding stored in the image header. This should be supplied as a 4xN text file with each line is in the format [ X Y Z b ], where [ X Y Z ] describe the direction of the applied gradient, and b gives the b-value in units of s/mm^2.

+ **-fslgrad bvecs bvals**<br>specify the diffusion-weighted gradient scheme used in the acquisition in FSL bvecs/bvals format.

+ **-bvalue_scaling mode**<br>specifies whether the b-values should be scaled by the square of the corresponding DW gradient norm, as often required for multi-shell or DSI DW acquisition schemes. The default action can also be set in the MRtrix config file, under the BValueScaling entry. Valid choices are yes/no, true/false, 0/1 (default: true).

#### DW Shell selection options

+ **-shell list**<br>specify one or more diffusion-weighted gradient shells to use during processing, as a comma-separated list of the desired approximate b-values. Note that some commands are incompatible with multiple shells, and will throw an error if more than one b-value are provided.

+ **-lmax order**<br>set the maximum harmonic order for the output series. By default, the program will use the highest possible lmax given the number of diffusion-weighted images.

+ **-mask image**<br>only perform computation within the specified binary brain mask image.

+ **-filter spec**<br>the linear frequency filtering parameters (default = [ 1 1 1 1 1 ]). These should be supplied as a text file containing the filtering coefficients for each even harmonic order.

+ **-normalise**<br>min-max normalise the ODFs

+ **-directions file**<br>specify the directions to sample the ODF for min-max normalisation,(by default, the built-in 300 direction set is used). These should be supplied as a text file containing the [ el az ] pairs for the directions.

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

Hess, C. P.; Mukherjee, P.; Han, E. T.; Xu, D. & Vigneron, D. B. Q-ball reconstruction of multimodal fiber orientations using the spherical harmonic basis. Magnetic Resonance in Medicine, 2006, 56, 104-117

---

MRtrix 0.3.12-1056-g72603c8e, built Dec 11 2015



**Author:** J-Donald Tournier (jdtournier@gmail.com)

**Copyright:** Copyright (C) 2008 Brain Research Institute, Melbourne, Australia.
This is free software; see the source for copying conditions.
There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

