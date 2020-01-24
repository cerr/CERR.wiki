
## Editing structures programmatically

Structures are stored in the `planC` cell array and can be accessed as follows:

```matlab   
    global planC

    indexS = planC{end};

    structureNum = 1;

    planC{indexS.structures}(structureNum)

                imageNumber: ''
                  imageType: 'STRUCTURE'
                 caseNumber: ''
                  roiNumber: 1
                patientName: 'HALLIGAN^LUKE^'
              structureName: 'External'
         ROIInterpretedType: ''
       numberRepresentation: 'CHARACTER'
            structureFormat: 'SCAN-BASED'
              numberOfScans: 127
         maximumNumberScans: ''
    maximumPointsPerSegment: ''
     maximumSegmentsPerScan: ''
           structureEdition: ''
                 unitNumber: ''
                     writer: 'Varian Medical Systems'
                dateWritten: '20141021'
             structureColor: [0.9000 0.6300 0]
       structureDescription: ''
        studyNumberOfOrigin: ''
                    contour: [127x1 struct]
             rasterSegments: [31006x10 double]
                  DSHPoints: ''
     orientationOfStructure: 'TRANSVERSE'
           transferProtocol: 'DICOM'
               DICOMHeaders: [1x1 struct]
                    visible: 0
             associatedScan: 1
                     strUID: 'RS.2252017.132626.903547.2155'
               assocScanUID: 'CT.1.2.840.113704.1.111.1696.1413396965.8'
                 rasterized: 1
```

* '.contour' -  
```matlab   
coordsM = planC{indexS.structures}(structureNum).contour(sliceNum).segments(segNum).points; `
```  
returns a matrix `coordsM ` containing coordinates of the points in the segment `segNum ` on slice number `sliceNum `, for structure `structureNum `.

* '.strUID' - stores the unique identifier for structure `structureNum`. Note that this field is updated anytime the user changes any data associated with this structure.


## Frequently-used functions

### 1. Extract list of available structures

```matlab   
structureListC = {planC{indexS.structures}.structureName};
```

### 2. Get structure number from name
```matlab   
structureListC = {planC{indexS.strctures}.structureName};
structNum = getMatchingIndex(lower(structName),lower(structureListC),'exact');
```

### 3. Extract binary mask (3D) of structure 
```matlab   
structNum = 5;
mask3M = getStrMask(strNum , planC);
```
returns the 3D mask corresponding to structure `structNum `.  
`structNum ` may also be a vector of multiple structures, in which case the union of the masks of those structures is returned.

### 4. Extract uniformized binary mask (3D) of structure 
```matlab   
structNum = 2;
mask3M = getUniformStr(strNum,planC);
```

### 5. Get scan number associated with structure
```matlab  
structsV = [1,2,3];
[assocScansV, relStructNumV] = getStructureAssociatedScan(structsV, planC);
```

Returns a vector with the corresponding associated scan index for each structure number passed in `structsV`. The structure number passed are checked for associated scan set based on the scan UID associated with that structure number.

Also returns `relStructureNumV`, a list of "relative" structure indices for the passed `structsV`.  This is the index of the structure within the list of all structures with the same associated scan.

### 6. Import binary mask to planC
```matlab 
global planC
isUniform = 0;
assocScanNum = 1; 
strname = 'struct1';
planC = maskToCERRStructure(mask3M, isUniform, assocScanNum, strname, planC);
```