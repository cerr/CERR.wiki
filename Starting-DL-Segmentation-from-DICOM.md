Follow the steps below to execute the container for segmentation starting from DICOM images. In this example the container is executed on Linux host machine and requires Matlab and Singularity installed. 

* Install Singularity 3.0 or higher on your Linux machine
[https://www.sylabs.io/guides/3.0/user-guide/quick_start.html](https://www.sylabs.io/guides/3.0/user-guide/quick_start.html)


* Get CERR
Follow the steps described here to download CERR:
[https://github.com/cerr/CERR/wiki](https://github.com/cerr/CERR/wiki)


* Create a "SessionDirectory" on your machine which will be a temporary directory used while the container runs.


* Make sure matlab is available and CERR is in path
Ex: /path/to/MATLAB/ -r "addpath(genpath('/path/to/CERR/'))


* Execute the container

Command to run the container: 

`$ runSegClinic('$input_dicom_dir','$output_dicom_dir','$session_dir','$algorithm','$container_path')`

Where:

$input_dicom_dir:  path to input directory containing the DICOMs of 1 patient

$output_dicom_dir:   path to output directory to save segmented DICOM result

$session_dir:  path to a temporary session directory

$algorithm: name of the segmentation algorithm to execute (refer Segmentation Algorithm names above)

$container_path:  full path to of the container 




