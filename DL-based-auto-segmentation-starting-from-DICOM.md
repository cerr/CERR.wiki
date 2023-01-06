## Algorithms
The following pre-trained segmentation models are currently available:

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
12. CT_HeadAndNeck_SelfAttention  

## **Requirements**

You will need a Linux system to run Singularity containers. 

**1. Singularity**  
Download [Singularity](https://www.sylabs.io/guides/3.0/user-guide/quick_start.html) 3.0 or higher on your Linux machine. If you are using Windows operating system, [here](https://github.com/cerr/CERR/wiki/Singularity-on-Vagrant) are instructions to set-up Singularity over Vagrant.

**2. CUDA**  
AI models can be executed in CPU-only or GPU-mode.  For the latter, an NVIDIA GPU and the associated CUDA-capable driver are required.

**3. CERR**  
Follow the instructions described [here](https://github.com/cerr/CERR/wiki/Source-code-version-of-CERR) to download CERR.  
Add CERR to your MATLAB path either through the GUI by invoking Matlab or using the command 
``` matlab
addpath(genpath('/your/path/to/CERR/'));
```

**4. Segmentation container**
Deep learning-based segmentation models along with all the dependencies are available in ready-to-use Sincularity containers hosted at MSKCC. Please submit a request for access to pre-trained models. 

**5. MATLAB or GNU-Octave**  
CERR's AI model deployment pipeline is compatible with Matlab as well as Octave for license-free use.


## User configurations

**1. Editing the configuration File**  
Configuration files specify various settings required to pre/post-process models inputs/outputs. Template configuration files come with CERR and are located at [CERR/CERR_core/Contouring/models/ModelConfigurationFiles](https://github.com/cerr/CERR/tree/master/CERR_core/ModelImplementationLibrary/SegmentationModels/ModelConfigurations). The configuration file provided for your desired algorithm may need to be edited with settings specific to your dataset.   

E.g. if preprocessing involves cropping around a structure prior, the structure name may need to be modified to match the labeling conventions of your dataset. This is done by modifying the `structureName` value under the `crop` field in the configuration file. 

A detailed explanation of various supported configurations specified via the JSON file is provided [here](https://github.com/cerr/CERR/wiki/JSON-configuration-for-deep-learning-based-segmentations).


## Executing the container

The following command is used to run the container: 

``` matlab
runAIforDicom(input_dicom_dir,output_dicom_dir,session_dir,algorithm,cmd_flag,save_flag,container_path);
```  

Where:

* **input_dicom_dir** is the path to the input directory containing images (DICOM) to be segmented for a single patient.

* **output_dicom_dir** is the path to which output segmentations are written.

* **session_dir** is the path to which intermediate files are written temporarily.

* **algorithm** is the name of the segmentation algorithm to execute (see list of valid algorithm names above). To run multiple algorithms in sequence, separate the names using the "^" sign, e.g. `'CT_Heart_DeepLab^CT_Atria_DeepLab'`

* **cmd_flag** is set to `singContainer`.

* **save_flag** is set to `'Yes'` to save CERR-format (`planC`) archives in addition to DICOM or `'No'` to skip.

* **container_path** is the full path to the supplied Singularity container.

### Optional inputs  
``` matlab
runAIforDicom(input_dicom_dir,output_dicom_dir,session_dir,algorithm,cmd_flag,save_flag,container_path,input_scan_nos,output_scan_no,skip_mask_export);
```  

The following inputs are additionally supported (not required in most cases): 
* **input_scan_nos** is a vector of scan indices input to the model (inferred from scan `identifier` field of configuration file by default).
* **output_scan_no** is the index of the scan to be associated with model output. This field is relevant for multi-input models. It can be instead inferred from the `outputAssocScan` field of configuration file if provided. 
* **skip_mask_export** flag is set to `0` if structure masks must be input to the model (turned off (`1`) by default).


## Examples

### Model configuration  
* Sample file  
Below is a snippet from the CT_Atria_DeepLab configuration file, which has parameters defined for the Atria segmentation 
algorithm. It uses the "crop_to_str" with the "union" operator. Input images are cropped around the union of the two structures before applying the trained segmentation model.  

![](https://github.com/cerr/wiki-images/blob/master/Atria_Config_img.JPG)  

* Configurations for supported algorithms distributed with CERR (view in full screen and HD)  
<a href="http://www.youtube.com/watch?feature=player_embedded&v=DXPnYMvHUf8" target="_blank"><img src="http://img.youtube.com/vi/DXPnYMvHUf8/0.jpg" alt="Navigate to the Model Config file in CERR" width="240" height="180" border="10" /></a>


### Creating a session directory  
Running the segmentation container creates a temporary session directory which is deleted once execution ends. The user must provide a "writable" location to create this temporary directory. We suggest making a new directory on the server to house temporary sessions.  

### Creating an ouput directory  
The output DICOM RTSTRUCT (and .mat file if selected) are written to a user-provided directory. We suggest making a new "writable" directory on the server to house segmentation results.  

### Sample execution 
Click to view a video demonstrating the application of the Heart and Atria segmentation hosted in a container (View in full screen and HD):  

<a href="http://www.youtube.com/watch?feature=player_embedded&v=U6ldYq3L0v4" target="_blank"><img src="http://img.youtube.com/vi/U6ldYq3L0v4/0.jpg" alt="Navigate to the Model Config file in CERR" width="240" height="180" border="10" /></a>  

---

## Citation
1. See [documentation](https://github.com/cerr/CERR/wiki/Auto-Segmentation-models) for references to individual models.
2. *Portable framework to deploy deep learning segmentation models for medical images.* Aditi Iyer, Eve Locastro, Aditya P. Apte, Harini Veeraraghavan, Joseph O. Deasy. bioRxiv 2021.03.17.435903; doi: https://doi.org/10.1101/2021.03.17.435903
