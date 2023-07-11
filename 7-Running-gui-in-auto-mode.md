The gui can be run in auto mode to generate a first-pass of the analysis.  The results can be inspected, and then galaxies that require more interaction can be run again in interactive mode.
# Need to rerun halphagui with v2 catalogs
Everything so far has used the v1 catalogs.

# HDI data

I have all of the HDI data in 

```
/mnt/qnap_home/rfinn/Halpha/reduced/virgo-coadds-HDI
```

This is all the data from 2017, 2018 and 2020 - 31 pointings in total.  There is one additional pointing that is made from the combination of pointings 12 and 13 in the 2017 data.

# INT data

# BOK data

We had two runs at the Bok 2.3m in March and April of 2021.  The images were reduced by F. Valdes using the noao pipeline, and I then wrote <a href="https://github.com/rfinn/HalphaImaging/blob/master/python3/BOK_run_swarp.py">a program to coadd the images.</a> 

The individual images are in

```
/media/rfinn/hdata/BOK2021pipeline/rawimages/
```

This is the directory where I build the coadds by calling (as the last step):
```
 python ~/github/HalphaImaging/python3/BOK_run_swarp.py --filestring ksb --swarp --getzp --normbyexptime
```

The images are named
```
nVF-20210414-BOK-VFID0422-Ha4.fits  
VF-20210414-BOK-VFID0422-Ha4.weight.fits  
nVF-20210414-BOK-VFID0422-r.fits  
VF-20210414-BOK-VFID0422-r.weight.fits
```
I then copy the mosaics to 
```
/media/rfinn/hata/coadds/BOK2021pipeline/
```
and change `nVF` to `VF`.

# Build PSF images for all coadds at once

From the directory where you want the psf images (e.g. /media/rfinn/hdata/psf-images/), run

```
python ~/github/halphagui/batch_buildpsf.py --coaddir /media/rfinn/hdata/coadds/BOK2021pipeline/
```

This will create the psf images and plots in the current directory.

For the BOK images, the command is
```
python ~/github/halphagui/batch_buildpsf.py --coaddir /media/rfinn/hdata/coadds/virgo-coadds-int-2022/ --int
```


For the BOK images, the command is
```
python ~/github/halphagui/batch_buildpsf.py --coaddir /media/rfinn/hdata/coadds/BOK2021pipeline/ --bok
```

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

# Make sure coadded images are the same size

NGC5846 pointing 7 images are different sizes.  Need to align them.
```
python ~/github/HalphaImaging/python3/INT_align_images.py --image1 nNGC5846_07Ha.fits --image2 nNGC5846_07R.fits
```
# Run gui in auto mode

```
usage: batch_gui.py [-h] [--coaddir COADDIR] [--hdi] [--mosaic] [--bok]
                    [--psfdir PSFDIR]

run the halpha gui in automatic mode. Run this from the directory where you
want the output data stored. For example: /home/rfinn/research/Virgo/gui-
output-NGC5846/

optional arguments:
  -h, --help         show this help message and exit
  --coaddir COADDIR  directory for coadds. Default is
                     /home/rfinn/data/reduced/virgo-coadds/feb2019-int/
  --hdi              set this for HDI data. it will grab the filenames
                     according to the HDI naming convention for the coadded
                     images.
  --mosaic           set this for Mosaic data. it will grab the filenames
                     according to Becky's naming convention for the coadded
                     images.
  --bok              set this for Bok 90prime data. it will grab the filenames
                     according to naming convention for the 90Prime images.
  --psfdir PSFDIR    directory containing PSF images. Default is
                     /home/rfinn/data/reduced/psf-images/, which is for
                     laptop. When running on virgo vms, set to
                     /mnt/qnap_home/rfinn/Halpha/reduced/psf-images/

```
Becky's images don't have associated weight files.  Will need to update the gui to handle the case where a weight file is not found.  Nevermind - halphamain.py already accounts for this.

EXAMPLE 1:

