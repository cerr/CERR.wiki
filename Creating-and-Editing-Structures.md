### Creating and editing structures via the GUI

* To create or edit a structure, select `Structures ` (menu) -> `Contouring `.
<p align="center">
<img src ="https://cloud.githubusercontent.com/assets/14824313/26599717/8e06f366-4547-11e7-8aa3-62949eec654b.png">
</p>

_**Please note**: CERR supports contouring only on the transverse view._


* From the contouring panel, select `Create ` to create a new structure or select an existing structure to modify from the `Struct ` drop-down list. To (re)name a structure, enter the structure name in the `Rename ` field.
<p align = "center">
<img src ="https://cloud.githubusercontent.com/assets/14824313/26599766/c0c46752-4547-11e7-9d53-5a2cae3d55c8.png">
</p>

* To begin contouring, use the `Pencil ` tool or the `Brush/eraser ` combination tool.
>Example
<p align = "center">
<img src = "https://cloud.githubusercontent.com/assets/14824313/26600936/eabfb256-454b-11e7-9e9b-4b198e5f343d.png">
</p>
<p align="center">
<img src = "https://cloud.githubusercontent.com/assets/14824313/26803392/0808b41e-4a12-11e7-9c67-332f0b1d01d4.png">
</p>

>Using the brush/eraser tool

When dragging the cursor from within the current contour, the brush/eraser tool serves as a brush, and can be used to create contours. When the cursor is dragged from outside the contour, the tool switches to eraser mode. 
To force brush mode, use the keyboard shortcut `Ctrl+b ` . `Ctrl+e ` forces eraser mode.

>Example:
<p align = "center">
<img src ="https://cloud.githubusercontent.com/assets/14824313/26600319/a5468f58-4549-11e7-8198-8d38a647a95f.png">
</p>

* To save the current contours, click the `Save ` button on the contouring panel. To exit contouring mode, click the `Quit ` button. 

### Other available keyboard shortcuts:

* `+/- ` keys to increase/decrease brush size, respectively.

* `Delete ` key to delete the current structure.

* `Ctrl+c ` to copy contours of the selected structure from the current slice and

* `Ctrl+v ` to paste the copied contours to the current slice.


### Deriving new structures

<p align ="center">
<img src ="https://cloud.githubusercontent.com/assets/14824313/26790366/6f6e1328-49e1-11e7-971d-d3cfbbfc4184.png">
</p>

1. Select `Structures ` -> `Derive new structure`
2. In the structure fusion GUI, first select the operation to be performed. Next, select the structures to be combined, followed by 'Make intermediate'.
3. Intermediate structures are listed under the 'Intermediate' section. Select 'Make Struct', followed by an intermediate structure to create the derived structure.

### Editing structures programatically

Structures are stored in the planC cell array and can be accessed as follows:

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

* '.strUID' - stores the unique identifier for structure 1. Note that this field is updated anytime the user changes any data associated with this structure.

### Extracting 3D structure masks 
```matlab   
mask3M  =  getUniformStr(structNum, planC);
```
returns the 3D mask corresponding to structure `structNum `.
`structNum ` may also be a vector of multiple structures, in which case the union of the masks of those structures is returned.