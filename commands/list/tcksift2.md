## Synopsis

    tcksift2 [ options ]  in_tracks in_fod out_weights

- *in_tracks*: the input track file
- *in_fod*: input image containing the spherical harmonics of the fibre orientation distributions
- *out_weights*: output text file containing the weighting factor for each streamline

## Description

successor to the SIFT method; instead of removing streamlines, use an EM framework to find an appropriate cross-section multiplier for each streamline


## Options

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

+ **-out_coeffs path**<br>output text file containing the weighting coefficient for each streamline

#### Regularisation options for SIFT2

+ **-reg_tikhonov value**<br>provide coefficient for regularising streamline weighting coefficients (Tikhonov regularisation)

+ **-reg_tv value**<br>provide coefficient for regularising variance of streamline weighting coefficient to fixels along its length (Total Variation regularisation)

#### Options for controlling the SIFT2 optimisation algorithm

+ **-min_td_frac fraction**<br>minimum fraction of the FOD integral reconstructed by streamlines; if the reconstructed streamline density is below this fraction, the fixel is excluded from optimisation

+ **-min_iters count**<br>minimum number of iterations to run before testing for convergence; this can prevent premature termination at early iterations if the cost function increases slightly

+ **-max_iters count**<br>maximum number of iterations to run before terminating program

+ **-min_factor factor**<br>minimum weighting factor for an individual streamline; if the factor falls below this number the streamline will be rejected entirely (factor set to zero)

+ **-min_coeff coeff**<br>minimum weighting coefficient for an individual streamline; similar to the '-min_factor' option, but using the exponential coefficient basis of the SIFT2 model; these parameters are related as: factor = e^(coeff). Note that the -min_factor and -min_coeff options are mutually exclusive - you can only provide one

+ **-max_factor factor**<br>maximum weighting factor that can be assigned to any one streamline

+ **-max_coeff coeff**<br>maximum weighting coefficient for an individual streamline; similar to the '-max_factor' option, but using the exponential coefficient basis of the SIFT2 model; these parameters are related as: factor = e^(coeff). Note that the -max_factor and -max_coeff options are mutually exclusive - you can only provide one

+ **-max_coeff_step step**<br>maximum change to a streamline's weighting coefficient in a single iteration

+ **-min_cf_decrease frac**<br>minimum decrease in the cost function (as a fraction of the initial value) that must occur each iteration for the algorithm to continue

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

Smith, R. E.; Tournier, J.-D.; Calamante, F. & Connelly, A. SIFT2: Enabling dense quantitative assessment of brain white matter connectivity using streamlines tractography. NeuroImage, doi:10.1016/j.neuroimage.2015.06.092

---

MRtrix 0.3.12-1056-g72603c8e, built Dec 11 2015



**Author:** Robert E. Smith (r.smith@brain.org.au)

**Copyright:** Copyright (C) 2008 Brain Research Institute, Melbourne, Australia.
This is free software; see the source for copying conditions.
There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

