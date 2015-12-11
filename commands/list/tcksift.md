## Synopsis

    tcksift [ options ]  in_tracks in_fod out_tracks

- *in_tracks*: the input track file
- *in_fod*: input image containing the spherical harmonics of the fibre orientation distributions
- *out_tracks*: the output filtered tracks file

## Description

filter a whole-brain fibre-tracking data set such that the streamline densities match the FOD lobe integrals.


## Options

+ **-nofilter**<br>do NOT perform track filtering - just construct the model in order to provide output debugging images

+ **-output_at_counts counts**<br>output filtered track files (and optionally debugging images if -output_debug is specified) at specific numbers of remaining streamlines; provide as comma-separated list of integers

#### Options for setting the processing mask for the SIFT fixel-streamlines comparison model

+ **-proc_mask image**<br>provide an image containing the processing mask weights for the model; image spatial dimensions must match the fixel image

+ **-act image**<br>use an ACT five-tissue-type segmented anatomical image to derive the processing mask

#### Options affecting the SIFT model

+ **-no_fd_scaling**<br>by default, the fibre densities in voxels with grey matter partial volume contamination are scaled appropriately to compensate. <br>Provide this option to override this behaviour and not perform any scaling.

+ **-no_dilate_lut**<br>do NOT dilate FOD lobe lookup tables; only map streamlines to FOD lobes if the precise tangent lies within the angular spread of that lobe

+ **-make_null_lobes**<br>add an additional FOD lobe to each voxel, with zero integral, that covers all directions with zero / negative FOD amplitudes

+ **-remove_untracked**<br>remove FOD lobes that do not have any streamline density attributed to them; this improves filtering slightly, at the expense of longer computation time (and you can no longer do quantitative comparisons between reconstructions if this is enabled)

+ **-fd_thresh value**<br>fibre density threshold; exclude an FOD lobe from filtering processing if its integral is less than this amount (streamlines will still be mapped to it, but it will not contribute to the cost function or the filtering)

#### Options to make SIFT provide additional output files

+ **-csv file**<br>output statistics of execution per iteration to a .csv file

+ **-output_debug**<br>provide various output images for assessing & debugging performace etc.

+ **-out_selection path**<br>output a text file containing the binary selection of streamlines

#### Options to control when SIFT terminates filtering

+ **-term_number value**<br>number of streamlines - continue filtering until this number of streamlines remain

+ **-term_ratio value**<br>termination ratio - defined as the ratio between reduction in cost function, and reduction in density of streamlines.<br>Smaller values result in more streamlines being filtered out.

+ **-term_mu value**<br>terminate filtering once the SIFT proportionality coefficient reaches a given value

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

Smith, R. E.; Tournier, J.-D.; Calamante, F. & Connelly, A. SIFT: Spherical-deconvolution informed filtering of tractograms. NeuroImage, 2013, 67, 298-312

---

MRtrix 0.3.12-1056-g72603c8e, built Dec 11 2015



**Author:** Robert E. Smith (r.smith@brain.org.au)

**Copyright:** Copyright (C) 2008 Brain Research Institute, Melbourne, Australia.
This is free software; see the source for copying conditions.
There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

