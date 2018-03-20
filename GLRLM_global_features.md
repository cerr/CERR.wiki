The feature definitions are available in [IBSI section 4.7](https://arxiv.org/pdf/1612.07003.pdf#section.4.7)

## List of available features 

**1. Short Run Emphasis (SRE)**
measures the distribution of short runs. Higher value indicates fine textures.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)}{j^2}}}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)}{j^2}}}{N_z}" title="\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)}{j^2}}}{N_z}" /></a>
</div>
<br>

**2. Long Run Emphasis (LRE)**
measures the distribution of long runs. Higher value indicates coarse textures.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\textbf{P}(i,j)j^2}}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\textbf{P}(i,j)j^2}}{N_z}" title="\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\textbf{P}(i,j)j^2}}{N_z}" /></a>
</div>
<br>

**3. Gray Level Non-Uniformity (GLN)**
measure the distribution of runs over the gray values (Galloway, 1975).  The feature value is low when runs are equally distributed along grey levels. Thus a lower value indicates higher similarity in intensity values.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\left(\sum^{N_r}_{j=1}{\textbf{P}(i,j)}\right)^2}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\left(\sum^{N_r}_{j=1}{\textbf{P}(i,j)}\right)^2}{N_z}" title="\frac{\sum^{N_g}_{i=1}\left(\sum^{N_r}_{j=1}{\textbf{P}(i,j)}\right)^2}{N_z}" /></a>
</div>
<br>

**4. Gray Level Non-Uniformity Normalized**
is a normalized version of the grey level non-uniformity feature
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\left(\sum^{N_r}_{j=1}{\textbf{P}(i,j)}\right)^2}{N_z^2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\left(\sum^{N_r}_{j=1}{\textbf{P}(i,j)}\right)^2}{N_z^2}" title="\frac{\sum^{N_g}_{i=1}\left(\sum^{N_r}_{j=1}{\textbf{P}(i,j)}\right)^2}{N_z^2}" /></a>
</div>
<br>

**5. Run Length Non-Uniformity (RLN)**
measures the distribution of runs over the run lengths (Galloway, 1975). The feature value is low when runs are equally distributed along run lengths. 
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_r}_{j=1}\left(\sum^{N_g}_{i=1}{\textbf{P}(i,j)}\right)^2}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_r}_{j=1}\left(\sum^{N_g}_{i=1}{\textbf{P}(i,j)}\right)^2}{N_z}" title="\frac{\sum^{N_r}_{j=1}\left(\sum^{N_g}_{i=1}{\textbf{P}(i,j)}\right)^2}{N_z}" /></a>
</div>
<br>

**6. Run Length Non-Uniformity Normalized**
normalised version of the run length non-uniformity feature.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_r}_{j=1}\left(\sum^{N_g}_{i=1}{\textbf{P}(i,j)}\right)^2}{N_z^2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_r}_{j=1}\left(\sum^{N_g}_{i=1}{\textbf{P}(i,j)}\right)^2}{N_z^2}" title="\frac{\sum^{N_r}_{j=1}\left(\sum^{N_g}_{i=1}{\textbf{P}(i,j)}\right)^2}{N_z^2}" /></a>
</div>
<br>

**7. Run Percentage (RP)**
measures the fraction of the number of realized runs and the maximum number of potential runs (Galloway, 1975). Strongly linear or highly uniform ROI volumes produce a low run percentage. 
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex={\frac{N_z}{N_p}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?{\frac{N_z}{N_p}}" title="{\frac{N_z}{N_p}}" /></a>
</div>
<br>

**8. Low Gray Level Run Emphasis (LGLRE)**
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)}{i^2}}}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)}{i^2}}}{N_z}" title="\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)}{i^2}}}{N_z}" /></a>
</div>
<br>

**9. High Gray Level Run Emphasis (HGLRE)**
is a grey level analogue to long runs emphasis. The feature emphasizes high grey levels
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\textbf{P}(i,j)i^2}}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\textbf{P}(i,j)i^2}}{N_z}" title="\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\textbf{P}(i,j)i^2}}{N_z}" /></a>
</div>
<br>

**10. Short Run Low Gray Level Emphasis (SRLGLE)**
emphasizes runs in the upper left quadrant of the GLRLM, where short run lengths and low grey levels are located (Dasarathy and Holder, 1991). 
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)}{i^2j^2}}}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)}{i^2j^2}}}{N_z}" title="\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)}{i^2j^2}}}{N_z}" /></a>
</div>
<br>

**11. Short Run High Gray Level Emphasis (SRHGLE)**
emphasises runs in the lower left quadrant of the GLRLM, where short run lengths  and  high  grey  levels  are  located  (Dasarathy  and  Holder,  1991).
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)i^2}{j^2}}}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)i^2}{j^2}}}{N_z}" title="\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)i^2}{j^2}}}{N_z}" /></a>
</div>
<br>

**12. Long Run Low Gray Level Emphasis (LRLGLE)**
emphasises runs in the upper right quadrant of the GLRLM, where long run lengths and low grey levels are located (Dasarathy and Holder, 1991).
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)j^2}{i^2}}}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)j^2}{i^2}}}{N_z}" title="\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)j^2}{i^2}}}{N_z}" /></a>
</div>
<br>

**13. Long Run High Gray Level Emphasis (LRHGLE)**
emphasises runs in the lower right quadrant of the GLRLM, where long run lengths  and  high  grey  levels  are  located  (Dasarathy  and  Holder,  1991). 
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\textbf{P}(i,j)i^2j^2}}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\textbf{P}(i,j)i^2j^2}}{N_z}" title="\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\textbf{P}(i,j)i^2j^2}}{N_z}" /></a>
</div>
<br>

**14. Grey Level Variance**
measures the variance in runs for the grey levels.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{p(i,j)(i&space;-&space;\mu)^2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{p(i,j)(i&space;-&space;\mu)^2}" title="\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{p(i,j)(i - \mu)^2}" /></a>
</div>
<br>

**15. Run Length Variance**
measures the variance in runs for run lengths.
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{p(i,j)(j&space;-&space;\mu)^2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{p(i,j)(j&space;-&space;\mu)^2}" title="\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{p(i,j)(j - \mu)^2}" /></a>
</div>
<br>

where
<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=N_g" target="_blank"><img src="https://latex.codecogs.com/gif.latex?N_g" title="N_g" align="middle"/></a> is the total number of gray levels in the image.
<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=N_r" target="_blank"><img src="https://latex.codecogs.com/gif.latex?N_r" title="N_r" align="middle"/></a> is the total number of run lengths in the image.
<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=N_p" target="_blank"><img src="https://latex.codecogs.com/gif.latex?N_p" title="N_p" align="middle"/></a> is the total number of voxels in the image.
<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=N_z" target="_blank"><img src="https://latex.codecogs.com/gif.latex?N_z" title="N_z" align="middle"/></a> is the number of runs in the image in a particular direction.
<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=\textbf{P}(i,j)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\textbf{P}(i,j)" title="\textbf{P}(i,j)" /></a> is the run length matrix for a particular direction.
<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=p(i,j)&space;=&space;\frac{\textbf{P}(i,j)}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?p(i,j)&space;=&space;\frac{\textbf{P}(i,j)}{N_z}" title="p(i,j) = \frac{\textbf{P}(i,j)}{N_z}" align="middle"/></a> is the normalized run length matrix for a particular direction.
<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=\mu&space;=&space;\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{i\&space;p(i,j)}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\mu&space;=&space;\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{i\&space;p(i,j)}" title="\mu = \sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{i\ p(i,j)}" align="middle"/></a>
<br>
