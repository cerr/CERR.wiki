## Windows and Mac OS
Models are distributed as packaged [Conda environments](https://conda.io/projects/conda/en/latest/user-guide/concepts/environments.html). The environment files are distributed via [MSKCC Box](https://www.box.com/home) per request. To  [untar](https://ss64.com/nt/tar.html) the environment file, for example in Windows, open the Command Prompt and run the following with correct paths of the tar file and the destination directory:
`tar -xf CT_heart_sub_structs.tar.gz -C CT_heart_sub_structs`

Access planC from the Viewer or file. 

To access planC from Viewer,
````octave
global planC
````
To access planC from file,
```octave
lungExampleCerrFile = fullfile(getCERRPath,'..','Unit_Testing',...
    'data_for_cerr_tests','CERR_plans','lung_ex1_20may03.mat.bz2');
planC = loadPlanC(lungExampleCerrFile,tempdir);
planC = updatePlanFields(planC);
planC = quality_assure_planC(baseCerrFile,planC);
````
Run segmentation using model from Conda environment.

```octave
indexS = planC{end};
sessionPath = 'C:\Temp\seg_sessions'; % chnage this to your sessions dir
condaEnvName = 'C:\CT_heart_sub_structs'; % chnage this to the location of unzipped envirnment directory
algorithm = {'CT_Atria_DeepLab','CT_Pericardium_DeepLab','CT_Ventricles_DeepLab',...
    'CT_HeartStructure_DeepLab','CT_HeartSubStructures_DeepLab'};
condaEnvName = repmat({condaEnvName},1,length(algorithm));
planC = runSegForPlanCInCondaEnv(planC,sessionPath,algorithm,condaEnvName);
```

## Linux-based OS
Models are distributed as Conda environments as well as [Singularity](https://sylabs.io/docs/) containers. Follow the above workflow to use Conda environments. In order to use Singularity containers, the server must have Singularity version 3.5 or above installed. The following script demonstrates invoking segmentation models in a Singularity container.

```octave
global planC
algorithm = 'CT_Atria_DeepLab^CT_Ventricles_DeepLab';
clientSessionPath = '/cluster/home/aptea/segSessions';
sshConfigFile = '';
batchSize = 4;
hWait = NaN;
containerPath = '/cluster/home/uname/CT_Heart_DeepLab_sing_conda_recipe.def_363df.sif';
scanNum = 1; % optional to force the function use a particular scanNum. Otherwise the scan is identified from json configuration
planC = runSegForPlanC(planC,clientSessionPath,...
  algorithm,sshConfigFile,hWait,containerPath,scanNum);
            
```

## Remote server workflow
It is possible to invoke the segmentation process on a remote server. The remote server has to be non-virtual in order to access GPUs. 
The following example demonstrates running Matlab/Octave on a Windows Client which hosts CERR and a remote Linux Server with a GPU to execute the container. The Linux Server must have Singularity 3.5 or above installed: [https://sylabs.io/guides/3.5/user-guide/)

1. Make client and server session directories; these are temporary directories used while executing the container.
2. Generate a server config file with the following fields:
```javascript
{
"ssh_key": "\path\to\key\on\client",
"ssh_server_name": "",
"ssh_uname": "",
"server_session_dir": "\path\to\sessionDir\on\client",
"container_path": "/path/to/container/on/server/",
"bat_file_path": "\\path\\to\\batFile\\sshContainerExecScript.bat",
"putty_path":"C:\\Program Files (x86)\\PuTTY"
}
```
3. Load a planC CERR on the windows client machine
4. Call the CERR function [runSegForPlanC](https://github.com/cerr/CERR/blob/testing/CERR_core/Contouring/BABS/runSegForPlanC.m) as follows
```octave
global planC
sessionPath = 'W:\ClientSessionDir';
algorithm = 'CT_Heart_DeepLab';
sshConfigFile = 'W:\ServerJsonConfig\serverConfig.json';
containerPath = ''; %defined in serverConfig.json for Client-Server Configuration
planC = runSegForPlanC(planC,sessionPath,algorithm,sshConfigFile,containerPath)
``` 

## Local VM workflow
If a user on a Windows or Mac client wishes to locally run segmentation routines via Singularity container, in lieu of the native-conda options outlined above, they can set up a Vagrant-based Ubuntu instance via VirtualBox. Note: this method cannot make use of available GPU's on the host system due to limitation from VirtualBox. Installation instructions can be found here: 