CERR includes a library of deep Learning-based auto-segmentation models. The models are distributed via [Singularity container](https://sylabs.io/) technology to ensure reproducibility across operating systems. Models for auto-segmenting the following sites/modalities/organs are available.

| Imaging Site          | Modality    | Organ/s         | DL Model/ Framework  |  Reference    | Distribution |
| ------------- |:-------------:|:-------------:| -----: |:-------------:|:-------------:|
|   LUNG    |  CT  | Heart, Heart Structures, Pericardium, Atria, Ventricles      |DeepLab, Pytorch     | Haq et al, Physics and Imaging in Radiation Oncology, Vol 14, pp 61-66, 2020 https://doi.org/10.1016/j.phro.2020.05.009  | [Submit request](https://github.com/cerr/CERR/labels/segmentation%20container%20request) |
|   LUNG    |  CT|  Nodules     |incremental MRRN, Keras, Tensorflow     | Jiang et al, IEEE Transactions on Medical Imaging, 38(1): 134 – 144  https://doi.org/10.1109/TMI.2018.2857800 | [Submit request](https://github.com/cerr/CERR/labels/segmentation%20container%20request) |
|   Prostate    |  MRI  | Bladder, Prostate and Seminal Vesicles (CTV), Penile Bulb, Rectum, Urethra and Rectal Spacer     |DeepLabV3+, Tensorflow-GPU     | Elguindi et al, Physics and Imaging in Radiation Oncology, Vol.12, pp. 80-86, 2019, https://doi.org/10.1016/j.phro.2019.11.006  | [Submit request](https://github.com/cerr/CERR/labels/segmentation%20container%20request) |
|   Head & Neck    |  CT  | Parotids (left, right),  Submandibulars (left, right), Mandible and Brain Stem     |Self Attention, Pytorch     |   Jiang et al, https://arxiv.org/abs/1909.05054  | [Submit request](https://github.com/cerr/CERR/labels/segmentation%20container%20request) |
|   Head & Neck    |  CT  | Masseters (left, right),  medial pterygoids (left, right), pharyngeal constrictor muscle and larynx     |DeepLabV3+, Pytorch     |   Iyer et al, https://www.biorxiv.org/content/10.1101/772178v2.full  | [Sample Jupyter notebook](https://github.com/cerr/CT_SwallowingAndChewing_DeepLabV3/blob/master/demo_DLseg_swallowing_and_chewing_structures.ipynb)<br>--OR--<br>  [Submit Singularity container request](https://github.com/cerr/CERR/labels/segmentation%20container%20request) |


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
5. [CT_SwallowingAndChewing_DeepLabV3](https://github.com/cerr/CT_SwallowingAndChewing_DeepLabV3)
   * Masseters(Left and Right)
   * Medial pterygoids (Left and Right)
   * Larynx
   * Pharyngeal constrictor muscle

## Usage
For detailed instructions for running the above algorithms, please see
* [Auto-segmentation beginning from DICOM](https://github.com/cerr/CERR/wiki/DL-based-auto-segmentation-starting-from-DICOM) 
* [Auto-segmentation beginning from CERR-format files](https://github.com/cerr/CERR/wiki/Starting-DL-Segmentation-from-planC)  


## Algorithm Development
CERR Auto-Segmentation pipelines consist of trained network models and are encapsulated in Singularity containers. To provide guidance for incorporating homegrown deep learning models as CERR pipelines, we have created boilerplate code to assist with training and container creation:
* Deep Learning Segmentation Training Using CERR
* Singularity Containers for CERR Auto-Segmentation Pipelines [Documentation] [GitHub Code](https://github.com/cerr/autoseg_container_boilerplate)

