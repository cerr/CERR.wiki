The Radiotherapy Outcomes Estimator (ROE) is a plug-in to CERR that allows users to interactively explore the impact of altering dose on Tumor Control Probability (TCP) and Normal Tissue Complication Probability (NTCP).  

## Features

* ROE enables selection of patient-specific prescription using published TCP models, and incorporating clinical limits on DVH metrics and NTCPs, including patient-specific clinical factors. 

* It facilitates protocol comparison by evaluating the maximum achievable Tumor Control Probability (TCP) or Biological Equivalent Dose (BED) under different treatment protocols, while meeting clinical (NTCP & dose-volume) constraints.

* It allows user to incorporate limits on NTCP, and dose-volume constraints. The first operative limit for each protocol is displayed by default, with an additional interface to view selected constraints, or to cycle through available constraints in the order of their violation. Expandable tool-tips are available to display the violated constraints, fraction size or fraction number resulting in violation, and the corresponding NTCP and tumor BED. 

* Planned doses are converted to the fraction number or fraction size used in the modeled datasets. 

## Distribution
* ROE is bundled with CERR. See: [*installing CERR*](https://github.com/cerr/CERR/wiki#installing).

## Further details
* [Architecture](https://github.com/cerr/CERR/wiki/ROE-architcture)
* [Current list of dosimetric models](https://github.com/cerr/CERR/wiki/Dosimetric-models)
* [Usage](https://github.com/cerr/CERR/wiki/Using-ROE)

* [Accessing ROE tools in Python](https://github.com/stratis-forge/roe-workflows/blob/main/demo_ROE_normal_tissue_and_tumor_response_curves.ipynb)
* [Harmonizing structure names for batch-mode](https://github.com/cerr/CERR/wiki/Harmonizing-structure-names-across-a-cohort)
* [Configuring JSON files for ROE](https://github.com/cerr/CERR/wiki/JSON-settings-for-ROE)

---
## Citing ROE

Iyer, A., et al. ROE (Radiotherapy Outcomes Estimator): An Open-Source Tool for Optimizing Radiotherapy Prescriptions (2023). *Computer Methods and Programs in Biomedicine: 107833.*