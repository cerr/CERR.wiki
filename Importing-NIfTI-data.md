## Importing .nii volumes

```matlab  
    % Read .nii file
    fileName = 'Path\to\niiFile\FileName.nii';    
    [data3M,infoS] = nifti_read_volume(fileName);

   % Import .nii scan to planC
   CTOffset = 0;  
   scanName = 'niiScan';
   oldPlanC = []; 
   saveFlag = 0;
   planC = mha2cerr(infoS,data3M,CTOffset,scanName,oldPlanC,saveFlag);

   % Save planC to file
   dirName = 'Path\to\write\cerr\file';
   cerrFileName = 'cerrFile.mat';
   optS = [];
   saveflag = 'passed';
   fName = fullfile(dirName,cerrFileName);
   planC = save_planC(planC,optS,saveflag,fName);
```

## Importing .nii masks
```matlab  
    maskFileName = 'Path\to\niiMaskFile\MaskFileName.nii';    
    mask3M = nifti_read_volume(maskFileName);
    mask3M= flipdim(permute(mask3M,[2,1,3]),3);
    isUniform = 0;
    strName = 'niiMask';
    strCreationScanNum = 1;
    planC = maskToCERRStructure(mask3M,isUniform,strCreationScanNum,strName,planC);
``` 
    