![](https://github.com/rfinn/halphagui/blob/master/for_wiki/halphagui-screenshot.png)
halphagui was developed to help streamline the analysis of Halpha narrow-band imaging data.  The software takes the coadded R and Halpha images, and then 
* determines the filter ratio
* creates a continuum subtracted image
* fits the PSF in both images
* identifies galaxies in the FOV that have the right redshift


The user can then step through each galaxy to
* create a mask
* run galfit to fit a single-component sersic profile
* use the ellipse geometry from galfit to measure flux in elliptical apertures
* fit the ellipse geometry using photutils
* measure photometry for this second ellipse
* fit radial profiles and measure assorted isophotal quantities
* save measurements in a fits table

## Video Tutorials
[![Youtube Playlist](https://img.youtube.com/vi/rtT2mFvqZbo/0.jpg)](https://www.youtube.com/watch?v=rtT2mFvqZbo)


