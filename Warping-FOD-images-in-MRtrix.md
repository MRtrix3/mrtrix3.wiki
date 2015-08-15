## Warping FOD images in MRtrix

Registration tools in MRtrix are under development. However, you can currently warp images using non-linear transformations generated from any other registration package using `mrtransform`. This can be useful if you wish to spatially normalise FOD images that require reorientation of each FOD. Reorientation is currently performed in `mrtransform` using [apodised point spread reorientation](http://www.ncbi.nlm.nih.gov/pubmed/22183751).

Please note that image warping and FOD reorientation are currently only available in the [updated_syntax](https://github.com/MRtrix3/mrtrix3/tree/updated_syntax) branch. Also note that branch is under development and therefore only some MRtrix commands are available. 

**To change the git branch**:

1. `git fetch`
2. `git checkout updated_syntax`
3. `./configure && ./build`

**To warp a FOD image using transformations generated from another package:**

1. Generate an identity warp using the input moving image (i.e. the image you wish to warp):
    ```
warpinit input_fod_image.mif identity_warp[].nii
````

2. Transform the identity warp using your registration of choice to compute a MRtrix compatible deformation field. For example if you are using the ANTs registration package:
   ```bash
for i in {0..2}; 
  do
    WarpImageMultiTransform 3 identity_warp${i}.nii mrtrix_warp{i}.nii -R template.nii ants_warp.nii ants_affine.txt;
done
```

3. Warp the FOD image using MRtrix. Note that FOD reorientation will automatically be applied if the number of volumes in the 4th dimension equals the number of coefficients in an antipodally symmetric spherical harmonic series (i.e. 6, 15, 28 etc). Also note that [FOD modulation](http://www.ncbi.nlm.nih.gov/pubmed/22036682) can be applied using the `-modulation`. This preserves the total apparent fibre density across the width of each bundle before and after warping.
    ```
mrtransform input_fod_image.mif -warp mrtrix_warp[].nii warped_fod_image.mif
```

 


