
> Extract Histogram-based metrics from scan

    global planC
    indexS = planC{end};
    structNum = 1;
    scanNum = 1;
    binWidth = 2;
    [scansV, volsV] = getIVH(structNum, scanNum, planC);
    [scanBinsV, volsHistV] = doseHist(scansV, volsV, binWidth);
    meanScan = calc_meanDose(scanBinsV, volsHistV);
    medianScan = calc_medianDose(scanBinsV, volsHistV);
    minScan = calc_min(scanBinsV, volsHistV);
    maxScan = calc_max(scanBinsV, volsHistV);
