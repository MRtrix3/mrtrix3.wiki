For those users moving to MRtrix3 from the old MRtrix 0.2.x software, hopefully this list will be useful in finding the equivalent command names for the functionalities that they are accustomed to. Although it may be frustrating at first having so many commands with different names, we thought long and hard about the new command naming scheme, and hope that (eventually?) people will agree that it makes sense and allows users to easily find those commands that are relevant for their data.

And as always, type the binary name with no arguments to see the help file for the command.

---

`MRtrix 0.2.x      -> MRtrix3`

`average           -> mrmath` (use `mean` statistic as second argument, and `-axis` option)

`cat_tracks        -> tckedit` (just provide multiple input files)

`cleanup_ANTS_warp ->` no equivalent

`csdeconv          -> dwi2fod`

`dicom_filename    ->` no equivalent, though see `dcmread`

`dir2amp           -> peaks2amp`

`disp_profile      -> shview`

`dwi2SH            -> amp2sh`

`dwi2tensor        -> dwi2tensor`

`erode             -> maskfilter` (use `erode` or `dilate` as second argument)

`estimate_response -> sh2response` or `dwi2response` (see instructions for both; `dwi2response` is more automated)

`filter_tracks     -> tckedit`

`find_SH_peaks     -> sh2peaks`

`gen_ROI           ->` no equivalent

`gen_WM_mask       ->` no equivalent (was never recommended anyway)

`gen_unit_warp     -> warpinit`

`gendir            -> dirgen`

`import_tracks     -> tckimport`

`median3D          -> mrfilter` (use `median` as second argument)

`mrabs             -> mrcalc` (use `-abs` operator)

`mradd             -> mrmath` (specify `sum` as the operator after all of the input images, but before the output image path)

`mrcat             -> mrcat`

`mrconvert         -> mrconvert`

`mrinfo            -> mrinfo`

`mrmult            -> mrmath` (specify `product` as the operator after all of the input images, but before the output image path)

`mrstats           -> mrstats`

`mrtransform       -> mrtransform`

`mrview            -> mrview`

`normalise_tracks  -> tcknormalise`

`read_dicom        -> dcmread`

`read_ximg         ->` no equivalent

`resample_tracks   ->` no equivalent (though check the `-upsample` and `-downsample` options in `tckedit`)

`sample_tracks     ->` no equivalent (yet)

`sdeconv           ->` no equivalent

`select_tracks     -> tckedit`

`streamtrack       -> tckgen`

`tensor2ADC        -> tensor2metric` (with `-adc` option)

`tensor2FA         -> tensor2metric` (with `-fa` option)

`tensor2vector     -> tensor2metric` (with `-vector` option)

`tensor_metric     -> tensor2metric`

`threshold         -> mrthreshold` (note that automatic threshold parameter determination is done using a different heuristic to the 0.2 command)

`track_info        -> tckinfo`

`tracks2prob       -> tckmap`

`tracks2vtk        ->` no equivalent

`truncate_tracks   -> tckedit` (use `-number` option)
