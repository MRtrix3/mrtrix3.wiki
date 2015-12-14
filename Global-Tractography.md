## Introduction

<img align="right" src="http://ars.els-cdn.com/content/image/1-s2.0-S1053811915X00164-cov150h.gif">
Global tractography is the process of finding the full track configuration that best explains the measured DWI data. As opposed to streamline tracking, global tractography is less sensitive to noise, and the density of the resulting tractogram is directly related to the data at hand.

As of version 3.0, MRtrix supports global tractography using a multi-tissue spherical convolution model, as introduced in [Christiaens et al. (2015)](http://www.sciencedirect.com/science/article/pii/S1053811915007168). This method extends the method of [Reisert et al. (2011)](http://www.sciencedirect.com/science/article/pii/S1053811910011973) to multi-shell response functions, estimated from the data, and adopts the multi-tissue model presented in [Jeurissen et al. (2014)](http://www.sciencedirect.com/science/article/pii/S1053811914006442) to account for partial voluming.



## User guide

The most common use will be:
```
tckglobal dwi.mif wmr.txt -riso csfr.txt -riso gmr.txt -mask mask.mif -niter 1e8 -fod fod.mif -fiso fiso.mif tracks.tck
```
In this example, `dwi.mif` is the input dataset, including the gradient table, and `tracks.tck` is the output tractogram.


### Input response functions

Input response functions for (single fibre) white matter, grey matter, and CSF can be estimated from the data in prior tissue segmentations, as described in [Jeurissen et al. (2014)](http://www.sciencedirect.com/science/article/pii/S1053811914006442) and [Christiaens et al. (2015)](http://www.sciencedirect.com/science/article/pii/S1053811915007168). MRtrix provides a script `msdwi2response` which implements the response estimation.


### Parameters

(refer to the command help docs)


### Ancillary outputs

`-fod`: Outputs the fODF as an image of spherical harmonics coefficients. The fODF is obtained by adding apodised PSFs along the directions of all segments in a voxel, akin to track orientation distribution imaging (TODI, [Dhollander et al., 2014](http://www.sciencedirect.com/science/article/pii/S1053811913012676)). However, as global tractography matches the track density to the underlying data, the distinction between both is mute.

`-fiso`: Outputs the estimated density of all isotropic tissue components, as multiple volumes in one 4-D image in the same order as their respective `-riso` kernels were provided.

`-eext`: Outputs the residual data energy image, including the L<sub>1</sub>-penalty imposed by the particle potential.



## References

1. D. Christiaens, M. Reisert, T. Dhollander, S. Sunaert, P. Suetens, and F. Maes. _Global tractography of multi-shell diffusion-weighted imaging data using a multi-tissue model._ NeuroImage, 123 (2015) pp. 89–101

2. M. Reisert, I. Mader, C. Anastasopoulosb, M. Weigela, S. Schnella, and V. Kiseleva. _Global fiber reconstruction becomes practical._ NeuroImage, 54 (2011) pp. 955–962

3. B. Jeurissen, J.D. Tournier, T. Dhollander, A. Connelly, and J. Sijbers. _Multi-tissue constrained spherical deconvolution for improved analysis of multi-shell diffusion MRI data._ NeuroImage, 103 (2014), pp. 411–426

4. T. Dhollander, L. Emsell, W.V. Hecke, F. Maes, S. Sunaert, and P. Suetens. _Track Orientation Density Imaging (TODI) and Track Orientation Distribution (TOD) based tractography._ NeuroImage, 94 (2014), pp. 312–336