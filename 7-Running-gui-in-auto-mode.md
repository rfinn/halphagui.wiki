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

This program has the paths to the relevant files coded in, and I have cases for running this on my laptop vs the virgo vms, and for HDI, INT, and Becky's NGC data.  You need to set these flags in the program before running.  I should try to make this more general, especially if we are going to run all of the group data through this...

The directory with the coadds and the output directory for the html are specified, so it doesn't matter which directory you run this code from.

```
python ~/github/Virgo/programs/build_web_coadds.py
```


# Create index page

This code will look in ~/research/Virgo/html-dev/coadds/ and grab all the folder names.  It then makes the index.html file.

Run from /home/rfinn/research/Virgo/html-dev/coadds

```
/home/rfinn/github/Virgo/programs/build_coadd_index.py
```
# Run gui in auto mode


# Get cutouts for all galaxies
```
python 
```

# Build webpage for cutouts

```
python ~/github/Virgo/programs/build_web_cutouts.py
```
# Build index page for cutouts

```
python /home/rfinn/github/Virgo/programs/build_index_cutouts.py
```

# Sync webpages to live website