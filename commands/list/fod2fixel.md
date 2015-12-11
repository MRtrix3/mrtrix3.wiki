## Synopsis

    fod2fixel [ options ]  fod

- *fod*: the input fod image.

## Description

use a fast-marching level-set method to segment fibre orientation distributions, and save parameters of interest as fixel images


## Options

+ **-mask image**<br>only perform computation within the specified binary brain mask image.

#### Metric values for fixel-based sparse output images

+ **-afd image**<br>store the total Apparent Fibre Density per fixel (integral of FOD lobe)

+ **-peak image**<br>store the peak FOD amplitude per fixel

+ **-disp image**<br>store a measure of dispersion per fixel as the ratio between FOD lobe integral and peak

#### FOD FMLS segmenter options

+ **-fmls_ratio_integral_to_neg value**<br>threshold the ratio between the integral of a positive FOD lobe, and the integral of the largest negative lobe. Any lobe that fails to exceed the integral dictated by this ratio will be discarded.

+ **-fmls_ratio_peak_to_mean_neg value**<br>threshold the ratio between the peak amplitude of a positive FOD lobe, and the mean peak amplitude of all negative lobes. Any lobe that fails to exceed the peak amplitude dictated by this ratio will be discarded.

+ **-fmls_peak_value value**<br>threshold the raw peak amplitude of positive FOD lobes. Any lobe for which the peak amplitude is smaller than this threshold will be discarded.

+ **-fmls_no_thresholds**<br>disable all FOD lobe thresholding; every lobe with a positive FOD amplitude will be retained.

+ **-fmls_peak_ratio_to_merge value**<br>specify the amplitude ratio between a sample and the smallest peak amplitude of the adjoining lobes, above which the lobes will be merged. This is the relative amplitude between the smallest of two adjoining lobes, and the 'bridge' between the two lobes. A value of 1.0 will never merge two peaks into a single lobe; a value of 0.0 will always merge lobes unless they are bisected by a zero crossing.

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

Reference for the FOD segmentation method:<br>Smith, R. E.; Tournier, J.-D.; Calamante, F. & Connelly, A. SIFT: Spherical-deconvolution informed filtering of tractograms. NeuroImage, 2013, 67, 298-312 (Appendix 2)

---

MRtrix 0.3.12-1056-g72603c8e, built Dec 11 2015



**Author:** Robert E. Smith (robert.smith@florey.edu.au)

**Copyright:** Copyright (C) 2008 Brain Research Institute, Melbourne, Australia.
This is free software; see the source for copying conditions.
There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

