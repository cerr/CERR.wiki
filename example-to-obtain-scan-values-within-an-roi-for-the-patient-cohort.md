## Example to obtain scan values within an ROI for the cohort of patients

````matlab
dirName = 'path/to/dir/containing/cerr/files';
strName = 'myPTV';

dirS = dir(dirName);
dirS(1:2) = [];

% Initialize scan vector
scanV =[];

for i = 1:length(dirS)
    fname = dirS(i).name;
    
    fullFname = fullfile(dirName,fname);
    
    planC = loadPlanC(fullFname, tempdir);
    
    planC = quality_assure_planC(fullFname, planC);
        
    indexS = planC{end};    
    
    strC = {planC{indexS.structures}.structureName};
    
    structNum = getMatchingIndex(strName,strC,'exact');        
    
    scanNum = getStructureAssociatedScan(structNum , planC);
        
    % Get the clipped scan volume. can be filtered, de-noised etc.
    [rasterSegments, planC, isError]    = getRasterSegments(structNum,planC);
    [mask3M, uniqueSlices]              = rasterToMask(rasterSegments, scanNum, planC);
    scanArray3M                         = getScanArray(planC{indexS.scan}(scanNum));
    scanArray3M = double(scanArray3M) - planC{indexS.scan}(scanNum).scanInfo(1).CTOffset;    
    SUVvals3M                           = mask3M.*double(scanArray3M(:,:,uniqueSlices));
    [minr, maxr, minc, maxc, mins, maxs]= compute_boundingbox(mask3M);
    maskBoundingBox3M                   = mask3M(minr:maxr,minc:maxc,mins:maxs);
    volToEval                           = SUVvals3M(minr:maxr,minc:maxc,mins:maxs);
       
    % add entry to the scan vector
    scanV = [scanV; volToEval(maskBoundingBox3M)];

end
````