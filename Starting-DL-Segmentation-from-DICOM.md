The following segmentation algorithms are currently supported in CERR:

1. CT_Atria_DeepLab
2. CT_Heart_DeepLab
3. CT_HeartStructure_DeepLab
4. CT_Pericardium_DeepLab
5. CT_Ventricles_DeepLab
6. MR_Prostate_DeepLab
7. MR_Lung_TumorAware
8. CT_Lung_incrMRRN
9. CT_ChewingStructures_DeepLabV3
10.CT_Larynx_DeepLabV3
11.CT_PharyngealConstrictor_DeepLabV3

To run any of these algorithms, follow the steps below:

## **Installation**

You will need a Linux system to run the models. Download [Singularity](https://www.sylabs.io/guides/3.0/user-guide/quick_start.html) 3.0 or above on the Linux system. If you are using Windows operating system, [here](https://github.com/cerr/CERR/wiki/Singularity-on-Vagrant) are instructions to set-up Singularity over Vagrant.

In this example, the container is executed on a Linux host machine.

### 1. Singularity
Install Singularity 3.0 or higher on your Linux machine
[https://www.sylabs.io/guides/3.0/user-guide/quick_start.html](https://www.sylabs.io/guides/3.0/user-guide/quick_start.html)

### 2. CUDA 
The models can be executed on CPU as well as GPU.  If using a GPU, it requires an NVIDIA GPU and the associated CUDA-capable driver. 

### 3. CERR
Follow the steps described here to download CERR:
[https://github.com/cerr/CERR/wiki](https://github.com/cerr/CERR/wiki)

Add CERR to your MATLAB path either through the GUI by invoking Matlab or using the command 
``` matlab
addpath(genpath('/your/path/to/CERR/'));
```

### 4. Download the segmentation container
Deep learning-based segmentation models along with all the dependencies are available in ready-to-use containers hosted at MSKCC. Please request the download link. 


## **Configuration**

### 1. Editing the configuration File
Model configuration files are located under [CERR_core/ModelImplementationLibrary/SegmentationModels/ModelConfigurations](https://github.com/cerr/CERR/tree/master/CERR_core/ModelImplementationLibrary/SegmentationModels/ModelConfigurations)

For models requiring a pre-defined ROI, the corresponding structure name should be provided by the user. This is done by modifying the `structureName` value under the `crop` field in the config file. 

A detailed explanation of various supported configurations specified via the JSON file is provided [here](https://github.com/cerr/CERR/wiki/Building-Deep-Learning-Segmentation-Models#description-of-pre-processing-options).


### 2. Creating a session directory
Make a new directory on Linux host which will be a temporary directory used to execute the container.

### 3. Creating a results directory
Make a new directory on the Linux host where the resulting DICOM RT Struct file will be saved. 

## Executing the container

The following command is used to run the container: 

`$ runSegClinic('$input_dicom_dir','$output_dicom_dir','$session_dir','$algorithm','$container_path')`

Where:

* **$input_dicom_dir** is the path to the input directory containing the DICOMs images for a single patient.

* **$output_dicom_dir** is the path to directory to which the output segmentation is written.

* **$session_dir** is the path to a temporary session directory.

* **$algorithm** is the name of the segmentation algorithm to execute (see list of valid algotirhm names above). To run multiple algorithms in sequence, separate the names using the "^" sign. Ex. "CT_Heart_DeepLab^CT_Atria_DeepLab"

* *$container_path* is the full path to the supplied container.






