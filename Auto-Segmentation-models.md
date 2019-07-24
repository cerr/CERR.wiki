CERR includes a library of deep Learning-based auto-segmentation models. The models are distributed via Singularity container technology to ensure reproducibility across operating systems. Models for auto-segmenting the following modalities/organs are available.

| SITE          | Modality    | ORGAN/S         | Model/Framework  |  Reference    |
| ------------- |:-------------:|:-------------:| -----: |:-------------:|
|   LUNG    |  CT  | Heart, Heart Structures, Pericardium, Atria, Ventricles      |DeepLab, Pytorch     | Haq et al (AAPM 2019 oral presentation)  |
|   LUNG    |  CT|  Nodules     |incremental MRRN, Keras, Tensorflow     | Jiang et al, IEEE Transactions on Medical Imaging, 38(1): 134 – 144  |
|   Prostate    |  MRI  | Bladder, Prostate and Seminal Vesicles (CTV), Penile Bulb, Rectum, Urethra and Rectal Spacer     |DeepLabV3+, Tensorflow-GPU     | Elguindi et al (manuscript under review in the Green Journal)   |
|   Head & Neck    |  CT  | masseters (left, right),  medial pterygoids (left, right), constrictor muscles (superior, middle, inferior) and larynx     |DeepLabV3+, Pytorch     |   Iyer et al (Manuscript in preparation)     |

## Set-up/dependencies
Along with [CERR](https://github.com/cerr/CERR/wiki), the following dependencies are required to run deep-learning auto-segmentation models
* Singularity 3.0 or above
* CUDA-capable driver

If you are using Windows operating system, [here](https://github.com/cerr/CERR/wiki/Singularity-on-Vagrant) are instructions to set-up Singularity over Vagrant.

## Example
The following segmentation algorithms are currently supported:

1. CT_Atria_DeepLab
2. CT_Heart_DeepLab
3. CT_HeartStructure_DeepLab
4. CT_Pericardium_DeepLab
5. CT_Ventricles_DeepLab
6. MR_Prostate_DeepLab
7. MR_Lung_TumorAware
8. CT_Lung_incrMRRN

To run any of these algorithms, follow the steps below:

### **Configure**

Various pre-processing settings required for models are defined in configuration files located at [CERR/CERR_core/Contouring/models/ModelConfigurationFiles](https//github.com/cerr/CERR/treemaster/CERR_core/Contouring/models/ModelConfigurationFiles). Edit the file corresponding to the particular algorithm by providing the correct structure name/s, etc.

Following pre-processing options are supported:

* Cropping

crop_fixed_amt:

crop_to_bounding_box:

crop_to_str : Specify the name of the structure to crop and the operator if required. Refer to [this](https://github.com/cerr/CERR/blob/testing/CERR_core/Contouring/models/ModelConfigurationFiles/CT_Atria_DeepLab_config.json) configuration file used for segmenting the Atria where the "crop_to_str" method is chosen along with specifying the structure names "lung_l" and "lung_r" and the operator "union".  

crop_around_center

* Resizing 

### **Create a Session Directory**
Make a new directory on Linux host which will be a temporary directory used to execute the container.

### **Create a Results Directory**
Make a new directory on the Linux host where the resulting DICOM RT Struct file will be saved. 

### **Run segmentation**

Add CERR to the path either through the GUI by invoking Matlab or using the command 

`addpath(genpath('/lab/deasylab1/Rutu/CERR/'));`

Invoke the following from MATLAB command line: 

`$ runSegClinic('$input_dicom_dir','$output_dicom_dir','$session_dir','$algorithm','$container_path')`

Where:

$input_dicom_dir:  path to input directory containing the DICOMs of 1 patient

$output_dicom_dir:   path to output directory to save segmented DICOM result

$session_dir:  path to a temporary session directory

$algorithm: name of the segmentation algorithm to execute (refer Segmentation Algorithm names at the top). To execute multiple algorithms, separate the names using the "^" sign. Ex. "CT_Heart_DeepLab^CT_Atria_DeepLab"

$container_path:  full path to of the container 

