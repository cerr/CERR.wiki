The feature definitions are available in [IBSI](https://arxiv.org/pdf/1612.07003.pdf) section 4.7

## List of available features 

**1. Short Run Emphasis (SRE)**
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)}{j^2}}}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)}{j^2}}}{N_z}" title="\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)}{j^2}}}{N_z}" /></a>
</div>
<br>

**2. Long Run Emphasis (LRE)**
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\textbf{P}(i,j)j^2}}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\textbf{P}(i,j)j^2}}{N_z}" title="\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\textbf{P}(i,j)j^2}}{N_z}" /></a>
</div>
<br>

**3. Gray Level Non-Uniformity (GLN)**
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\left(\sum^{N_r}_{j=1}{\textbf{P}(i,j)}\right)^2}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\left(\sum^{N_r}_{j=1}{\textbf{P}(i,j)}\right)^2}{N_z}" title="\frac{\sum^{N_g}_{i=1}\left(\sum^{N_r}_{j=1}{\textbf{P}(i,j)}\right)^2}{N_z}" /></a>
</div>
<br>

**4. Gray Level Non-Uniformity Normalized**
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\left(\sum^{N_r}_{j=1}{\textbf{P}(i,j)}\right)^2}{N_z^2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\left(\sum^{N_r}_{j=1}{\textbf{P}(i,j)}\right)^2}{N_z^2}" title="\frac{\sum^{N_g}_{i=1}\left(\sum^{N_r}_{j=1}{\textbf{P}(i,j)}\right)^2}{N_z^2}" /></a>
</div>
<br>

**5. Run Length Non-Uniformity (RLN)**
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_r}_{j=1}\left(\sum^{N_g}_{i=1}{\textbf{P}(i,j)}\right)^2}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_r}_{j=1}\left(\sum^{N_g}_{i=1}{\textbf{P}(i,j)}\right)^2}{N_z}" title="\frac{\sum^{N_r}_{j=1}\left(\sum^{N_g}_{i=1}{\textbf{P}(i,j)}\right)^2}{N_z}" /></a>
</div>
<br>

**6. Run Length Non-Uniformity Normalized**
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_r}_{j=1}\left(\sum^{N_g}_{i=1}{\textbf{P}(i,j)}\right)^2}{N_z^2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_r}_{j=1}\left(\sum^{N_g}_{i=1}{\textbf{P}(i,j)}\right)^2}{N_z^2}" title="\frac{\sum^{N_r}_{j=1}\left(\sum^{N_g}_{i=1}{\textbf{P}(i,j)}\right)^2}{N_z^2}" /></a>
</div>
<br>

**7. Run Percentage (RP)**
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
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\textbf{P}(i,j)i^2}}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\textbf{P}(i,j)i^2}}{N_z}" title="\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\textbf{P}(i,j)i^2}}{N_z}" /></a>
</div>
<br>

**10. Short Run Low Gray Level Emphasis (SRLGLE)**
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)}{i^2j^2}}}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)}{i^2j^2}}}{N_z}" title="\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)}{i^2j^2}}}{N_z}" /></a>
</div>
<br>

**11. Short Run High Gray Level Emphasis (SRHGLE)**
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)i^2}{j^2}}}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)i^2}{j^2}}}{N_z}" title="\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)i^2}{j^2}}}{N_z}" /></a>
</div>
<br>

**12. Long Run Low Gray Level Emphasis (LRLGLE)**
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)j^2}{i^2}}}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)j^2}{i^2}}}{N_z}" title="\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\frac{\textbf{P}(i,j)j^2}{i^2}}}{N_z}" /></a>
</div>
<br>

**13. Long Run High Gray Level Emphasis (LRHGLE)**
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\textbf{P}(i,j)i^2j^2}}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\textbf{P}(i,j)i^2j^2}}{N_z}" title="\frac{\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{\textbf{P}(i,j)i^2j^2}}{N_z}" /></a>
</div>
<br>

**14. Grey Level Variance**
<div style="width:100%;text-align:center;">
<a href="https://www.codecogs.com/eqnedit.php?latex=\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{p(i,j)(i&space;-&space;\mu)^2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{p(i,j)(i&space;-&space;\mu)^2}" title="\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{p(i,j)(i - \mu)^2}" /></a>
</div>
<br>

**15. Run Length Variance**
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
<a href="https://www.codecogs.com/eqnedit.php?latex=\textbf{P}(i,j|\theta)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\textbf{P}(i,j|\theta)" title="\textbf{P}(i,j|\theta)" align="middle"/></a> is the run length matrix for a particular direction.
<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=p(i,j)&space;=&space;\frac{\textbf{P}(i,j)}{N_z}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?p(i,j)&space;=&space;\frac{\textbf{P}(i,j)}{N_z}" title="p(i,j) = \frac{\textbf{P}(i,j)}{N_z}" align="middle"/></a> is the normalized run length matrix for a particular direction.
<br>
<a href="https://www.codecogs.com/eqnedit.php?latex=\mu&space;=&space;\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{i\&space;p(i,j)}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\mu&space;=&space;\sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{i\&space;p(i,j)}" title="\mu = \sum^{N_g}_{i=1}\sum^{N_r}_{j=1}{i\ p(i,j)}" align="middle"/></a>
<br>
