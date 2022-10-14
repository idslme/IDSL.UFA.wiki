The peak spacing and intensity cutoff parameters are used to trim theoretical isotopic profile models to appropriately compare them against experimental spectra.

<img src='https://github.com/idslme/IDSL.UFA/blob/main/UFA_educational_files/Peak_Spacing_Intensity_Cutoff/Peak_Spacing_Intensity_Cutoff.PNG?raw=true' width="1000px" align="center" />

## Peak spacing
The peak spacing (Da) parameter is defined to integrate **continuum** theoretical isotopic profile models into **centroid** theoretical isotopic profile models. This parameter attempts to regulate merging a cluster of adjacent isotopologues within the peak spacing window (Da) into one isotopologue. Peak spacing is suggested to be adjusted according to the instrument resolution.

## Intensity cutoff
The intensity cutoff (%) parameter is defined to remove isotopologues below a cutoff which can not be detected naturally. Intensity cutoff is suggested to be adjusted according to the instrument sensitivity.

##
**Tip:** To preserve continuum isotopic profiles, `0` should be used for these two parameters.

## Citation
Fakouri Baygi, S., Crimmins, B.S., Hopke, P.K. Holsen, T.M. [Comprehensive emerging chemical discovery: novel polyfluorinated compounds in Lake Michigan trout](https://pubs.acs.org/doi/10.1021/acs.est.6b01349). *Environmental Science and Technology*, **2016**, *50(17)*, 9460-9468.


Fakouri Baygi, S., Fernando, S., Hopke, P.K., Holsen, T.M. and Crimmins, B.S. [Automated Isotopic Profile Deconvolution for High Resolution Mass Spectrometric Data (APGC-QToF) from Biological Matrices](https://pubs.acs.org/doi/10.1021/acs.analchem.9b03335). *Analytical chemistry*, **2019**, *91(24)*, 15509-15517.