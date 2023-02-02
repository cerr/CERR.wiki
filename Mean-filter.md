This is a simple sliding-window spatial filter that replaces the center value in the window with the average (mean) of all the pixel values in the window. 

## Sample filter configuration

The following settings can be used to apply a 5x5 (2D) mean filter after cropping around the specified structure and padding by 2 voxel widths, and calculate first-order statistics from the filtered image.

```json
{

"structures": ["ROI"],                               

"imageType": {                                   
  		  "Mean": {
			    "KernelSize": [5,5]
			  }
	    },

"settings": {		   

                   "padding": {
                                "cropToMaskBounds": "yes",
                                "method": "mirror",  
                                "size": [2,2,0]
			       },

                   "firstOrder": { 
				     "offsetForEnergy": 0,
                                     "binNumEntropy": 64   
                                 }

    }
}
```