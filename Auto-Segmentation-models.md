CERR includes a library of deep Learning-based auto-segmentation models. The models are distributed via [Singularity container](https://sylabs.io/) technology to ensure reproducibility across operating systems. Models for auto-segmenting the following sites/modalities/organs are available.

| SITE          | Modality    | ORGAN/S         | Model/Framework  |  Reference    | Singularity container download |
| ------------- |:-------------:|:-------------:| -----: |:-------------:|:-------------:|
|   LUNG    |  CT  | Heart, Heart Structures, Pericardium, Atria, Ventricles      |DeepLab, Pytorch     | Haq et al, Physics and Imaging in Radiation Oncology, Vol 14, pp 61-66, 2020 https://doi.org/10.1016/j.phro.2020.05.009  | [coming soon](https://github.com/cerr/CERR/wiki/Auto-Segmentation-models) |
|   LUNG    |  CT|  Nodules     |incremental MRRN, Keras, Tensorflow     | Jiang et al, IEEE Transactions on Medical Imaging, 38(1): 134 – 144  https://doi.org/10.1109/TMI.2018.2857800 | [coming soon](https://github.com/cerr/CERR/wiki/Auto-Segmentation-models) |
|   Prostate    |  MRI  | Bladder, Prostate and Seminal Vesicles (CTV), Penile Bulb, Rectum, Urethra and Rectal Spacer     |DeepLabV3+, Tensorflow-GPU     | Elguindi et al, Physics and Imaging in Radiation Oncology, Vol.12, pp. 80-86, 2019, https://doi.org/10.1016/j.phro.2019.11.006  | [coming soon](https://github.com/cerr/CERR/wiki/Auto-Segmentation-models) |
|   Head & Neck    |  CT  | Parotids (left, right),  Submandibulars (left, right), Mandible and Brain Stem     |Self Attention, Pytorch     |   Jiang et al, https://arxiv.org/abs/1909.05054  | [coming soon](https://github.com/cerr/CERR/wiki/Auto-Segmentation-models) |
|   Head & Neck    |  CT  | masseters (left, right),  medial pterygoids (left, right), pharyngeal constrictor muscle and larynx     |DeepLabV3+, Pytorch     |   Iyer et al, https://www.biorxiv.org/content/10.1101/772178v1.full  | [coming soon](https://github.com/cerr/CERR/wiki/Auto-Segmentation-models) |


#### The following segmentation algorithms are currently supported:
1. Heart Segmentation Container:
   * CT_Atria_DeepLab
   * CT_Heart_DeepLab
   * CT_HeartStructure_DeepLab
   * CT_Pericardium_DeepLab
   * CT_Ventricles_DeepLab
2. MR_Prostate_DeepLab
   * Bladder
   * Prostate and Seminal Vesicles (CTV)
   * Penile Bulb
   * Rectum
   * Urethra
   * Rectal Spacer     
3. MR_Lung_TumorAware
4. CT_Lung_incrMRRN
   * Lung Nodules
5. CT_HeadAndNeck_SelfAttention
   * Parotids (Left and Right)
   * Submandibulars (Left and Right)
   * Mandible
   * Brain Stem
5. CT_SwallowingAndChewing_DeepLabV3
   * Masseters(Left and Right)
   * Medial pterygoids (Left and Right)
   * Larynx
   * Pharyngeal constrictor muscle

## Steps to auto-segment

### **Install Dependencies**

* You will need a Linux system to run the models. Download [Singularity](https://www.sylabs.io/guides/3.0/user-guide/quick_start.html) 3.0 or above on the Linux system. If you are using Windows operating system, [here](https://github.com/cerr/CERR/wiki/Singularity-on-Vagrant) are instructions to set-up Singularity over Vagrant.


* The models can be executed on CPU as well as GPU. 
If using a GPU, it requires an NVIDIA GPU and the associated CUDA-capable driver. 

### **Download the segmentation container**
Deep learning-based segmentation models along with all the dependencies are available in ready-to-use containers hosted at MSKCC. Please request the download link. 

### **Update configuration**
Configuration files specify various settings required to run the auto-segmentation model. The template configuration files come with CERR and are located at [.../.../CERR/CERR_core/Contouring/models/ModelConfigurationFiles](https://github.com/cerr/CERR/tree/master/CERR_core/ModelImplementationLibrary/SegmentationModels/ModelConfigurations). Edit the file corresponding to the algorithm to be used by providing settings specific to your dataset. 

Video showing location of Model Config files in CERR (View in full screen and HD):

<a href="http://www.youtube.com/watch?feature=player_embedded&v=DXPnYMvHUf8" target="_blank"><img src="http://img.youtube.com/vi/DXPnYMvHUf8/0.jpg" alt="Navigate to the Model Config file in CERR" width="240" height="180" border="10" /></a>

#### The following pre-processing options are currently supported by CERR:
1. **Cropping**:

 * **crop_fixed_amt** : Crop to user-input extents (row_start, row_end, column_start, column_end, slice_start,  slice_end). 	


 * **crop_to_bounding_box**    :  Crop to bounding box enclosing one the structures to be segmented for the 3d volume.

 * **crop_to_bounding_box_2d** :  Crop to bounding box enclosing one the structures to be segmented for the 2d slice.

 * **crop_to_str**             :  Crop to bounding box enclosing any available structure for the 3d volume.

 * **crop_to_str_2d**          :  Crop to bounding box enclosing any available structure for the 2d slice.

 * **crop_around_center**      :  Crop by user-input margin from the center of the image. 

 * **crop_pt_outline**         :  Automatically extract patient outline for 3d volume, save as structure if flag set.

 * **crop_pt_outline_2d**      :  Automatically extract patient outline for each 2d slice.

 * **crop_shoulders**          :  Crop shoulders and generates mask.

 * **crop_sup_inf**            :  
 
   Multiple cropping operations can be applied sequentially using the union and intersection operators as in the example below.


   A snippet from the CT_Atria_DeepLab configuration file - which has parameters defined for the Atria segmentation 
   algorithm. It uses the "crop_to_str" with "union" operator. It combines the two structures and crops around the entire 
   area. 
   ![](https://github.com/cerr/wiki-images/blob/master/Atria_Config_img.JPG)


2. **Resizing**:

   * **pad3d** 

   * **pad2d** 

   * **bilinear** 

   * **bicubic** 

   * **sinc**

### **Create a Session Directory**
Evaluation of an algorithm creates a temporary session directory which gets deleted once the execution of segmentation model finishes. User needs to provide a "writable" location to let CERR create this temporary directory. We suggest making a new directory on the server to house temporary sessions.

### **Create a Results Directory**
CERR will write the resulting DICOM RTSTRUCT as well as .mat file to this output results directory. We suggest making a new "writable" directory on the server to house segmentation results.

### **Run segmentation**
Steps to run segmentation using Matlab and a source copy of CERR:

1. Define input variables, namely:

    $input_dicom_dir:  path to input directory containing the DICOM of a patient

    $output_dicom_dir: path to output directory to save segmentation results

    $session_dir:      path to create a temporary session directory

    $algorithm:        name of the segmentation algorithm to execute (refer to the currently supported segmentation 
                       algorithm names at the top). If one container consists multiple algorithms (ex. the heart 
                       segmentation algorithms are all hosted in 1 container), they can be executed together by 
                       specifying the algorithm names separated by the "^" sign. Ex.               
                       "CT_Heart_DeepLab^CT_Atria_DeepLab"

    $planCWrite:       "yes" or "no", will save the CERR planC file if set to "yes". This file can be opened in CERR viewer 
                       to see the final segmentation results on top of the original scan

    $container_path:   full path to of the container 


2. Add CERR to MATLAB path:

    `>> addpath(genpath('/path/to/CERR/'));`

3. Invoke the following function to start segmentation: 

  `>>runSegClinic('$input_dicom_dir','$output_dicom_dir','$session_dir','$algorithm','$planCWrite','$container_path')`


Here's a video showing the execution of the Heart and Atria segmentation hosted in a container (View in full screen and HD):

<a href="http://www.youtube.com/watch?feature=player_embedded&v=U6ldYq3L0v4" target="_blank"><img src="http://img.youtube.com/vi/U6ldYq3L0v4/0.jpg" alt="Navigate to the Model Config file in CERR" width="240" height="180" border="10" /></a>


    

