CERR includes a library of deep Learning-based auto-segmentation models. The models are distributed via [Singularity container](https://sylabs.io/) technology to ensure reproducibility across operating systems. Models for auto-segmenting the following sites/modalities/organs are available.

| SITE          | Modality    | ORGAN/S         | Model/Framework  |  Reference    |
| ------------- |:-------------:|:-------------:| -----: |:-------------:|
|   LUNG    |  CT  | Heart, Heart Structures, Pericardium, Atria, Ventricles      |DeepLab, Pytorch     | Haq et al (AAPM 2019 oral presentation)  |
|   LUNG    |  CT|  Nodules     |incremental MRRN, Keras, Tensorflow     | Jiang et al, IEEE Transactions on Medical Imaging, 38(1): 134 – 144  |
|   Prostate    |  MRI  | Bladder, Prostate and Seminal Vesicles (CTV), Penile Bulb, Rectum, Urethra and Rectal Spacer     |DeepLabV3+, Tensorflow-GPU     | Elguindi et al (manuscript under review in the Green Journal)   |
|   Head & Neck    |  CT  | masseters (left, right),  medial pterygoids (left, right), constrictor muscles (superior, middle, inferior) and larynx     |DeepLabV3+, Pytorch     |   Iyer et al (Manuscript in preparation)     |


#### The following segmentation algorithms are currently supported:
1. CT_Atria_DeepLab
2. CT_Heart_DeepLab
3. CT_HeartStructure_DeepLab
4. CT_Pericardium_DeepLab
5. CT_Ventricles_DeepLab
6. MR_Prostate_DeepLab
7. MR_Lung_TumorAware
8. CT_Lung_incrMRRN


## Steps to auto-segment

### **Install Dependencies**
The models require NVIDIA GPU and the associated CUDA-capable driver. As such, following dependencies are required to run deep-learning auto-segmentation models
* CUDA-capable GPU driver.
* [Singularity](https://www.sylabs.io/guides/3.0/user-guide/quick_start.html) 3.0 or above. If you are using Windows operating system, [here](https://github.com/cerr/CERR/wiki/Singularity-on-Vagrant) are instructions to set-up Singularity over Vagrant.

### **Download the segmentation container**
Deep learning-based segmentation models along with all the dependencies are available in ready-to-use containers hosted at MSKCC. Please request the download link. 

### **Update configuration**
Configuration files specify various settings required to run the auto-segmentation model. The template configuration files come with CERR and are located at [.../.../CERR/CERR_core/Contouring/models/ModelConfigurationFiles](https//github.com/cerr/CERR/treemaster/CERR_core/Contouring/models/ModelConfigurationFiles). Edit the file corresponding to the particular algorithm by providing settings specific to your dataset. For example, refer to [this](https://github.com/cerr/CERR/blob/testing/CERR_core/Contouring/models/ModelConfigurationFiles/CT_Atria_DeepLab_config.json) configuration file used for segmenting the Atria where the "crop_to_str" method is chosen along with specifying the structure names "lung_l" and "lung_r" and the operator "union".


### **Create a Session Directory**
Evaluation of an algorithm creates a temporary session directory which gets deleted once the execution of segmentation model finishes. User needs to provide a "writable" location to let CERR create this temporary directory. We suggest making a new directory on the server to house temporary sessions.

### **Create a Results Directory**
CERR will write the resulting DICOM RTSTRUCT as well as .mat file to this output results directory. We suggest making a new "writable" directory on the server to house segmentation results.

### **Run segmentation**
1. Open MATLAB

2. Add CERR to MATLAB path from MATLAB command line:

    `>> addpath(genpath('/lab/deasylab1/Rutu/CERR/'));`

3. Invoke the following from MATLAB command line: 

    `>> runSegClinic('$input_dicom_dir','$output_dicom_dir','$session_dir','$algorithm','$container_path')`

    where:

    $input_dicom_dir:  path to input directory containing the DICOM of a patient

    $output_dicom_dir: path to output directory to save segmentation results

    $session_dir:  path to create a temporary session directory

    $algorithm: name of the segmentation algorithm to execute (refer Segmentation Algorithm names at the top). To execute multiple algorithms, separate the names using the "^" sign. Ex. "CT_Heart_DeepLab^CT_Atria_DeepLab"

    $container_path:  full path to of the container 

