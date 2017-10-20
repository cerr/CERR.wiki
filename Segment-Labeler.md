## Introduction

The "Segment Labeler" module is useful to label the segments resulting from an auto-segmentation algorithm. These labels can then be used to evaluate and refine the algorithm performance. The labels are stored under the `planC` object within `planC{indexS.segmentLabel}`. For example, the the labels for the 1st segment labeler object can be accessed by

````
>> planC{indexS.segmentLabel}(1)
ans = 
  struct with fields:

              name: 'SegLabel 1'
            labelC: {'REAL_METASTESES'  'NORMAL_TISSUE'  'UNDETERMINED'  'MIXED'  ''}
       labelColorM: [9×3 double]
            valueS: [1×46 struct]
       segLabelUID: 'SEGLABEL.20102017.105017.371970.5928'
    assocStructUID: 'RS.16102017.185047.50997.5404'
          labelUID: 'LABEL.20102017.105017.356157.6131'
````

## Workflow

* Launch CERR viewer and [load the CERR file](https://github.com/cerr/CERR/wiki/Viewer).

* Select ‘Panel Layout’ from ‘View’ drop-down menu and select the Dual Energy CT View. The left panel shows the bi-histogram equalization tumor-enhanced scan and the right panel shows the dual energy CT at a specific energy level. 

![DECT View](https://user-images.githubusercontent.com/131262/31788038-84222c22-b4db-11e7-8542-24b21206620e.PNG)

* Launch Segment Labeler :  
Select 'Segment Labeler' from the 'Structures' menu. 

![Launch Segment Labeler](https://user-images.githubusercontent.com/131262/31788822-fe456ea4-b4dd-11e7-8ab7-2654a921487c.PNG)

* Create a new Segment Labeler Object : 
From the left Panel click on the 'Create' button for a new Segment Labeler Object. Enter the name and the associated structure and click OK. 

![New Segment Labeler Object](https://user-images.githubusercontent.com/131262/31788941-64e902ce-b4de-11e7-8307-89ac6dc71446.PNG)

The new object is now selected in the dropdown and the associated structure number displayed. The predefined labels are shown with assigned colors. 

![Segment Label Edit Panel](https://user-images.githubusercontent.com/131262/31789032-b830f4be-b4de-11e7-87c8-e16a55f44a3e.PNG)

If there are exiting label objects previously created, they will appear in the Object dropdown. 

Once a label object is created or selected from an existing list, the segments can be selected when the mouse hovers over them. 

![Selecting a contour](https://user-images.githubusercontent.com/131262/31789181-48285fb2-b4df-11e7-8358-da572a79f09b.PNG)

* Assigning a Label to a segment : 
Hover over the segment to be labelled and right click. A popup menu will appear that contains a list of pre-defined labels. Select one and the segment will be assigned the specific label and the associated color. 

![Assigning Label](https://user-images.githubusercontent.com/131262/31789682-e867acd4-b4e0-11e7-8be3-c2fa7049c538.PNG)

The following image shows the segments that have been assigned labels. 

![Labels assigned](https://user-images.githubusercontent.com/131262/31789753-241bdb56-b4e1-11e7-9fab-eff11c7c70b6.PNG)

* The label object can be saved by clicking the 'Save' button or all changes cancelled by clicking the 'Cancel' button. 


 