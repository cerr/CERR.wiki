    % Read .mha file
    mhaLocation = 'Path\to\mhaFile\mhaFileName.mha';    
    Ainfo = mha_read_header(mhaLocation);
    A = mha_read_volume(Ainfo);

    % mha to cerr conversion
    scanOffset = 0;
    scanName = 'DECT';
    oldPlanC = [];
    scanFlag = 0;
    planC = mha2cerr(Ainfo,A,scanOffset,scanName,oldPlanC,scanFlag);

    % save planC to file
    dirName = 'Path\to\store\cerr\file';
    cerrFileName = 'cerrFile.mat';
    optS = [];
    saveflag = 'passed';
    fName = fullfile(dirName,cerrFileName);
    planC = save_planC(planC,optS,saveflag,fName);
