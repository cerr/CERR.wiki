The available pre-processing options for building and deploying deep learning-based segmentation models are described below. 

 ### A. Resampling  
 CERR supports resampling to smoothly interpolate images to the voxel resolution (in cm) specified by the user through any of the following methods: sinc, linear, cubic, spline, makima, nearest.

 ### B. Cropping

 * **crop_fixed_amt** : Crop to user-input extents (row_start, row_end, column_start, column_end, slice_start,  slice_end). 	

Original image             |  Crop by fixed amount [100,400, 50,450]
:-------------------------:|:-------------------------:
![](https://github.com/cerr/wiki-images/blob/master/orig_img_for_crop_fixed_amt.png)  |  ![](https://github.com/cerr/wiki-images/blob/master/crop_fixed_amt.png)

 * **crop_to_bounding_box** :  Crop to bounding box enclosing one the structures to be segmented. Bounding box extents are computed from 3D mask (uniform across slices).
 * **crop_to_bounding_box_2d** :  Crop to bounding box enclosing one the structures to be segmented. Bounding box extents are computed on each slice.

Original image             |  Crop to bounding box around parotid gland
:-------------------------:|:-------------------------:
![](https://github.com/cerr/wiki-images/blob/master/orig_img_for_crop_to_bounding_box.png)  |  ![](https://github.com/cerr/wiki-images/blob/master/crop_to_str.png)


 * **crop_to_str**          :  Crop to bounding box enclosing any available structure. Bounding box extents are computed from 3D mask (uniform across slices).
 * **crop_to_str_2d**          :  Crop to bounding box enclosing any available structure. Bounding box extents are computed on each slice.

Original image             |  Crop to bounding box around lungs
:-------------------------:|:-------------------------:
![](https://github.com/cerr/wiki-images/blob/master/orig_img_for_crop_fixed_amt.png)  |  ![](https://github.com/cerr/wiki-images/blob/master/crop_pt_bounding_box.png)

 * **crop_around_center**   :  Crop by user-input margin from the center of the image. 

Original H&N CT image             |  Crop around center
:-------------------------:|:-------------------------:
![](https://github.com/cerr/wiki-images/blob/master/orig_img_for_crop_fixed_amt.png)  |  ![](https://github.com/cerr/wiki-images/blob/master/crop_around_center.png)

 * **crop_pt_outline**      :  Automatically extract patient outline and crop to bounding box. Bounding box extents are computed from 3D mask (uniform across slices).
* **crop_pt_outline_2d**      :  Automatically extract patient outline and crop to bounding box. Bounding box extents are computed on each slice.

Original H&N CT image             |  Crop to bounding box around patient outline
:-------------------------:|:-------------------------:
![](https://github.com/cerr/wiki-images/blob/master/orig_img_for_crop_shoulders.png)  |  ![](https://github.com/aditiiyer/wiki-images/blob/master/crop_pt_outline.png)

* **crop_sup_inf**        : Restrict superior & inferior extents based on user-input structure mask.
 
   Multiple cropping operations can be chained by providing a list of cropping operations(to be applied sequentially) and 
   associated operators (union, intersection).

 ### C. Resizing
 CERR supports resizing images through any of the following methods:

 * **none** : No resizing (default).  
 * **pad2d** : Pad with zeros around the bounding box computed on each slice. Used with 2D (slice-wise) crop options.
 * **pad3d** : Pad with zeros around the bounding box computed across slices.  
 Interpolation methods -  'bilinear', 'bicubic' ,'sinc'.  

* *Note*: To resize by padding, the input image dimensions (following cropping, if selected) are required to be smaller than the target dimensions. 

 ### D. Transforming image orientation
 Images may be exported in axial, sagittal and coronal orientations as specified through the "view" field.
 *Note*: Input scans are assumed to be in axial orientation.

 ### E. Populating image channels
 Image channels are specified as a list, with each member the "imageType" and "slice" subfields. The image type field can be used to populate 
 channels with the original or [filtered](https://github.com/cerr/CERR/wiki/Texture-calculation) images. Each channel may populated with the 
 current, previous (current-n) or following (current+n) images as defined 
 in the "slice" field.

## Configuring pre-processing parameters

Pre-processing parameters are defined through JSON-format configuration files. 
* [Examples](https://github.com/cerr/CERR/wiki/Building-Deep-Learning-Segmentation-Models).
