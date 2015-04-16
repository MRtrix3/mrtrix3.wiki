We expect that a number of users will be wanting to use MRtrix3 for the analysis of data from the Human Connectome Project (HCP). These data do however present some interesting challenges from a processing perspective. Here I will try to list a few ideas, as well as issues that do not yet have a robust solution; I hope that any users out there with experience with these data will also be able to contribute with ideas or suggestions.

#### Do my tracking parameters need to be changed for HCP data?

Probably. For instance, the default parameters for length criteria are currently set based on the voxel size rather than absolute values (so e.g. animal data will still get sensible defaults). With such high resolution data, these may not be appropriate. The default maximum length is 100 times the voxel size, or only 125mm at 1.25mm isotropic; this would preclude reconstruction of a number of long-range pathways in the brain, so should be overridden with something more sensible. The minimum length is more difficult, but in the absence of a better argument I'd probably stick with the default (5 x voxel size, or 2 x voxel size if ACT is used).

Also, the default step size for iFOD2 is 0.5 times the voxel size; this will make the track files slightly larger than normal, and will also make the tracks slightly more jittery, but actually disperse slightly less over distance, than standard resolution data. People are free to experiment with the relevant tracking parameters, but we don't yet have an answer for how these things should ideally behave.

#### Is it possible to use data from all shells in CSD?

Not yet. We are working on inclusion of [Multi-Shell Multi-Tissue (MSMT) CSD](http://www.sciencedirect.com/science/article/pii/S1053811914006442) into MRtrix3, and hopefully it will be there soon. For now, any command in MRtrix that operates on diffusion data will by default automatically select the largest b-value shell for processing.

#### The image data include information on gradient non-linearities. Can I make use of this?

Again, unfortunately not yet. Making CSD compatible with such data is more difficult than other diffusion models, due to the canonical response function assumption. To me, there are two possible ways that this could be handled:

* Use the acquired diffusion data to interpolate / extrapolate predicted data on a fixed b-value shell.

* Generate a representation of the response function that can be interpolated / extrapolated as a function of b-value, and therefore choose an appropriate response function per voxel.

Work is underway to solve these issues, but there's nothing available yet. For those wanting to pursue their own solution, bear in mind that the gradient non-linearities will affect both the effective b-value _and_ the effective diffusion sensitisation directions in each voxel. Otherwise, the FODs look entirely reasonable without these corrections...

#### The anatomical tissue segmentation for ACT from `act_anat_prepare_fsl` seems even worse than for 'normal' data...?

The combination of high spatial resolution and high receiver coil density results in a pretty high noise level in the middle of the brain. This in turn can trick an intensity-based segmentation like FSL's FAST into mislabeling things; it just doesn't have the prior information necessary to disentangle what's in there. I haven't looked into this in great detail, but I would very much like to hear if users have discovered more optimal parameters for FAST, or alternative segmentation software, for which they have been impressed by the results.

#### Why does SIFT crashes on my system even though it's got heaps of RAM?

The main memory requirement for SIFT is that for every streamline, it must store a list of every [fixel](https://github.com/jdtournier/mrtrix3/wiki/Dixels-and-Fixels) traversed, with an associated streamline length through each voxel. With a spatial resolution approximately double that of 'standard' DWI, the number of unique fixels traversed by each streamline will go up by a factor of around 3, with a corresponding increase in RAM usage. There is literally nothing I can do to reduce the RAM usage of SIFT; it's fully optimised.

One thing you can do however, is just down-scale the FOD image prior to running SIFT: `mrresize in.mif out.mif -scale 0.5 -interp sinc`. This will reduce the RAM usage to more manageable levels, and realistically probably won't have that much influence on the algorithm anyway. Importantly you can still use the high-resolution data for tracking (or indeed anything else); it's only the SIFT step that has the high RAM usage. And using `mrresize` rather than some other software to do the downsampling will ensure that the down-sampled image is still properly aligned with the high-resolution image in scanner space.

