### Decomposition of the Differential Scanning Calorimetry Spectra
![]( [[https://github.com/PiotrekZarzycki/Decomposition-Calorimetric-Spectra/repository/blob/master/Fitting_02.png]] )

This is a beta version of an automatic fitting and decomposition code for the differential scanning calorimetry (DSC) spectra into a sum of various types of Gaussian-like peaks. The number of peaks and their types are set by a user. The optimization procedure fits their sum to reproduce the experimental spectrum that is read from the data.
The constituent functions are of the following types:** Gauss, Hubbert, Lorentz.** 
If you are unhappy with the curve-fitting, you can manually change the values of fitting parameters.

This code was written as an exercise after the Holliday break 2017 (11 January/2017). 
I used data from Kedra-Krolik et al [1] paper for testing. This version is more an exercise than production code. 

References: [1] K. Kędra-Królik, I. Chmielewska, A. Michnik, P. Zarzycki, Blood Serum Calorimetry Indicates the Chemotherapeutic Efficacy in Lung Cancer Treatment, Sci Rep. 7 (2017) 87–7. doi:10.1038/s41598-017-17004-x.