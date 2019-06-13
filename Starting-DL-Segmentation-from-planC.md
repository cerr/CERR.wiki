Follow the steps below to execute the container for segmentation starting from planC file. 
This example runs on a Windows Client which hosts CERR and uses a remote Linux remote Server with a GPU to execute the container.


The Linux Server must have Singularity 3.0 or above installed: [https://www.sylabs.io/guides/3.0/user-guide/quick_start.html](https://www.sylabs.io/guides/3.0/user-guide/quick_start.html)


1. Make client and server session directories; these are temporary directories used while executing the container.



2. Generate a server config file with the following fields:

`{`

`"ssh_key": "\path\to\key\on\client",`

`"ssh_server_name": "",`

`"ssh_uname": "",`

`"server_session_dir": "\path\to\sessionDir\on\client",`

`"container_path": "/path/to/container/on/server/",`

`"bat_file_path": "\\path\\to\\batFile\\sshContainerExecScript.bat",`

`"putty_path":"C:\\Program Files (x86)\\PuTTY"`

`}`



3. Load a planC CERR on the windows client machine



4. execute the CERR function [runSegForPlanC](https://github.com/cerr/CERR/blob/testing/CERR_core/Contouring/BABS/runSegForPlanC.m)



Ex.: 

`global planC`

`sessionPath = 'W:\Rutu\UPenn Heart Singularity Container\ClientSessionDir';`

`algorithm = 'CT_Heart_DeepLab';`

`sshConfigFile = 'W:\Rutu\UPenn Heart Singularity Container\ServerJsonConfig\serverConfig.json';`

`containerPath = ''; %defined in serverConfig.json for Client-Server Configuration `


`planC = runSegForPlanC(planC,sessionPath,algorithm,sshConfigFile,containerPath)`
 