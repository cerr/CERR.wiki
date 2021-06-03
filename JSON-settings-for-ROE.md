Treatment protocols, dosimetric model parameters, and clinical criteria for [ROE](https://github.com/cerr/CERR/wiki/Radiotherapy-Outcomes-Estimator-(ROE)) are defined via [JSON](https://www.json.org/json-en.html).

## JSON configuration
 * [Defining treatment protocols](https://github.com/cerr/CERR/wiki/JSON-settings-for-ROE-(protocols))
 * [Defining model parameters](https://github.com/cerr/CERR/wiki/JSON-settings-for-ROE-(models))
 * [Defining clinical criteria](https://github.com/cerr/CERR/wiki/JSON-settings-for-ROE-(criteria))

## Paths to JSON files
Paths to to directories containing the protocol/model/criteria files should be specified in [CERROptions.json](https://github.com/cerr/CERR/blob/master/CERR_core/CERROptions.json) :

"ROEProtocolPath" : "your/path/to/protocolsDir",   
"ROEModelPath" : "your/path/to/modelsDir",  
"ROECriteriaPath" : "your/path/to/criteriaDir", 