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
firstOrderParamS = struct;
higherOrderParamS = struct;
shapeParamS = struct;
peakValleyParamS = struct;
ivhParamS = struct;

firstOrderParamS.offsetForEnergy = 1000;
firstOrderParamS.binWidthEntropy = 5;
paramS.firstOrderParamS = firstOrderParamS;

shapeParamS.rcsV = [];
paramS.shapeParamS = shapeParamS;

higherOrderParamS.minIntensity = [];
higherOrderParamS.maxIntensity = [];
higherOrderParamS.minIntensityCutoff = -38;
higherOrderParamS.maxIntensityCutoff = 195;
higherOrderParamS.numGrLevels = [];
higherOrderParamS.binwidth = 5;
higherOrderParamS.neighborVoxelOffset = 5;
higherOrderParamS.patchRadius2dV = [2 2 0];
higherOrderParamS.imgDiffThresh = 0;
higherOrderParamS.patchRadius3dV = [1 1 1]; 
paramS.higherOrderParamS = higherOrderParamS;

peakValleyParamS.peakRadius = [2 2 0];
paramS.peakValleyParamS = peakValleyParamS;

ivhParamS.xAbsForVxV =  -38:10:195;
ivhParamS.xForIxV = 10:10:90; % percentage volume
ivhParamS.xAbsForIxV = 5:10:200; % absolute volume [cc]
ivhParamS.xForVxV = 10:10:90; % percent intensity cutoff
paramS.ivhParamS = ivhParamS;

whichFeatS = struct;
whichFeatS.shape = 1;
whichFeatS.harFeat2Ddir = 1;
whichFeatS.harFeat2Dcomb = 0;
whichFeatS.harFeat3Ddir = 0;
whichFeatS.harFeat3Dcomb = 0;
whichFeatS.rlmFeat2Ddir = 1;
whichFeatS.rlmFeat2Dcomb = 0;
whichFeatS.rlmFeat3Ddir = 0;
whichFeatS.rlmFeat3Dcomb = 0;
whichFeatS.ngtdmFeatures2d = 1;
whichFeatS.ngtdmFeatures3d = 0;
whichFeatS.ngldmFeatures2d = 1;
whichFeatS.ngldmFeatures3d = 0;
whichFeatS.szmFeature2d = 1;
whichFeatS.szmFeature3d = 0;
whichFeatS.firstOrder = 1;
whichFeatS.ivh = 0;
whichFeatS.peakValley = 1;
paramS.whichFeatS = whichFeatS;

paramS.toQuantizeFlag = 1;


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
