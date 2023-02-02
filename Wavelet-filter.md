CERR provides undecimated three dimensional Wavelet filtering as described in [Aerts et al](https://media.nature.com/original/nature-assets/ncomms/2014/140603/ncomms5006/extref/ncomms5006-s1.pdf#page=5). The original image is decomposed into 8 components by directional low-pass (scaling) and high-pass (wavelet) filtering. The 8 images resulting from filtering along L-R, A-P and S-I directions are LLL, LLH, LHL, LHH, HLL, HLH, HHL, HHH; where L refers to scaling and H refers to wavelet filtering.


## Sample filter configuration
The following settings can be used to (1) obtain the LLH decomposition using the daubechies-3 wavelet filter after cropping around the specified structure and padding by 3 voxel widths, and (2) calculate first-order statistics from the filtered image.


```json 
{

"structures": ["ROI"],

"imageType": {
  		   "Wavelets": {
			    	    "Direction": "LH",
				    "Wavelets":"db",
				    "Index": "3",
                                    "Level": 1,             #Warning: Levels other than 1 have not been tested for IBSI compliance.
			        }
	    },

"settings": {		   

                   "padding": {
                                "cropToMaskBounds": "yes",
                                "method": "mirror",  
                                "size": [3,3,0]
                              },

                   "firstOrder": { 
				       "offsetForEnergy": 0,
                                       "binNumEntropy":64
                                 }

	    }

}
```