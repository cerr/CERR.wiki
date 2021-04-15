Deformable Image Registration (DIR) is available in CERR. Three commonly available software packages are enabled for use: Plastimatch, Elastix & ANTs. Examples of implementation and usage are provided below.


### Workflow
* [register_scans](https://github.com/cerr/CERR/blob/master/CERR_core/ImageRegistration/register_scans.m) - this routine accepts image input for moving and target images in multiple formats (planC, MHA, NIfTI) and generates the deformation mapping with the user-specified registration software and algorithm. 


The resulting deformation mapping can be used to transform scans, label maps and RT dose into the fixed space. Or, pass the "inverseFlag" to use the deformation inverse to match fixed to moving space.
* [warp_scan](https://github.com/cerr/CERR/blob/master/CERR_core/ImageRegistration/warp_scan.m) - apply the generated deformation to another scan in moving image space to match target space.
* [warp_structures](https://github.com/cerr/CERR/blob/master/CERR_core/ImageRegistration/warp_structures.m) - deform a structure or label map to target space (nearest neighbor interpolation)
* [warp_dose](https://github.com/cerr/CERR/blob/master/CERR_core/ImageRegistration/warp_dose.m) - warp RT dose distribution

### Example
````matlab

% Load base image as planC
baseCerrFile = '/path/to/base/cerrfile.mat';
planC = loadPlanC(baseCerrFile,tempdir);
planC = updatePlanFields(planC);
planC = quality_assure_planC(baseCerrFile,planC);
indexS = planC{end};
 
% Load moving image as planD
movCerrFile = '/path/to/mov/cerrfile.mat';
planD = loadPlanC(movCerrFile,tempdir);
planD = updatePlanFields(planD);
planD = quality_assure_planC(movCerrFile,planD);
indexSD = planD{end};
 
% NOTE - base and moving images can also be loaded from the same planC, if
% available

% Define registration settings
registration_tool = 'PLASTIMATCH';
plmSettingsFile = '/path/to/plastimatch_registration_settings/plm_reg_settings_with_landmark_stiffness.txt';
baseMask3M = [];
movMask3M = [];
threshold_bone = -800;
inBspFile = '';
outBspFile = '';
tmpDirPath = '/path/to/temp/dir_registration_temp';
algorithm = 'BSPLINE PLASTIMATCH';
 
% Generate landmarks
baseLandmarkStrC = {'DL_PERICARDIUM'};
movLandmarkStrC = {'DL_PERICARDIUM'};
 
% Register planD to planC
baseScanNum = scanNum;
movScanNum  = scanNum;
strBaseC = {planC{indexS.structures}.structureName};
strMovC = {planD{indexSD.structures}.structureName};
landmarkListM = [];
for iStr = 1:length(baseLandmarkStrC)
    baseLandmarkStr = baseLandmarkStrC{iStr};
    movLandmarkStr = movLandmarkStrC{iStr};
    strIndV = getMatchingIndex(baseLandmarkStr,strBaseC,'exact');
    assocScanNumV = getStructureAssociatedScan(strIndV,planC);
    baseLandmarkInd = strIndV(assocScanNumV == baseScanNum);
    strIndV = getMatchingIndex(movLandmarkStr,strMovC,'exact');
    assocScanNumV = getStructureAssociatedScan(strIndV,planD);
    movLandmarkInd = strIndV(assocScanNumV == movScanNum);
    if length(baseLandmarkInd) ~= 1 || length(movLandmarkInd) ~= 1
        continue;
    end
    [baseX,baseY,baseZ] = calcIsocenter(baseLandmarkInd,'COM',planC);
    [movX,movY,movZ] = calcIsocenter(movLandmarkInd,'COM',planD);
    [xBaseV,yBaseV,zBaseV] = getScanXYZVals(planC{indexS.scan}(baseScanNum));
    [xMovV,yMovV,zMovV] = getScanXYZVals(planD{indexSD.scan}(movScanNum));
    baseY = - baseY;
    movY = - movY;
    landmarkListM(iStr,:,1) = [iStr-1, [-baseX,-baseY,-baseZ]*10];
    landmarkListM(iStr,:,2) = [iStr-1, [-movX,-movY,-movZ]*10];
end
 
% Invoke Registration
planC = register_scans(planC, baseScanNum, planD, movScanNum,...
    algorithm, registration_tool, tmpDirPath, baseMask3M,...
    movMask3M, threshold_bone, plmSettingsFile, inBspFile,...
    outBspFile, landmarkListM);
 
% Warp structures from moving to the base scan (Note that scan is warped in register_scans.m
strsToDeformC = {'Struct1','Struct2'};
strCreationScanNum = scanNum;
 
% Access the resulting defomration
deformS = planC{indexS.deform}(end);
 
% Get matching indices for structures to deform
movStructNumsV = [];
strNamC = {planD{indexSD.structures}.structureName};
for iStr = 1:length(strsToDeformC)
    movStructNumsV = [movStructNumsV,...
        getMatchingIndex(strsToDeformC{iStr},strNamC,'exact')];
end
 
% Invoke function to warp structures
planC = warp_structures(deformS,strCreationScanNum,movStructNumsV,planD,planC,tmpDirPath);

````
Note: plmSettingsFile refers to file containing plastimatch settings. For example, here are [settings with landmark stiffness](https://github.com/cerr/CERR/blob/master/CERR_core/ImageRegistration/plastimatch_command/plm_reg_settings_with_landmark_stiffness.txt) 

### Deformable Registration Software Links
Plastimatch [https://plastimatch.org/](https://plastimatch.org/)

Elastix [https://elastix.lumc.nl/](https://elastix.lumc.nl/)

ANTs [http://stnava.github.io/ANTs/](http://stnava.github.io/ANTs/)