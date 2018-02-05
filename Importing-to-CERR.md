CERR can import images and radition therapy objects from various formats like DICOM, RTOG, mha. Various DICOM modalities that can be imported include CT, MR, PET, US, SPECT, RTSTRUCT, RTPLAN, RTDOSE, GSPS.

**Instructions**

  + Type 'CERR' into MATLAB's command window to launch the CERR startup screen.
  + Select the appropriate option (e.g. 'DICOM') under 'Import Study' and click Import.
  + Choose a directory to scan for DICOM files. Once the scan is complete, select the patient you would like to import to CERR. In case the different objects belonging to the same patient have different Study UIDs, select the "Import All" option to combine all associated data into single patient.


**Support for Multiple series'**

CERR identifies and supports the import of multiple series' contained in the chosen directory. If available, CERR provides an option at the end of import, to merge different scan sets, or store them separately.
CERR provides the ability to separate MRI scan sets by b-value and acquisition time, and identifies them as distinct series'.


**Batch-importing to CERR**
The following code can be used to convert DICOM / RTOG files in a directory (including any files in subdirectories) to CERR format, and place the output in a specified folder

```matlab  
    % Define data source and destination paths 
    srcDir = 'Path\to\dataFolders';    
    dstDir = 'Path\to\outputFolder';

    %Set flags for compression and merging
    zipFlag = 0; %Set to 1 for compression to bz2 zip 
    mergeFlag = 0; %Set to 1 to merge all scans into a single series

    %Batch import
    init_ML_DICOM;
    batchConvert (srcDir,dstDir,zipFlag,mergeFlag);
```
This also generates a spreadsheet listing the conversion status for each file, placed in the output folder.