As we all know, a compulsory step in spherical deconvolution is deriving the 'response function (RF)', which is used as the kernel during the deconvolution step. While some groups prefer to define this function using some _ad-hoc_ template function (e.g. a diffusion tensor with empirical diffusivities), the MRtrix authors are in preference of deriving this function directly from the image data, typically by averaging the diffusion signal from a set of empirically-determined 'single-fibre (SF)' voxels.

## The old heuristic

In the previous version of MRtrix, the recommended workflow for deriving this function was as follows:

* Erode a brain mask by a few voxels, to omit any voxels near the edge of the brain;

* Select those voxels within the mask that have a Fractional Anisotropy (FA) of 0.7 or greater;

* Align the signals within the selected voxels, by reorienting the primary eigenvector of the diffusion tensor onto the z-axis;

* Average the m=0 spherical harmonic coefficients of those voxels.

This heuristic was adequate in most cases; but we disliked the arbitrary FA threshold and the dependence on the diffusion tensor model, and had some undesirable features in terms of those voxels it selected as SF based on fractional anisotropy.

## The dwi2response algorithm

So when [this paper](http://www.sciencedirect.com/science/article/pii/S1053811913008367) came out, we were all hopeful that the response function estimation problem had been 'solved', and I wrote an encapsulated binary command called `dwi2response` to provide this functionality. For those not familiar with the publication, the basic workflow is as follows:

1. Initialise the response function using a relatively 'fat' profile, and the SF mask using all brain voxels.

2. Perform CSD in all single-fibre voxels.

3. Exclude from the SF voxel mask those voxels where the resulting FOD detects more than one discrete fibre population, e.g. using the ratio of the peak amplitudes of the first and second tallest peaks.

4. Re-calculate the response function using the updated SF voxel mask.

5. Return to step 2, repeating until some termination criterion is achieved.

For the sake of completeness, I will also list here my own modifications to the algorithm that were not a part of Chantal's publication:

* Initialise the response function at step 1 based on the mean and standard deviation of the input image data, rather than a template diffusion tensor.

* Use the ratio of fibre volumes (calculated as FOD lobe integrals), rather than peak amplitudes, to assess whether a voxel contains one or more fibre populations (there is _always_ more than one positive FOD lobe; it's just a matter of scale)

* Perform a second, more stringent pass of SF voxel exclusion, which introduces two more criteria that voxels must satisfy:

  - Dispersion: A measure of dispersion of an FOD lobe can be derived as the ratio between the integral (fibre volume) and the peak amplitude: as fibre dispersion increases, the peak amplitude decreases, but the fibre volume is unaffected, so this ratio increases. I calculate the minimum dispersion in any SF voxel (this is limited by spherical harmonic truncation), and the mean dispersion across all SF voxels, then set a threshold based on the following equation: `threshold = mean + (multiplier * (mean - min))`. The default multiplier is 1.0, but can be set manually using the `-dispersion_multiplier` option. This therefore aims to reject voxels from the mask that do in fact contain a single fibre population, but have significant orientation dispersion, and are therefore inappropriate for use in RF estimation.
  
  - Integral: One thing I noticed with my initial implementation was that the SF selection mask would contain both voxels containing partial volume with CSF (where the main FOD lobe is smaller than other SF voxels, but the voxel still qualifies as SF), and voxels with T2 shine-through (e.g. middle of the CST) where the FOD is considerably larger than elsewhere in the brain. Neither of these cases are ideal for use in RF estimation. Therefore, voxels may also be excluded from the SF mask based on statistics on the size of the main FOD lobe in all current SF voxels as follows: `threshold = mean +/- (multiplier * stdev)`. The default multiplier is 2.0, but can be set manually using the `-integral_multiplier` option. This therefore aims to reject voxels where the FOD is considerably larger or smaller than the other SF voxels.

Using data from our own typical data acquisitions, we have found this method to perform relatively well. However since releasing to the public, there have been a number of issues raised with the performance of the command; mostly this has been with respect to different data acquisitions (e.g. _ex vivo_ data, lower b-values, lower SNR): in these cases, CSD is not as effective at resolving crossing fibres, and therefore this heuristic struggles to differentiate between single-fibre and not-single-fibre voxels.

## Recommendations

Obviously we are always looking for better ways to perform RF estimation; but that's not of much use for people who are trying to crunch their cohorts right now.

Firstly, if you are having issues with `dwi2response` or have been under-whelmed by its performance, the first thing to do is run the command with the `-info` option; this will provide you with data regarding the pruning of voxels from the SF mask. Secondly, use the `-sf` option to see which voxels in your image have been selected as SF voxels. Thirdly, have a close look at your resulting FODs (using a RF estimated using any method), and think critically about the exclusion criteria that are in place and what effect they will have on your data. For instance, if voxels that visually appear to you to contain a single fibre population are being excluded by `dwi2response` (or the other way around, i.e. crossing-fibre voxels being included):

1. Have a look at the size and shape of both the primary FOD lobe and the smaller noisy ones;

2. Think about which of the three criteria (FOD size ratio, dispersion, integral) may have resulted in the exclusion of those voxels;

3. Try tweaking the relevant threshold in `dwi2response` and see if you can get the kind of results you're looking for, without resorting to manual ROI editing or tensor-based heuristics.

If you want to see precisely what the FODs look like at any particular iteration, you can also do the following:

1. Run `dwi2response` with the `-info` option.

2. From the terminal, copy the RF coefficients at the start of the iteration of interest, and save them into a text file.

3. Run `dwi2fod` using the response function from step 2.

## The manual alternative

Since `dwi2response` isn't a one-size-fits-all solution, we have also provided a second command, `sh2response`, that allows users to experiment with their own heuristics for defining both the single-fibre mask, and the fibre directions within those voxels. As a toy example, here's one way that it could be used in a similar manner to the old FA-based heuristic approach:

* Generate an SH representation of your DWI data: `amp2sh dwi.mif dwiSH.mif`

* Generate a SF mask based on an FA threshold: `maskfilter mask.mif erode - -npass 3 | dwi2tensor dwi.mif tensor.mif -mask -; tensor2metric tensor.mif -fa - | mrthreshold - sf.mif -abs 0.7`

* Generate a vector direction image using the tensor model: `tensor2metric tensor.mif -vector dirs.mif`

* Generate a response function: `sh2response dwiSH.mif sf.mif dirs.mif response.txt`

## dwi2response on multi-shell data

`dwi2response` is not designed to operate on multi-shell data; it uses single-shell CSD internally to estimate FODs and reject single-fibre voxels, and will prompt an initial warning if you provide multi-shell data and do not manually specify your shell of interest.

If you are looking to use `dwi2response` to get per-shell response functions _within a single session_ (that is, the shells contain data from the same subject and are sampled on the same voxel grid), then it is not necessarily optimal to just run `dwi2response` separately on each individual shell. It is important here to understand that `dwi2response` is in fact encapsulating two separate steps: _single-fibre voxel selection_, and _DWI signal averaging_ of those single-fibre voxels. From this logic, if it is possible to identify (using any method) a set of voxels believed to each contain a single fibre population, then there is no reason why this set of voxels should be any different from one _b_-value shell to the next. The fact that `dwi2response` gives a different set of voxels when using different _b_-value shells to optimise the single-fibre voxel selection is due to `dwi2response` being imperfect. The number of underlying fibre populations in a given volume of biological WM doesn't magically change when you apply a different _b_-value!

Therefore, in this scenario, I would recommend using whichever shell `dwi2response` works best with (either the highest _b_-value, or around _b_=3000 if the SNR at higher _b_-values is too low) to obtain the single-fibre voxel mask (using the `-sf` option in `dwi2response`), then use the manual approach outlined above to estimate a response function for each shell. In the future, when multi-shell, multi-tissue CSD is released, this process will likely be encapsulated into a convenience script.

