## Synopsis

    mrtransform [ options ]  input output

- *input*: input image to be transformed.
- *output*: the output image.

## Description

apply spatial transformations to an image. 

If a linear transform is applied without a template image the command will modify the image header transform matrix

FOD reorientation (with apodised point spread functions) will be performed by default if the number of volumes in the 4th dimension equals the number of coefficients in an antipodally symmetric spherical harmonic series (e.g. 6, 15, 28 etc). The -no_reorientation option can be used to force reorientation off if required.

If a DW scheme is contained in the header (or specified separately), and the number of directions matches the number of volumes in the images, any transformation applied using the -linear option will be also be applied to the directions.


## Options

#### Affine transformation options

+ **-linear transform**<br>specify a 4x4 linear transform to apply, in the form of a 4x4 ascii file. Note the standard 'reverse' convention is used, where the transform maps points in the template image to the moving image. Note that the reverse convention is still assumed even if no -template image is supplied

+ **-flip axes**<br>flip the specified axes, provided as a comma-separated list of indices (0:x, 1:y, 2:z).

+ **-inverse**<br>apply the inverse transformation

+ **-replace**<br>replace the linear transform of the original image by that specified, rather than applying it to the original image.

#### Regridding options

+ **-template image**<br>reslice the input image to match the specified template image.

+ **-interp method**<br>set the interpolation method to use when reslicing (default: cubic).

+ **-oversample factors**<br>set the oversampling factor to use when down-sampling (i.e. the number of samples to take and average per voxel along each spatial dimension). This should be supplied as a vector of 3 integers. By default, the oversampling factor is determined based on the differences between input and output voxel sizes.

#### Non-linear transformation options

+ **-warp_df image**<br>apply a non-linear deformation field to the input image. If no template image is supplied, then the input warp will define the output image dimensions.

#### Fibre orientation distribution handling options

+ **-directions file**<br>the directions used for FOD reorientation using apodised point spread functions (Default: 60 directions)

+ **-noreorientation**<br>turn off FOD reorientation. Reorientation is on by default if the number of volumes in the 4th dimension corresponds to the number of coefficients in an antipodally symmetric spherical harmonic series (i.e. 6, 15, 28, 45, 66 etc

#### DW gradient table import options

+ **-grad encoding**<br>specify the diffusion-weighted gradient scheme used in the acquisition. The program will normally attempt to use the encoding stored in the image header. This should be supplied as a 4xN text file with each line is in the format [ X Y Z b ], where [ X Y Z ] describe the direction of the applied gradient, and b gives the b-value in units of s/mm^2.

+ **-fslgrad bvecs bvals**<br>specify the diffusion-weighted gradient scheme used in the acquisition in FSL bvecs/bvals format.

+ **-bvalue_scaling mode**<br>specifies whether the b-values should be scaled by the square of the corresponding DW gradient norm, as often required for multi-shell or DSI DW acquisition schemes. The default action can also be set in the MRtrix config file, under the BValueScaling entry. Valid choices are yes/no, true/false, 0/1 (default: true).

#### Data type options

+ **-datatype spec**<br>specify output image data type. Valid choices are: float32, float32le, float32be, float64, float64le, float64be, int64, uint64, int64le, uint64le, int64be, uint64be, int32, uint32, int32le, uint32le, int32be, uint32be, int16, uint16, int16le, uint16le, int16be, uint16be, cfloat32, cfloat32le, cfloat32be, cfloat64, cfloat64le, cfloat64be, int8, uint8, bit.

+ **-nan**<br>Use NaN as the out of bounds value (Default: 0.0)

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

If FOD reorientation is being performed:<br>Raffelt, D.; Tournier, J.-D.; Crozier, S.; Connelly, A. & Salvado, O. Reorientation of fiber orientation distributions using apodized point spread functions. Magnetic Resonance in Medicine, 2012, 67, 844-855

---

MRtrix 0.3.12-1056-g72603c8e, built Dec 11 2015



**Author:** J-Donald Tournier (jdtournier@gmail.com)

**Copyright:** Copyright (C) 2008 Brain Research Institute, Melbourne, Australia.
This is free software; see the source for copying conditions.
There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

