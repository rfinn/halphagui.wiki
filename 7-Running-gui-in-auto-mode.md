The gui can be run in auto mode to generate a first-pass of the analysis.  The results can be inspected, and then galaxies that require more interaction can be run again in interactive mode.

# HDI data

I have all of the HDI data in 

```
/mnt/qnap_home/rfinn/Halpha/reduced/virgo-coadds-HDI
```

This is all the data from 2017, 2018 and 2020 - 31 pointings in total.  There is one additional pointing that is made from the combination of pointings 12 and 13 in the 2017 data.

# Build PSF images for all coadds at once

From the directory where you want the psf images (e.g. /mnt/qnap_home/rfinn/Halpha/reduced/psf-images/), run

```
python ~/github/halphagui/batch_buildpsf.py --coaddir /mnt/qnap_home/rfinn/Halpha/reduced/virgo-coadds-HDI/
```

This will create the psf images and plots in the current directory.

# Build webpage for coadds


# Run gui in auto mode


# Get cutouts for all galaxies

# Build webpage for cutouts

# Build index page for cutouts

