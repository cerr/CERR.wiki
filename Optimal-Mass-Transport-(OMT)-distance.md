## Formulation

Wasserstein distance is a metric for distributions derived from optimal mass transport. The formulation of OMT due to Monge and Kantorovich [3,4] may be expressed as follows:
<img src="https://render.githubusercontent.com/render/math?math=\inf_{\pi\in\Pi(\rho_0,\rho_1)}\int_{E}c(x,y)\pi(dx,dy),">
 where <img src="https://render.githubusercontent.com/render/math?math=\Pi(\rho_0,\rho_1)"> denotes the set of all the couplings between <img src="https://render.githubusercontent.com/render/math?math=\rho_0"> and <img src="https://render.githubusercontent.com/render/math?math=\rho_1"> (joint distributions whose two marginal distributions are <img src="https://render.githubusercontent.com/render/math?math=\rho_0"> and <img src="https://render.githubusercontent.com/render/math?math=\rho_1">; <img src="https://render.githubusercontent.com/render/math?math=\c(x,y)"> is the cost of moving unit mass from _x_ to _y_. The optimal <img src="https://render.githubusercontent.com/render/math?math=\pi"> gives a transport plan from <img src="https://render.githubusercontent.com/render/math?math=\rho_0"> to <img src="https://render.githubusercontent.com/render/math?math=\rho_1">. And the optimal value of the object function is called Wasserstein distance.


## Application
### Compare dose distributions

### Compare images

## Example 
See [Jupyter notebook](https://github.com/cerr/CERR/blob/octave_dev/Jupyter_Notebooks/demo_OMT_distance_between_dose_distributions.ipynb) demonstrating OMT distance between two dose distributions, computed using CERRx.

## References
1. Jean-David Benamou and Yann Brenier. A computational fluid mechanics solution to the Monge-Kantorovich mass transfer problem. Numerische Mathematik, 84(3):375{393, 2000.
2. Lenaic Chizat, Gabriel Peyre, Bernhard Schmitzer, and Francois-Xavier Vialard. An interpolating distance between optimal transport and Fisher-Rao metrics. Foundations of Computational Mathematics, 10:1{44, 2016.
3. Cedric Villani. Topics in Optimal Transportation. American Mathematical Soc., 2003.
4. Cedric Villani. Optimal Transport: Old and New, volume 338. Springer Science & Business Media, 2008.