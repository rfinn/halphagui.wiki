Coming soon (I promise!) - video of session start to finish

# Starting the gui

```
python ~/github/halphagui/halphamain.py 0
```
* the zero means we are NOT in testing mode.
* if this is set to 1, then halphamain will try to load a bunch of files that it probably won't be able to find.

# First Steps - global settings
* Enter prefix into the prefix text box - this should be the group/cluster name if you are analyzing a group.  not sure what to do yet for the Virgo galaxies...
* in setup menu, select:
  * the R image 
  * the Halpha image
  * the NSA catalog
  * the AGC catalog path
* select the Halpha filter - if you don't know the filter, you should be able to find it in the Halpha image header or the observing log.

## Example - running on my laptop

```
python ~/github/halphagui/halphamain.py --virgo --rimage /media/rfinn/hdata/coadds/BOK2021pipeline/VF-20210418-BOK-VFID6406-r.fits --haimage /media/rfinn/hdata/coadds/BOK2021pipeline/VF-20210418-BOK-VFID6406-Ha4.fits --prefix BOK-VFID6406 --psfdir /media/rfinn/hdata/psf-images/ --tabledir /home/rfinn/research/Virgo/tables-north/v2/ 

```

# Determine Filter Ratio

* click filter ratio button, sit back, and wait.  This runs Source Extractor on the R and Halpha images and then calculates the ratio of Halpha flux/R flux.  It also makes a nice plot.
* when you are finished, the Halpha image in the large frame will be replaced with the continuum-subtracted H-alpha image
* it is now time to smell the roses - browse the continuum subtracted image and marvel at the fruits of your labor.
* have I mentioned that Halpha is the single coolest emission line?

# Build PSF

* this will build a model PSF for both the R and Halpha image
* this take a while, but it is worth the wait
* we need to do this so that galfit can accurately model the central region of each galaxy.  We want to get our sersic indices right!
