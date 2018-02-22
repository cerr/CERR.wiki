## Example to batch calculate global radiomics features for the patient cohort

````matlab

% Define the directory containing CERR files
dirName = 'path/to/dir/containing/cerr/files';
% Define the structure name
strName = 'myPTV';
% Define the directory to write the extracted features
saveDir = 'path/to/save/features';
% The features are saved within the FEATURES.mat file in the saveDir directory
featureFileName = fullfile(saveDir,'FEATURES.mat');


% Define the calculation Parameters
firstOrderParamsS = struct;
higherOrderParamS = struct;
shapeParamS = struct;
peakValleyParamS = struct;
ivhParamS = struct;

paramS.firstOrderParamS.offsetForEnergy = 1000; % specify an offset to shift intensities while calculating Energy, totalEnergy and RMS features. This ensures that voxels with the lowest gray values contribute the least to Energy, instead of voxels with gray level intensity closest to 0. (adapted from http://pyradiomics.readthedocs.io/en/latest/_modules/radiomics/firstorder.html). For CT scans, a suitable offset would be the value stored under planC{indexS.scan}(scanNum).scanInfo(1).CTOffset;

shapeParamS.rcsV = [100 100 100]; %stateS.optS.shape_rcsV; %[100, 100, 100];
paramS.shapeParamS = shapeParamS;

higherOrderParamS.minIntensity = -140;
higherOrderParamS.maxIntensity = 100;
higherOrderParamS.numGrLevels = 100;
higherOrderParamS.patchRadius2dV = [1 1 0];
higherOrderParamS.imgDiffThresh = 0;
higherOrderParamS.patchRadius3dV = [1 1 1];
paramS.higherOrderParamS = higherOrderParamS;

peakValleyParamS.peakRadius = [2 2 0];
paramS.peakValleyParamS = peakValleyParamS;

ivhParamS.xAbsForVxV =  -140:10:100; % CT;, 0:2:28; % PET
ivhParamS.xForIxV = 10:10:90; % percentage volume
ivhParamS.xAbsForIxV = 10:20:200; % absolute volume [cc]
ivhParamS.xForVxV = 10:10:90; % percent intensity cutoff
paramS.ivhParamS = ivhParamS;

whichFeatS = struct;
whichFeatS.shape = 1;
%whichFeatS.highOrder = 1;
whichFeatS.harFeat2Ddir = 1;
whichFeatS.harFeat2Dcomb = 1;
whichFeatS.harFeat3Ddir = 1;
whichFeatS.harFeat3Dcomb = 1;
whichFeatS.rlmFeat2Ddir = 1;
whichFeatS.rlmFeat2Dcomb = 1;
whichFeatS.rlmFeat3Ddir = 1;
whichFeatS.rlmFeat3Dcomb = 1;
whichFeatS.ngtdmFeatures2d = 1;
whichFeatS.ngtdmFeatures3d = 1;
whichFeatS.ngldmFeatures2d = 1;
whichFeatS.ngldmFeatures3d = 1;
whichFeatS.szmFeature2d = 1;
whichFeatS.szmFeature3d = 1;
whichFeatS.firstOrder = 1;
whichFeatS.ivh = 1;
whichFeatS.peakValley = 1;
paramS.whichFeatS = whichFeatS;

paramS.toQuantizeFlag = 1;

% Define flags for Haralick texture
flagS.energy = 1;
flagS.entropy = 1;
flagS.contrast = 1;
flagS.invDiffMoment = 1;
flagS.sumAvg = 1;
flagS.corr = 1;
flagS.clustShade = 1;
flagS.clustProm = 1;
flagS.haralickCorr = 1;
flagS.invDiffMomNorm = 1;
flagS.invDiff = 0;
flagS.invDiffNorm = 0;
flagS.invVar = 0;
flagS.dissimilarity = 0;
flagS.diffEntropy = 0;
flagS.diffVar = 0;
flagS.diffAvg = 0;
flagS.sumVar = 0;
flagS.sumEntropy = 0;
flagS.clustTendency = 0;
flagS.autoCorr = 0;
flagS.invDiffMomNorm = 0;

% Define flags for RLM based features
rlmFlagS.sre = 1;
rlmFlagS.lre = 1;
rlmFlagS.gln = 1;
rlmFlagS.rln = 1;
rlmFlagS.rp = 1;
rlmFlagS.lglre = 1;
rlmFlagS.hglre = 1;
rlmFlagS.srlgle = 1;
rlmFlagS.srhgle = 1;
rlmFlagS.lrlgle = 1;
rlmFlagS.lrhgle = 1;

% Initialize structure arrays for feature storage
shapeS = struct('surfArea','','vol','','Compactness1','','Compactness2','',...
    'spherDisprop','','sphericity','','surfToVolRatio','');
shapeS(:) = [];

templateFirstOrderS = struct('min','','max','','mean','','range','',...
            'std','','var','','median','','skewness','','kurtosis','',...
            'rms','','totalEnergy','','MD','');
templateFirstOrderS(:) = [];
RadiomicsFirstOrderCtS = templateFirstOrderS;
rlmTemplateS = struct('sre','','lre','','gln','','rln','','rp','','lglre','',...
    'hglre','','srlgle','','srhgle','','lrlgle','','lrhgle','');
rlmTemplateS(:) = [];
rlmCTS = rlmTemplateS;
haralickEntireStructS = struct('energy','','entropy','','contrast','',...
    'invDiffMom','','sumAvg','','corr','','clustShade','',...
    'clustPromin','','haralickCorr','');
haralickEntireStructS(:) = [];
haralickEnergyPatchS = templateFirstOrderS;
haralickEntropyPatchS = templateFirstOrderS;
haralickSumAvgPatchS = templateFirstOrderS;
haralickCorrPatchS = templateFirstOrderS;
haralickHomogPatchS = templateFirstOrderS;
haralickContrastPatchS = templateFirstOrderS;
haralickClustShadePatchS = templateFirstOrderS;
haralickClustPromPatchS = templateFirstOrderS;
haralickHaralCorrPatchS = templateFirstOrderS;

dirS = dir(dirName);
dirS(1:2) = [];

% Extract radiomics features
for iFile = 1:length(dirS)
    
    %try
       
    fname = dirS(i).name;
    
    fullFname = fullfile(dirName,fname);
    
    planC = loadPlanC(fullFname, tempdir);
    
    planC = quality_assure_planC(fullFname, planC);
        
    indexS = planC{end};
    
    strC = {planC{indexS.structures}.structureName};

    structNum = getMatchingIndex(strName,strC,'exact');
        
    scanNum = getStructureAssociatedScan(structNum , planC);
    
    featS = calcGlobalRadiomicsFeatures(scanNum, structNum, ...
    paramS, planC);  

    featS.fileName = fullFname;

    featureS(iFile) = featS;

end

save(featureFileName, 'featureS');

````
