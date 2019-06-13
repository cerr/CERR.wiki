## Classes of available models 

| SITE          | Modality    | ORGAN/S         | Model  |  Reference    |
| ------------- |:-------------:|:-------------:| -----: |:-------------:|
|   LUNG    |  CT  | Heart, Heart Structures, Pericardium, Atria, Ventricles      |DeepLab, Pytorch     |               |
|   LUNG    |  CT|  Nodules     |incremental MRRN, Keras, Tensorflow     |               |
|   Head & Neck    |  CT  |       |     |           |
|   Prostate    |  MRI  | Bladder, Prostate and Seminal Vesicles (CTV), Penile Bulb, Rectum, Urethra and Rectal Spacer     |DeepLabV3+, Tensorflow-GPU     |               |


## Set-up/dependencies
The following dependencies are required to run deep-learning auto-segmentation models
* Singularity 3.0 or above
* CUDA-capable driver

If you are using Windows operating system, [here](https://github.com/cerr/CERR/wiki/Singularity-on-Vagrant) are instructions to set-up Singularity over Vagrant.

## Example
* [Starting from DICOM](https://github.com/cerr/CERR/wiki/Starting-DL-Segmentation-from-DICOM)
* [Starting from CERR planC](https://github.com/cerr/CERR/wiki/Starting-DL-Segmentation-from-planC)
