## Synopsis

    amp2sh [ options ]  amp SH

- *amp*: the input amplitude image.
- *SH*: the output spherical harmonics coefficients image.

## Description

convert a set of amplitudes (defined along a set of corresponding directions) to their spherical harmonic representation. The spherical harmonic decomposition is calculated by least-squares linear fitting.

The directions can be defined either as a DW gradient scheme (for example to compute the SH representation of the DW signal) or a set of [az el] pairs as output by the dirgen command. The DW gradient scheme or direction set can be supplied within the input image header or using the -gradient or -directions option. Note that if a direction set and DW gradient scheme can be found, the direction set will be used by default.

Note that this program makes use of implied symmetries in the diffusion profile. First, the fact the signal attenuation profile is real implies that it has conjugate symmetry, i.e. Y(l,-m) = Y(l,m)* (where * denotes the complex conjugate). Second, the diffusion profile should be antipodally symmetric (i.e. S(x) = S(-x)), implying that all odd l components should be zero. Therefore, this program only computes the even elements.

Note that the spherical harmonics equations used here differ slightly from those conventionally used, in that the (-1)^m factor has been omitted. This should be taken into account in all subsequent calculations.

The spherical harmonic coefficients are stored as follows. First, since the signal attenuation profile is real, it has conjugate symmetry, i.e. Y(l,-m) = Y(l,m)* (where * denotes the complex conjugate). Second, the diffusion profile should be antipodally symmetric (i.e. S(x) = S(-x)), implying that all odd l components should be zero. Therefore, only the even elements are computed.<br>Note that the spherical harmonics equations used here differ slightly from those conventionally used, in that the (-1)^m factor has been omitted. This should be taken into account in all subsequent calculations.<br>Each volume in the output image corresponds to a different spherical harmonic component. Each volume will correspond to the following:<br>volume 0: l = 0, m = 0<br>volume 1: l = 2, m = -2 (imaginary part of m=2 SH)<br>volume 2: l = 2, m = -1 (imaginary part of m=1 SH)<br>volume 3: l = 2, m = 0<br>volume 4: l = 2, m = 1 (real part of m=1 SH)<br>volume 5: l = 2, m = 2 (real part of m=2 SH)<br>etc...<br>


## Options

+ **-lmax order**<br>set the maximum harmonic order for the output series. By default, the program will use the highest possible lmax given the number of diffusion-weighted images.

+ **-normalise**<br>normalise the DW signal to the b=0 image

+ **-directions file**<br>the directions corresponding to the input amplitude image used to sample AFD. By default this option is not required providing the direction set is supplied in the amplitude image. This should be supplied as a list of directions [az el], as generated using the dirgen command

+ **-rician noise**<br>correct for Rician noise induced bias, using noise map supplied

#### DW gradient table import options

+ **-grad encoding**<br>specify the diffusion-weighted gradient scheme used in the acquisition. The program will normally attempt to use the encoding stored in the image header. This should be supplied as a 4xN text file with each line is in the format [ X Y Z b ], where [ X Y Z ] describe the direction of the applied gradient, and b gives the b-value in units of s/mm^2.

+ **-fslgrad bvecs bvals**<br>specify the diffusion-weighted gradient scheme used in the acquisition in FSL bvecs/bvals format.

+ **-bvalue_scaling mode**<br>specifies whether the b-values should be scaled by the square of the corresponding DW gradient norm, as often required for multi-shell or DSI DW acquisition schemes. The default action can also be set in the MRtrix config file, under the BValueScaling entry. Valid choices are yes/no, true/false, 0/1 (default: true).

#### DW Shell selection options

+ **-shell list**<br>specify one or more diffusion-weighted gradient shells to use during processing, as a comma-separated list of the desired approximate b-values. Note that some commands are incompatible with multiple shells, and will throw an error if more than one b-value are provided.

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

MRtrix 0.3.12-1056-g72603c8e, built Dec 11 2015



**Author:** J-Donald Tournier (jdtournier@gmail.com)

**Copyright:** Copyright (C) 2008 Brain Research Institute, Melbourne, Australia.
This is free software; see the source for copying conditions.
There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

