Follow the steps below to execute the container for segmentation starting from planC file. 
This example runs on a Windows Client which contains CERR and uses a remote Linux remote Server with a GPU to execute the container.

The Linux Server must have Singularity 3.0 or above installed: [https://www.sylabs.io/guides/3.0/user-guide/quick_start.html](https://www.sylabs.io/guides/3.0/user-guide/quick_start.html)
1. Requires a server config file
2. Setup client and server session directories
3. planC loaded in CERR on the windows client machine
4. execute the CERR function [runSegForPlanC](https://github.com/cerr/CERR/blob/testing/CERR_core/Contouring/BABS/runSegForPlanC.m)
 