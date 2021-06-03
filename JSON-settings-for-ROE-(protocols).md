Treatment protocols are defined through JSON files by specifying the total dose and number of fractions. Additionally, JSON files for the models (TCP/BED and NTCP) and clinical criteria to be evaluated are listed for each protocol. 

## Paths to JSON files
Paths to to directories containing the protocol/model/criteria files should be specified in [CERROptions.json](https://github.com/cerr/CERR/blob/master/CERR_core/CERROptions.json) :

"ROEProtocolPath" : "your/path/to/protocolsDir",   
"ROEModelPath" : "your/path/to/modelsDir",  
"ROECriteriaPath" : "your/path/to/criteriaDir",  

## Syntax for treatment protocols
```
{  
 "name": "Protocol1",  
 "totalDose": D,  
 "numFractions": N,  
 "models": {   
             "model1":{"modelFile" : "modelFileName1.json"},   
             "model2":{"modelFile" : "modelFileName2.json"}    
           },  
 "criteriaFile": "criteriaFileName1.json"  
}  
```

### Example
```
{  
 "name": "Protocol 4Gyx15",  
 "totalDose": 60,  
 "numFractions": 15,
 "models": {  
	    "Esophagitis (Huang)": {"modelFile": "Esophagitis (Huang).json"},  
	    "Pneumonitis(Appelt)": {"modelFile": "Pneumonitis (Appelt-Thor).json"},  
            "BED":{"modelFile": "Lung BED (Jeong).json"}  
            },  
 "criteriaFile": "LungCriteria_15x4.json"  
}
```
### Sample JSON files
* [Sample protocols] (https://github.com/cerr/CERR/tree/master/CERR_core/PlanAnalysis/sampleFilesForROE/Protocols)