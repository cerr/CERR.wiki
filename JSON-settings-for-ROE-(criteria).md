Clinical criteria (guidelines and hard constraints) on dose-volume metrics or NTCP are defined through JSON files following the syntax below.

## Syntax
```
{
 "name": "critName",
 "numFrx": N,
 "structures": {
		"str1": {
 			  "abRatio": ab1,
        	          "criteria": { 
                                       "crit1": {
				                 "function":"fn1",
                                                 "parameters": {
								 "param1": {
									     "val": V1
								            },
					          "limit": L1
				                 }
			               },
			  "guidelines": {
					 "crit2":{
						  "function": "fn2",
						   "limit":L2
						}
					}
		         }
		}
}
				      
```

*Note* : For limits on NTCP, the function name should be listed as "ntcp".

## Example
See [sample](https://github.com/cerr/CERR/blob/master/CERR_core/PlanAnalysis/sampleFilesForROE/Criteria/LungCriteria_4x15.json) JSON file with clinical criteria for the 4Gy x 15 conventional lung treatment protocol.


## Paths to JSON files
Paths to to directory containing JSON-format criteria files should be specified in [CERROptions.json](https://github.com/cerr/CERR/blob/master/CERR_core/CERROptions.json):

"ROECriteriaPath" : "your/path/to/criteriaDir",