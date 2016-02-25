**DICOM archives**

CERR can now import via the DICOM-RT mechanism (in Matlab 65.) using Emiliano Spezi's DICOM-RT toolbox.

**Instructions**

  + Type 'CERR' into MATLAB's command window to launch CERR
  + Select the 'DICOM' option under 'Import Study' and click Import.
  + Choose a directory to scan for DICOM files. Once the scan is complete, select the studies/scans/doses to import. 

See DICOM-RT-toolbox-v2/docs directory for more information

**Multiple series'**

CERR identifies and supports the import of multiple series' contained in the chosen directory. If available, CERR provides an option  the end of import, to merge the different scan sets, or store them separately. CERR is also able to separate MRI scan sets by b-value, and identifies them as distinct series'.


