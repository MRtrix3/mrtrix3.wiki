Registration tools in MRtrix are under development. However, you can currently warp images using non-linear transformations generated from any other registration package using `mrtransform`. This can be useful if you wish to spatially normalise FOD images that require reorientation of each FOD. Reorientation is currently performed in `mrtransform` using [apodised point spread reorientation](http://www.ncbi.nlm.nih.gov/pubmed/22183751).

Please note that image warping and FOD reorientation are currently only available in the [updated_syntax](https://github.com/MRtrix3/mrtrix3/tree/updated_syntax) branch. Also note that this branch is currently under development and has not yet been tested thoroughly on Windows or Mac. The updated_syntax will branch will be merged with master in the near future, however for now we recommend cloning this branch into a separate folder. 

**Clone the git branch:**

1. Install [Eigen](http://eigen.tuxfamily.org/) dependency: `sudo apt-get install libeigen3-dev` (Ubuntu)
2. `git clone -b updated_syntax https://github.com/MRtrix3/mrtrix3.git mrtrix3_updated`
3. `cd mrtrix3_updated`
4. `./configure && ./build`


**To warp a FOD image using transformations generated from another package:**

1. **Generate an identity warp** using the input moving image (i.e. the image you wish to warp):
    ```
warpinit input_fod_image.mif identity_warp[].nii
````

2. **Compute a MRtrix compatible warp** by transforming the identity warp using your registration of choice. For example if you are using the ANTs registration package:
   ```bash
for i in {0..2}; 
  do;
    WarpImageMultiTransform 3 identity_warp${i}.nii mrtrix_warp{i}.nii -R template.nii ants_warp.nii ants_affine.txt;
done;
```

3. **Correct the mrtrix warp**. When transforming `identity_warp.nii` and producing the mrtrix_warp images, most registration packages will output 0.0 as the default value when the transformation maps outside the input image. This will result in many voxels in the output mrtrix_warp (which is a deformation field) pointing to the origin (0.0, 0.0, 0,0), particularly around the edge of the warp if an affine registration was performed. To correct this and convert all voxels with 0.0,0.0,0.0 to nan,nan,nan (suitable for `mrtransform`):
    ```
warpcorrect mrtrix_warp[].nii mrtrix_warp_corrected.mif
```

4. **Warp the FOD image**. Note that FOD reorientation will automatically be applied if the number of volumes in the 4th dimension equals the number of coefficients in an antipodally symmetric spherical harmonic series (i.e. 6, 15, 28 etc). Also note that [FOD modulation](http://www.ncbi.nlm.nih.gov/pubmed/22036682) can be applied using the `-modulation`. This preserves the total apparent fibre density across the width of each bundle before and after warping.
    ```
mrtransform input_fod_image.mif -warp mrtrix_warp_corrected.mif warped_fod_image.mif
```

 


