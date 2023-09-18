We provide a graphical interface to map structure and dose labels to a standard list, across a cohort of CERR-format files.

## Structure Name Map GUI

* Run `structureNameMapGUI` from the Matlab command window to launch the renaming tool.

![t](https://github.com/aditiiyer/wiki-images/blob/master/StrNameMapGUI.PNG)

* Provide the path to the CERR archives to be edited.
* Specify the desired structure labels as a pipe-separated list:  
  ` str1_name| str2_name| str3_name`  

* Select "Start scan".

![t](https://github.com/aditiiyer/wiki-images/blob/master/SNMG_s1.PNG)

* On the "Match Names" tab, map the available structures to the desired label.

![t](https://github.com/aditiiyer/wiki-images/blob/master/SNMG_s2.PNG)

* Review your changes under the "Results" tab and write the harmonized files to disk.

![t](https://github.com/aditiiyer/wiki-images/blob/master/SNMG_s3.PNG)

## Example
[For statistical modelling of radiotherapy outcomes](https://github.com/cerr/CERR/wiki/CERR-Extractor:-Fusing-DVH-data-with-outcomes)