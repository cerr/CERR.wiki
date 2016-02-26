CERR can import images and radition therapy objects from various formats like DICOM, RTOG, mha. Various DICOM modalities that can be imported include CT, MR, PET, US, SPECT, RTSTRUCT, RTPLAN, RTDOSE, GSPS.

**Instructions**

  + Type 'CERR' into MATLAB's command window to launch the CERR startup screen.
  + Select the appropriate option (e.g. 'DICOM') under 'Import Study' and click Import.
  + Choose a directory to scan for DICOM files. Once the scan is complete, select the patient you would like to import to CERR. In case the different objects belonging to the same patient have different Study UIDs, select the "Import All" option to combine all associated data into single patient.


**Support for Multiple series'**

CERR identifies and supports the import of multiple series' contained in the chosen directory. If available, CERR provides an option at the end of import, to merge different scan sets, or store them separately. CERR is also able to separate MRI scan sets by b-value, and identifies them as distinct series'.
