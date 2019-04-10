## Reading .nii volumes

```matlab  
    % Read .mha file
    fileName = 'Path\to\niiFile\FileName.nii';    
    [vol,info] = nifti_read_volume(fileName);

    