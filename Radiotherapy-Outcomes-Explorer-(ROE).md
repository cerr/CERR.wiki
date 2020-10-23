The Radiotherapy Outcomes Explorer (ROE) is a plug-in to CERR that allows users to interactively explore the impact of altering dose on Tumor Control Probability (TCP) and Normal Tissue Complication Probability (NTCP).  

## Features

* ROE facilitates patient-specific protocol selection by comparing the maximum achievable Tumor Control Probability (TCP) or Biological Equivalent Dose (BED) under different treatment protocols, while meeting clinical (NTCP & dose-volume) constraints.

* It allows user to incorporate limits on NTCP, and dose-volume constraints. The first operative limit for each protocol is displayed by default, with an additional interface to view selected constraints, or to cycle through available constraints in the order of their violation. Expandable tool-tips are available to display the violated constraints, fraction size or fraction number resulting in violation, and the corresponding NTCP and tumor BED. 

* Planned doses are converted to the fraction number or fraction size used in the modeled datasets. 

## Further details
* [Architecture](https://github.com/cerr/CERR/wiki/ROE-architcture)
* [Usage](https://github.com/cerr/CERR/wiki/Using-ROE)
* [JSON settings for ROE](https://github.com/cerr/CERR/wiki/JSON-settings-for-ROE)


## References 

1. Iyer, A., Jackson, A., Apte, A., Thor, M., & Deasy, J. (2017). ROE: Radiotherapy Outcomes Estimator-An Open-Source Tool for Modeling Radiotherapy Outcomes: SU-I-GPD-T-251. Medical Physics, 44(6).

2. Iyer, A., Jackson, A., Apte, A., Thor, M., Fontanella, A., Oh, J., & Deasy, J. (2018, June). Updates to Radiotherapy Outcomes Estimator (ROE) for Protocol Comparison and Display of Clinical Constraints. In MEDICAL PHYSICS (Vol. 45, No. 6, pp. E256-E256). 111 RIVER ST, HOBOKEN 07030-5774, NJ USA: WILEY.