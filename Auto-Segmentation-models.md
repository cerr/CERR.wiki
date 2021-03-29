CERR includes a library of deep Learning-based auto-segmentation models. The models are distributed as [Singularity containers](https://sylabs.io/) or packaged [conda environments](https://docs.conda.io/en/latest/) to ensure reproducibility across operating systems. Models for auto-segmenting the following sites/modalities/organs are available.
[Submit request](https://github.com/cerr/CERR/labels/segmentation%20container%20request) to get access to Singularity Container or Conda Environment for Windows, Mac or Linux OS.

| Imaging Site          | Modality    | Organ/s         | DL Model/ Framework  |  Reference    | Apps in Container |
| ------------- |:-------------:|:-------------:| -----: |:-------------:|:-------------:|
|   LUNG    |  CT  | Heart, Heart Structures, Pericardium, Atria, Ventricles      |DeepLab, Pytorch     | Haq et al, Physics and Imaging in Radiation Oncology, Vol 14, pp 61-66, 2020 https://doi.org/10.1016/j.phro.2020.05.009  | CT_Atria_DeepLab, CT_Heart_DeepLab, CT_HeartStructure_DeepLab, CT_Pericardium_DeepLab, CT_Ventricles_DeepLab  |
|   LUNG    |  CT|  Nodules     |incremental MRRN, Keras, Tensorflow     | Jiang et al, IEEE Transactions on Medical Imaging, 38(1): 134 – 144  https://doi.org/10.1109/TMI.2018.2857800 | CT_Lung_incrMRRN |
|   Prostate    |  MRI  | Bladder, Prostate and Seminal Vesicles (CTV), Penile Bulb, Rectum, Urethra and Rectal Spacer     |DeepLabV3+, Tensorflow-GPU     | Elguindi et al, Physics and Imaging in Radiation Oncology, Vol.12, pp. 80-86, 2019, https://doi.org/10.1016/j.phro.2019.11.006  | MR_Prostate_DeepLab |
|   Head & Neck    |  CT  | Parotids (left, right),  Submandibulars (left, right), Mandible and Brain Stem     |Self Attention, Pytorch     |   Jiang et al, https://arxiv.org/abs/1909.05054  | CT_HeadAndNeck_SelfAttention |
|   Head & Neck    |  CT  | Masseters (left, right),  medial pterygoids (left, right), pharyngeal constrictor muscle and larynx     |DeepLabV3+, Pytorch     |   Iyer et al, https://www.biorxiv.org/content/10.1101/772178v2.full  | CT_ChewingStructures_DeepLabV3, CT_Larynx_DeepLabV3, CT_PharyngealConstrictor_DeepLabV3 <br><br> [Colab notebook](https://github.com/cerr/CT_SwallowingAndChewing_DeepLabV3/blob/master/demo_DLseg_swallowing_and_chewing_structures.ipynb)   |

## Usage

### Demo video
[Running CERR segmentation models in local Anaconda environment](https://www.youtube.com/embed/pr8niSNzAT4) (YouTube)

### Detailed instructions to run the above algorithms
* [Auto-segmentation using Singularity containers](https://github.com/cerr/CERR/wiki/DL-based-auto-segmentation-starting-from-DICOM) 
* [Auto-segmentation using Conda environments](https://github.com/cerr/CERR/wiki/Starting-DL-Segmentation-from-planC)  

### Boilerplate for deploying models in CERR 
To provide guidance for incorporating homegrown deep learning segmentation models as CERR pipelines, we have created [boilerplate code](https://github.com/cerr/autoseg_container_boilerplate) to assist with training and container creation.

### Tips on resolving errors while using Conda Environments
There might be conflicts with system dependencies while running Conda Environments. Here is advice on resolving some of the known issues:
| Issue | Solution|
| ------------- |:-------------:|
|ImportError: DLL load failed: The operating system cannot run %1.| [remove C:\Windows\System32\libiomp5md.dll](https://github.com/pytorch/pytorch/issues/33223)|