Running on NGC5846 mosaic data from Becky.  On my laptop, from ~/research/Virgo/gui-output-NGC5846/ directory, I ran:
```
python ~/github/halphagui/batch_gui.py --coaddir /home/rfinn/data/reduced/NGC5846/ --mosaic

```

EXAMPLE 2:

running on 90prime data on the virgo vms

```
python ~/github/halphagui/batch_gui.py --coaddir /mnt/qnap_home/rfinn/Halpha/reduced/virgo-coadds-BOK-2021/ --bok --psfdir /mnt/qnap_home/rfinn/Halpha/reduced/psf-images/
```

EXAMPLE 3:

running on INT 20222 data on the virgo laptop

```
python ~/github/halphagui/batch_gui.py --coaddir /media/rfinn/hdata/coadds/virgo-coadds-INT-2022/  --psfdir /media/rfinn/hdata/psf-images/
```
Then let it fly.

# Running in auto mode on draco

## Set up environment

Activate halphagui venv

```
cd github/halphagui
source venv/bin/activate
```

## Create a list of all the Virgo r-band coadds
```
cd /data-pool/Halpha/coadds/all-virgo-coadds
python ~/github/Virgo/programs/get_coadd_names.py 
```

This creates `virgo-coadds-fullpath.txt`, with the full path to one coadd per line.

## Create new output directory
Move to output directory
```
cd /data-pool/Halpha/halphagui-output-20230711
```
## Run a test
Run in testing mode, which just runs the first image
```
python ~/github/halphagui/batch_gui.py --testing
```

## Run batch_gui in parallel
copy the list of files to the current directory (just to shorten the parallel command)
```
cp /data-pool/Halpha/coadds/all-virgo-coadds/virgo-coadds-fullpath.txt .
```

```
parallel --eta python ~/github/halphagui/batch_gui.py --oneimage :::: virgo-coadds-fullpath.txt > logfile 2>&1 &
```

I didn't time this, unfortunately, but the ETA line says the average runtime is 7.2s per galaxy.
```
ETA: 0s Left: 0 AVG: 7.17s  local:0/226/100%/7.2s
```
So I think the correct math is
```
226 * 7.2s /60s = 27.12 min
```

# Get cutouts for all galaxies
I rewrote `generate_all_cutout_plots.py` to run in parallel.
```
conda activate virgo
```

In the cutout directory (e.g.  on draco /data-pool/Halpha/halphagui-output-20230711/cutouts/), create a list of all the cutout directories:
```
ls -d VFID* > virgo-cutouts.txt
```
This creates a list of 718 cutout directories, which includes objects that were observed multiple times.

## Test one galaxy
```
python ~/github/HalphaImaging/python3/generate_all_cutout_plots.py --onegal VFID3236-NGC2592-BOK-20220425-VFID3248
```
## Run on the full sample

In cutouts subdirectory (e.g. /data-pool/Halpha/halphagui-output-20230711/cutouts/), run
```
parallel python ~/github/HalphaImaging/python3/generate_all_cutout_plots.py --onegal :::: virgo-cutouts.txt
```

NOTE: This is pretty slow.  I rewrote on 2023-07-11 to use parallel.  

# Build webpage for cutouts
In order for the webpage to have the right images in the **Next** and **Previous** links, all of the cutouts need to be in the same directory.  The program gets the Previous and Next images from the list of subdirectories.  So after running generate_all_cutout_plots.py, move the cutouts to ~/research/Virgo/all-cutouts-20210309/

```
cd /home/rfinn/research/Virgo/gui-output-NGC5846/cutouts
mv * ~/research/virgo-cutouts/all-cutouts-20210309/
```
Then move to the cutout directory to  build the webpages:
```
cd ~/research/Virgo/all-cutouts-20210309/
```
and run the code to build the webpage for each cutout:
```
python ~/github/Virgo/programs/build_web_cutouts.py
```
# Build index page for cutouts

In the same directory, run:
```
python /home/rfinn/github/Virgo/programs/build_index_cutouts.py
```

# Sync webpages to live website

```
cd ~/research/Virgo-dev/html-dev/

```