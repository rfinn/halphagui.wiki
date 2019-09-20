halphagui was developed to help streamline the analysis of Halpha narrow-band imaging data.  The software take the coadded R and Halpha images, and then 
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



### Required Software
* galfit

# Running the gui with Siena coadds


# Running gui with Union coadds
* calibrate zeropoint
* normalize images by exposure time - code expects images in units of ADU/s
