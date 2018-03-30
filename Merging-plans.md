## Merging using the GUI

1. [[Launch|Viewer#launch_viewer]] CERR's Viewer and [[load|Viewer#load_plan]] a plan.

2. Select `File ` --> `Merge Plans ` --> Click the `Browse ` button in the pop-up window to select the plan(.mat,.bz2) to be merged.

3. The UI lists all components (scans, doses and structures) in the selected plan archive. Select/deselect desired components and click `Merge `.

4. To view the new (merged) scan, select it from the the `Scan ` Menu.

## Merging programmatically

To merge part or all of `planD` into `planC`, use:  

``` matlab  
planC = loadPlanC('path\to\firstplan',tempdir);  
planD = loadPlanC('path\to\secondplan',tempdir);  
planC = planMerge(planC, planD, scanIndV, doseIndV, structIndV, mergefileName)  
```

### Example
``` matlab  
planC = planMerge(planC, planD, 'all', [], [1,2,3], 'path\to\outputFileName');   
```
 
 + If no other parameters beyond the two plans are provided, all doses, scans, structures, and uniformized data from `planD` are added to `planC`.  

 + If it exists, the scan numbers in `scanIndV` from `planD` are merged into `planC`.  If `scanIndV` = [], no scans are merged.  If `scanIndV` ='all', all scans are merged.  

 + If it exists, the dose numbers in `doseIndV` from `planD` are merged into `planC`.  If `doseIndV` = [], no doses are merged.  If `doseIndV`= 'all', all doses are merged.  

 + If it exists, the dose numbers in `doseIndV` from `planD` are merged into `planC`.  If `doseIndV` = [], no doses are merged.  If `doseIndV` ='all' all doses are merged.  
 

