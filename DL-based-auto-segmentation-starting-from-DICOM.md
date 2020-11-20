## Available models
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
10. CT_Larynx_DeepLabV3  
11. CT_PharyngealConstrictor_DeepLabV3  

## **Installation**

You will need a Linux system to run the models. Download [Singularity](https://www.sylabs.io/guides/3.0/user-guide/quick_start.html) 3.0 or above on the Linux system. If you are using Windows operating system, [here](https://github.com/cerr/CERR/wiki/Singularity-on-Vagrant) are instructions to set-up Singularity over Vagrant.

In this example, the container is executed on a Linux host machine.

**1. Singularity**  
Install Singularity 3.0 or higher on your Linux machine. Instructions [here](https://www.sylabs.io/guides/3.0/user-guide/quick_start.html).

**2. CUDA**  
The models can be executed on CPU as well as GPU.  If using a GPU, it requires an NVIDIA GPU and the associated CUDA-capable driver. 

**3. CERR**  
Follow the instructions described [here](https://github.com/cerr/CERR/wiki/Source-code-version-of-CERR) to download CERR.


Add CERR to your MATLAB path either through the GUI by invoking Matlab or using the command 
``` matlab
addpath(genpath('/your/path/to/CERR/'));
```

**4. Download the segmentation container**
Deep learning-based segmentation models along with all the dependencies are available in ready-to-use containers hosted at MSKCC. Please request the download link. 


## Configuration

**1. Editing the configuration File**  
Configuration files specify various settings required to run the auto-segmentation model. Template configuration files come with CERR and are located at [CERR/CERR_core/Contouring/models/ModelConfigurationFiles](https://github.com/cerr/CERR/tree/master/CERR_core/ModelImplementationLibrary/SegmentationModels/ModelConfigurations). The configuration file should be edited with settings specific to your dataset. 

For models requiring a pre-defined ROI, the corresponding structure name should be provided by the user. This is done by modifying the `structureName` value under the `crop` field in the config file. 

A detailed explanation of various supported configurations specified via the JSON file is provided [here](https://github.com/cerr/CERR/wiki/Building-Deep-Learning-Segmentation-Models#description-of-pre-processing-options).


**Examples** 

* Below is a snippet from the CT_Atria_DeepLab configuration file, which has parameters defined for the Atria segmentation 
algorithm. It uses the "crop_to_str" with the "union" operator. Input images are cropped around the union of the two structures before applying the trained segmentation model.

![](https://github.com/cerr/wiki-images/blob/master/Atria_Config_img.JPG)

* Video showing location of Model Config files in CERR (view in full screen and HD)

<a href="http://www.youtube.com/watch?feature=player_embedded&v=DXPnYMvHUf8" target="_blank"><img src="http://img.youtube.com/vi/DXPnYMvHUf8/0.jpg" alt="Navigate to the Model Config file in CERR" width="240" height="180" border="10" /></a>


**2. Creating a session directory** 
Running the segmentation container creates a temporary session directory which is deleted once execution ends. The user must provide a "writable" location to create this temporary directory. We suggest making a new directory on the server to house temporary sessions.

**3. Creating a results directory**
The output DICOM RTSTRUCT and .mat file are written to a user-input results directory. We suggest making a new "writable" directory on the server to house segmentation results.


## Executing the container

The following command is used to run the container: 

`$ runSegClinic('$input_dicom_dir','$output_dicom_dir','$session_dir','$algorithm', '$save_planc', '$container_path')`

Where:

* **$input_dicom_dir** is the path to the input directory containing the DICOMs images for a single patient.

* **$output_dicom_dir** is the path to directory to which the output segmentation is written.

* **$session_dir** is the path to a temporary session directory.

* **$algorithm** is the name of the segmentation algorithm to execute (see list of valid algorithm names above). To run multiple algorithms in sequence, separate the names using the "^" sign. Ex. "CT_Heart_DeepLab^CT_Atria_DeepLab"

* **$save_planc** : 'Yes' or 'No', whether to save CERR plan in addition to DICOM

* **$container_path** is the full path to the supplied container.

**Example**

Here's a video showing the execution of the Heart and Atria segmentation hosted in a container (View in full screen and HD):

<a href="http://www.youtube.com/watch?feature=player_embedded&v=U6ldYq3L0v4" target="_blank"><img src="http://img.youtube.com/vi/U6ldYq3L0v4/0.jpg" alt="Navigate to the Model Config file in CERR" width="240" height="180" border="10" /></a>





