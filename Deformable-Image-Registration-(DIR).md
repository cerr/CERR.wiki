Deformable Image Registration (DIR) is available in CERR. Three commonly available software packages are enabled for use: Plastimatch, Elastix & ANTs. Examples of implementation and usage are provided below.


### Workflow
* [register_scans](https://github.com/cerr/CERR/blob/master/CERR_core/ImageRegistration/register_scans.m) - this routine accepts image input for moving and target images in multiple formats (planC, MHA, NIfTI) and generates the deformation mapping with the user-specified registration software and algorithm. 


The resulting deformation mapping can be used to transform scans, label maps and RT dose into the fixed space. Or, pass the "inverseFlag" to use the deformation inverse to match fixed to moving space.
* [warp_scan](https://github.com/cerr/CERR/blob/master/CERR_core/ImageRegistration/warp_scan.m) - apply the generated deformation to another scan in moving image space to match target space.
* [warp_structures](https://github.com/cerr/CERR/blob/master/CERR_core/ImageRegistration/warp_structures.m) - deform a structure or label map to target space (nearest neighbor interpolation)
* [warp_dose](https://github.com/cerr/CERR/blob/master/CERR_core/ImageRegistration/warp_dose.m) - warp RT dose distribution


### Deformable Registration Software Links
Plastimatch [https://plastimatch.org/](https://plastimatch.org/)

Elastix [https://elastix.lumc.nl/](https://elastix.lumc.nl/)

ANTs [http://stnava.github.io/ANTs/](http://stnava.github.io/ANTs/)