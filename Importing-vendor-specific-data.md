### Deformation vector field from [ImSimQA](https://www.osl.uk.com/ImSim)
`[dvfXm, dvfYm, dvfZm, infoS] = readImSimQAdff(dvfFileName);`

### Segmentation mask from [Hermes Medical Solutions](https://www.hermesmedical.com/)
`planC = readXmlHermesStructure(maskFileName,structName,planC);`

### Segmentation mask from [Chicago Dynamic MRI Explorer](https://www.ncbi.nlm.nih.gov/pubmed/15191295)
`planC = readChicagoDynMriExplStructure(maskFileName,structName,planC);`