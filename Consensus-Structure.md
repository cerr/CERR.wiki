

> Example

```matlab
global planC
strNumsV = [1,4,7,10,13];
[apparent3M,staple3M,reliability3M] = calcConsensus(strNumsV, planC);
mask3M = staple3M >= 0.7;
isUniform = 1;
scanNum = getStructureAssociatedScan(strNumsV(1),planC);
strname = 'STAPLE At 0.7 conf';
planC = maskToCERRStructure(mask3M, isUniform, scanNum, strname, planC);
```
