The following segmentation algorithms are currently supported in CERR:

1. CT_Atria_DeepLab
2. CT_Heart_DeepLab
3. CT_HeartStructure_DeepLab
4. CT_Pericardium_DeepLab
5. CT_Ventricles_DeepLab
6. MR_Prostate_DeepLab
7. MR_Lung_TumorAware
8. CT_Lung_incrMRRN

To run any of these algorithms, follow the steps below:

## **Installation**


In this example, the container is executed on a Linux host machine.


* Install Singularity 3.0 or higher on your Linux machine
[https://www.sylabs.io/guides/3.0/user-guide/quick_start.html](https://www.sylabs.io/guides/3.0/user-guide/quick_start.html)


* Get CERR
Follow the steps described here to download CERR:
[https://github.com/cerr/CERR/wiki](https://github.com/cerr/CERR/wiki)

Add CERR to the path either through the GUI by invoking Matlab or using the command 

`addpath(genpath('/lab/deasylab1/Rutu/CERR/'));`

## **Configuration**

### Edit the Model Configuration File
All the model configuration files are located at [https//github.com/cerr/CERR/treemaster/CERR_core/Contouring/models/ModelConfigurationFiles](https//github.com/cerr/CERR/treemaster/CERR_core/Contouring/models/ModelConfigurationFiles)

CERR supports the following pre-processing options that can be specified in the configuration json file:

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

### **Execute the container**

Command to run the container: 

`$ runSegClinic('$input_dicom_dir','$output_dicom_dir','$session_dir','$algorithm','$container_path')`

Where:

$input_dicom_dir:  path to input directory containing the DICOMs of 1 patient

$output_dicom_dir:   path to output directory to save segmented DICOM result

$session_dir:  path to a temporary session directory

$algorithm: name of the segmentation algorithm to execute (refer Segmentation Algorithm names at the top). To execute multiple algorithms, separate the names using the "^" sign. Ex. "CT_Heart_DeepLab^CT_Atria_DeepLab"

$container_path:  full path to of the container 






