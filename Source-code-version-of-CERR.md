Getting the latest source code
-----------------------------------------

The source code of CERR is distributed on gitHub. Hence, the first step is to download the "master" branch of CERR. This can be done using the git bash. After going to the directory where you want to download the files, use the following command to download the "master" branch of CERR:

` git clone https://github.com/adityaapte/CERR.git `

After downloading the "master" branch to (say) /home/.../.../cerr_from_gitHub/, follow the steps listed below to use CERR.

1. Fire up Matlab. Go to Home --> Set Path. Set the path to "Default". Add /home/.../.../cerr_from_gitHub/ with sub-directories to the Matlab path.

2. To use CERR Graphical User Interface, type `CERR` in Matlab command window.


### FAQs

***Q. How do I read in and convert an AAPM/RTOG or DICOM archive formatted directory into CERR format?***  
First look at the file CERROptions.m. In the section labeled 'importing' are several self-explanatory options concerning what will be read in, etc.

_RTOG_: Type 'CERR' and click File-&gt;Import...-&gt;RTOG. Then select the aapm0000 (or other '000') file to get started. After conversion, you will be asked what to name the resulting file and whether to compress the archive.  

_DICOM_: Type 'CERR' and click File-&gt;Import...-&gt;RTOG. Then select the directory to scan for DICOM files. Once the scan is complete a text prompt will ask what studies/scans/doses to import.

***Q. How do I view stored CERR archives?***  
A. Type 'CERR', select Viewer, and select the .mat or .bz2 archive.  

***Q. How do I close CERR?***  
A. Close the "viewer" window in the usual way for that operating system. All the other CERR windows should close automatically, except for the CERR main menu.  

***Q. How do I overwrite default settings?***  
A. Many of the program options are described and set in the file CERROptions.m. The options and their selectable values are documented there. This file is automatically loaded when CERR is invoked. You can change any options and reload them by issuing the 'reload options' command at the viewer command line, and then selecting the (possibly different) options file desired.  

