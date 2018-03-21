```matlab
%get dose3D
%method one
dose3M  = getDoseArray(doseNum,planC);
%method2
doseArray=planC{indexS.dose}(doseNum).doseArray;
```
