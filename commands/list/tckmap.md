## Synopsis

    tckmap [ options ]  tracks output

- *tracks*: the input track file.
- *output*: the output track-weighted image

## Description

Use track data as a form of contrast for producing a high-resolution image.


## Options

#### Options for the header of the output image

+ **-template image**<br>an image file to be used as a template for the output (the output image will have the same transform and field of view).

+ **-vox size**<br>provide either an isotropic voxel size (in mm), or comma-separated list of 3 voxel dimensions.

+ **-datatype spec**<br>specify output image data type.

#### Options for the dimensionality of the output image

+ **-dec**<br>perform track mapping in directionally-encoded colour (DEC) space

+ **-dixel path**<br>map streamlines to dixels within each voxel; requires either a number of dixels (references an internal direction set), or a path to a text file containing a set of directions stored as aximuth/elevation pairs

+ **-tod lmax**<br>generate a Track Orientation Distribution (TOD) in each voxel; need to specify the maximum spherical harmonic degree lmax to use when generating Apodised Point Spread Functions

#### Options for the TWI image contrast properties

+ **-contrast type**<br>define the desired form of contrast for the output image<br>Options are: tdi, length, invlength, scalar_map, scalar_map_count, fod_amp, curvature (default: tdi)

+ **-image image**<br>provide the scalar image map for generating images with 'scalar_map' / 'scalar_map_count' contrast, or the spherical harmonics image for 'fod_amp' contrast

+ **-stat_vox type**<br>define the statistic for choosing the final voxel intensities for a given contrast type given the individual values from the tracks passing through each voxel<br>Options are: sum, min, mean, max (default: sum)

+ **-stat_tck type**<br>define the statistic for choosing the contribution to be made by each streamline as a function of the samples taken along their lengths<br>Only has an effect for 'scalar_map', 'fod_amp' and 'curvature' contrast types<br>Options are: sum, min, mean, max, median, mean_nonzero, gaussian, ends_min, ends_mean, ends_max, ends_prod (default: mean)

+ **-fwhm_tck value**<br>when using gaussian-smoothed per-track statistic, specify the desired full-width half-maximum of the Gaussian smoothing kernel (in mm)

+ **-map_zero**<br>if a streamline has zero contribution based on the contrast & statistic, typically it is not mapped; use this option to still contribute to the map even if this is the case (these non-contributing voxels can then influence the mean value in each voxel of the map)

#### Options for the streamline-to-voxel mapping mechanism

+ **-upsample factor**<br>upsample the tracks by some ratio using Hermite interpolation before mappping<br>(If omitted, an appropriate ratio will be determined automatically)

+ **-precise**<br>use a more precise streamline mapping strategy, that accurately quantifies the length through each voxel (these lengths are then taken into account during TWI calculation)

+ **-ends_only**<br>only map the streamline endpoints to the image

#### Additional options for tckmap

+ **-dump**<br>dump the scratch buffer contents directly to a .mih / .dat file pair or .mif file, rather than memory-mapping the output file (this is useful if either the image is larger than half the available RAM, or a network file system is in use where writing to a memory-mapped output file performs very poorly)

+ **-tck_weights_in path**<br>specify a text scalar file containing the streamline weights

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

* For TDI or DEC TDI:<br>Calamante, F.; Tournier, J.-D.; Jackson, G. D. & Connelly, A. Track-density imaging (TDI): Super-resolution white matter imaging using whole-brain track-density mapping. NeuroImage, 2010, 53, 1233-1243

* If using -contrast length and -stat_vox mean:<br>Pannek, K.; Mathias, J. L.; Bigler, E. D.; Brown, G.; Taylor, J. D. & Rose, S. E. The average pathlength map: A diffusion MRI tractography-derived index for studying brain pathology. NeuroImage, 2011, 55, 133-141

* If using -dixel option with TDI contrast only:<br>Smith, R.E., Tournier, J-D., Calamante, F., Connelly, A. A novel paradigm for automated segmentation of very large whole-brain probabilistic tractography data sets. In proc. ISMRM, 2011, 19, 673

* If using -dixel option with any other contrast:<br>Pannek, K., Raffelt, D., Salvado, O., Rose, S. Incorporating directional information in diffusion tractography derived maps: angular track imaging (ATI). In Proc. ISMRM, 2012, 20, 1912

* If using -tod option:<br>Dhollander, T., Emsell, L., Van Hecke, W., Maes, F., Sunaert, S., Suetens, P. Track Orientation Density Imaging (TODI) and Track Orientation Distribution (TOD) based tractography. NeuroImage, 2014, 94, 312-336

* If using other contrasts / statistics:<br>Calamante, F.; Tournier, J.-D.; Smith, R. E. & Connelly, A. A generalised framework for super-resolution track-weighted imaging. NeuroImage, 2012, 59, 2494-2503

* If using -precise mapping option:<br>Smith, R. E.; Tournier, J.-D.; Calamante, F. & Connelly, A. SIFT: Spherical-deconvolution informed filtering of tractograms. NeuroImage, 2013, 67, 298-312 (Appendix 3)

---

MRtrix 0.3.12-1056-g72603c8e, built Dec 11 2015



**Author:** Robert E. Smith (r.smith@brain.org.au) and J-Donald Tournier (d.tournier@brain.org.au)

**Copyright:** Copyright (C) 2008 Brain Research Institute, Melbourne, Australia.
This is free software; see the source for copying conditions.
There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

