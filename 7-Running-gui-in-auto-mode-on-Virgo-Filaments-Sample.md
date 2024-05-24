The gui can be run in auto mode to generate a first-pass of the analysis.  The results can be inspected, and then galaxies that require more interaction can be run again in interactive mode.

Running in July 2023 with v2 catalogs.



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

# Running gui in auto mode on draco

## Set up environment

Activate halphagui venv

```
cd github/halphagui
source venv/bin/activate
```

or, from any directory:

```
source ~/github/halphagui/venv/bin/activate
```

## Create a list of all the Virgo r-band coadds
```
cd /data-pool/Halpha/coadds/all-virgo-coadds
python ~/github/Virgo/programs/get_coadd_names.py 
```

This creates `virgo-coadds-fullpath.txt`, with the full path to each coadd, with one coadd per line.

## Create new output directory
Create a new output directory off of `/data-pool/Halpha/`:

```
cd /data-pool/Halpha
mkdir halphagui-output-20230711
```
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

Then use `parallel` to run the program on each file in the `virgo-coadds-fullpath.txt` file:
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

Made some updates, and the gui is taking A LOT longer to run, like 41 sec per target.  :(  I will need to figure out what is taking so long...
* added sky measurement for halpha image in photwrapper.py.  I took this out b/c I thought this was the time sink, but it's still pretty long.  It could be that a few fields with really large galaxies are bringing up the average.
* I'm calculating M20, but this can't be the difference.
* Jan 2024: this is still taking a LONG time.  I'm going to submit an issue.  I'm guessing that a few galaxies are sucking up a lot of time, and average time per pointing is moving northward of 56 s with 5 still remaining (compared to 7 sec).  I probably need to set a max size for the cutouts, or put in some cutout sizes by hand for the biggest galaxies.  For example, M51 does not need a cutout 2.5x the size of the galaxy - this is just way too big, and more than I need to get a good sky value.
* The dramatic increase in computation time could also be due to running STATMORPH, as this code is pretty slow.


**After Updating Cutout Sizes**: output from parallel

```
ETA: 0s Left: 0 AVG: 66.75s  local:0/225/100%/66.8s
```

## When things go wrong

### Check for coadds with no output file

```
(venv) rfinn@draco:/data-pool/Halpha/halphagui-output-20230826$ python ~/github/havirgo/python/get_coadds_missing_gui_output.py 
```

This gives the output:
```

Checking for coadds in virgo-coadds-fullpath.txt with no output file

no match for  /data-pool/Halpha/coadds/all-virgo-coadds/VF-235.011+12.538-BOK-20210418-VFID4796-r.fits

```

#### Naming Inconsistencies

2024-05-22 - after rerunning with updated cutout sizes and shifted r-band images, I ran into a problem where 7 BOK fields did not run through gui.  This is because coordinates are different between r and halpha images.  It looks like I renamed the r-band images before, so I will need to do this again (old-BOK-rband directory contains the prior versions, and these have coords that match the halpha).

```
rfinn@draco:/data-pool/Halpha/halphagui-output-20240521$ python ~/github/havirgo/python/get_coadds_missing_gui_output.py

Checking for coadds in virgo-coadds-fullpath.txt with no output file

no match for  /data-pool/Halpha/coadds/all-virgo-coadds/VF-153.444+43.506-BOK-20210416-VFID1844-r-shifted.fits
no match for  /data-pool/Halpha/coadds/all-virgo-coadds/VF-182.849+42.809-BOK-20210414-VFID1901-r-shifted.fits
no match for  /data-pool/Halpha/coadds/all-virgo-coadds/VF-193.962+29.362-BOK-20210416-VFID2997-r-shifted.fits
no match for  /data-pool/Halpha/coadds/all-virgo-coadds/VF-204.718+33.227-BOK-20220426-VFID2661-r-shifted.fits
no match for  /data-pool/Halpha/coadds/all-virgo-coadds/VF-217.952+07.680-BOK-20210414-VFID5541-r-shifted.fits
no match for  /data-pool/Halpha/coadds/all-virgo-coadds/VF-239.851+17.631-BOK-20220424-VFID3948-r-shifted.fits
no match for  /data-pool/Halpha/coadds/all-virgo-coadds/VF-246.890+21.522-BOK-20220426-VFID3598-r-shifted.fits
```

```
rfinn@draco:/data-pool/Halpha/halphagui-output-20240521$ cd ../coadds/all-virgo-coadds
rfinn@draco:/data-pool/Halpha/coadds/all-virgo-coadds$ ls *BOK-20210416-VFID1844*
VF-153.443+43.506-BOK-20210416-VFID1844-Ha4.cat         VF-153.443+43.506-BOK-20210416-VFID1844-Ha4.fits         VF-153.444+43.506-BOK-20210416-VFID1844-r-shifted.fits
VF-153.443+43.506-BOK-20210416-VFID1844-Ha4-CS.fits     VF-153.443+43.506-BOK-20210416-VFID1844-Ha4.weight.fits  VF-153.444+43.506-BOK-20210416-VFID1844-r.weight-shifted.fits
VF-153.443+43.506-BOK-20210416-VFID1844-Ha4-CS-ZP.fits  VF-153.443+43.506-BOK-20210416-VFID1844_pan_tab.csv
```

Renaming r-band to match:
```
mv VF-153.444+43.506-BOK-20210416-VFID1844-r-shifted.fits VF-153.443+43.506-BOK-20210416-VFID1844-r-shifted.fits
mv VF-153.444+43.506-BOK-20210416-VFID1844-r.weight-shifted.fits VF-153.443+43.506-BOK-20210416-VFID1844-r.weight-shifted.fits
```

Fixing all

```
mv VF-153.444+43.506-BOK-20210416-VFID1844-r-shifted.fits VF-153.443+43.506-BOK-20210416-VFID1844-r-shifted.fits
mv VF-153.444+43.506-BOK-20210416-VFID1844-r.weight-shifted.fits VF-153.443+43.506-BOK-20210416-VFID1844-r.weight-shifted.fits
mv VF-182.849+42.809-BOK-20210414-VFID1901-r-shifted.fits VF-182.849+42.808-BOK-20210414-VFID1901-r-shifted.fits
mv VF-182.849+42.809-BOK-20210414-VFID1901-r.weight-shifted.fits VF-182.849+42.808-BOK-20210414-VFID1901-r.weight-shifted.fits
mv VF-193.962+29.362-BOK-20210416-VFID2997-r-shifted.fits VF-193.962+29.363-BOK-20210416-VFID2997-r-shifted.fits
mv VF-193.962+29.362-BOK-20210416-VFID2997-r.weight-shifted.fits VF-193.962+29.363-BOK-20210416-VFID2997-r.weight-shifted.fits
mv VF-204.718+33.227-BOK-20220426-VFID2661-r-shifted.fits VF-204.718+33.228-BOK-20220426-VFID2661-r-shifted.fits
mv VF-204.718+33.227-BOK-20220426-VFID2661-r.weight-shifted.fits VF-204.718+33.228-BOK-20220426-VFID2661-r.weight-shifted.fits
mv VF-217.952+07.680-BOK-20210414-VFID5541-r-shifted.fits VF-217.952+07.681-BOK-20210414-VFID5541-r-shifted.fits
mv VF-217.952+07.680-BOK-20210414-VFID5541-r.weight-shifted.fits VF-217.952+07.681-BOK-20210414-VFID5541-r.weight-shifted.fits
mv VF-239.851+17.631-BOK-20220424-VFID3948-r-shifted.fits VF-239.851+17.630-BOK-20220424-VFID3948-r-shifted.fits
mv VF-239.851+17.631-BOK-20220424-VFID3948-r.weight-shifted.fits VF-239.851+17.630-BOK-20220424-VFID3948-r.weight-shifted.fits
mv VF-246.890+21.523-BOK-20220426-VFID3598-r-shifted.fits
mv VF-246.890+21.523-BOK-20220426-VFID3598-r-shifted.fits VF-246.890+21.523-BOK-20220426-VFID3598-r-shifted.fits
mv VF-246.890+21.522-BOK-20220426-VFID3598-r-shifted.fits VF-246.890+21.523-BOK-20220426-VFID3598-r-shifted.fits
mv VF-246.890+21.522-BOK-20220426-VFID3598-r.weight-shifted.fits VF-246.890+21.523-BOK-20220426-VFID3598-r.weight-shifted.fits
```

**WAIT**
Actually, this is not the best solution - need to update HAIMAGE in the header of the r-band image

```
sethead HAIMAGE=VF-153.443+43.506-BOK-20210416-VFID1844-Ha4.fits VF-153.443+43.506-BOK-20210416-VFID1844-r-shifted.fits
```



#### Alignment Issues
For two of the shifted images, I am getting error when running SE in two image mode: `> *Error*: Frames have different sizes`

Problematic coadds are:
```
/data-pool/Halpha/coadds/all-virgo-coadds/VF-239.851+17.630-BOK-20220424-VFID3948-r-shifted.fits
/data-pool/Halpha/coadds/all-virgo-coadds/VF-246.890+21.523-BOK-20220426-VFID3598-r-shifted.fits
```

Actually, there are 30 images that were affected.  I updated the INT shift images to explicitly specify the output size.

In /data-pool/Halpha/coadds/all-virgo-coadds:
```
python ~/github/Virgo/programs/get_coadd_names.py --bokonly
cp virgo-bok-coadds-fullpath.txt ../../halphagui-output-20240521/.
```

Then in /data-pool/Halpha/halphagui-output-20240521
```
parallel --eta python ~/github/halphagui/batch_gui.py --oneimage :::: virgo-bok-coadds-fullpath.txt
```

#### Other Issues

DONE TODO: The Bok r-band image ([coadd website](https://facultyweb.siena.edu/~rfinn/virgo/coadds/VF-235.011+12.538-BOK-20210418-VFID4796/VF-235.011+12.538-BOK-20210418-VFID4796.html)) was not properly corrected for ZP offset - need to look upstream to figure out where this failed...  BUT need to make sure that the correct image was used when creating the cutouts, so run this through the gui again.


#### Running one coadd at a time
You can then run the gui for one coadd as needed using:

```
python ~/github/halphagui/batch_gui.py --oneimage /data-pool/Halpha/coadds/all-virgo-coadds/VF-235.011+12.538-BOK-20210418-VFID4796-r.fits
```

### Searching for failed galaxies
This might not be relevant anymore b/c I added a bunch of exceptions to handle failures of individual galaxies without throwing an error for the entire image.  I could update this to look for images where ALL of the galaxies have zeros.


About 32 images failed, either b/c galfit or photutils failed.  I added exceptions to handle this, so that you can have failures for one galaxy in FOV but still get data for the remaining galaxies.

(this doesn't make sense - need to revisit this an fix the documentation below.)
```
python ~/github/havirgo/programs/get_gui_failures.txt halphagui-output-2023-Aug-24.fits
```
This will get the list of galaxies with `ELLIP_XCENTROID == 0` and create a new filelist to feed into parallel.

```
parallel --eta python ~/github/halphagui/batch_gui.py --oneimage :::: gui_failures_fullpath.txt
``` 



# Get cutouts for all galaxies

This is the step where I download the legacy, galex, and wise images for each galaxy.  I usually open another tab in the terminal where I ran the gui in batch mode.  The gui requires the halphagui venv, whereas the following code requires the virgo conda environment.  In the new tab:

```
ssh draco
conda activate virgo

```

I rewrote `generate_all_cutout_plots.py` in July 2023 to run in parallel.

First, move to the cutout directory, e.g.:
```
cd /data-pool/Halpha/halphagui-output-20230711/cutouts/
```

In the cutout directory (e.g.  on draco /data-pool/Halpha/halphagui-output-20230711/cutouts/), create a list of all the cutout directories:
```
ls -d VFID* > virgo-cutouts.txt
```
This creates a list of 859 (2024-01-04) cutout directories, which includes objects that were observed multiple times.

A few galaxies were missing from field that contains VFID1167-M109.  Reran on 2024-03-17 and total is now 862 galaxies.  


**2024-05-22 run has 868 galaxies!**

## Test one galaxy
```
python ~/github/HalphaImaging/python3/generate_all_cutout_plots.py --onegal VFID3236-NGC2592-BOK-20220425-VFID3248
```
## Run on the full sample

In cutouts subdirectory (e.g. /data-pool/Halpha/halphagui-output-20230711/cutouts/), run
```
parallel --eta python ~/github/HalphaImaging/python3/generate_all_cutout_plots.py --onegal :::: virgo-cutouts.txt
```

This is pretty slow, so I rewrote on 2023-07-11 to use parallel.  Forgot to include `--eta` the first time, but I started the job at 14:05.  Finished at 14:16, so that's pretty cool!  Not sure how many actually worked...

### getting some errors 
* http errors

* Also got
```
libGL error: MESA-LOADER: failed to open swrast
```
but I think you can ignore this.

* The program pops up plot windows, and that's pretty annoying because it keeps stealing the focus.  So there is nothing you can do but take a break and let it run.  On that note, I'm going for a swim!

* Getting loads of errors on galex - maybe this is for galaxies which are outside the galex footprint.  I should catch that in a cleaner way if that is in fact what is happening.

# Gather results from the gui

The gui generates one output file for coadded image.  The output file includes the username of the person who generated, plus the date on which the file was made.  For example:

```
VF-182.849+42.808-BOK-20210414-VFID1901-data-rfinn-2023-Jul-12.fits
```

For some reason, one image is wacky (`VF-171.935+25.655-INT-20190207-p078`), and the resulting file contains like 6000 galaxies, instead of just the galaxies on the FOV.  This file is much bigger than the others:
```
-rw-rw-r-- 1 rfinn rfinn 105K Jul 12 21:18 VF-138.187+31.799-INT-20190209-lmp020-data-rfinn-2023-Jul-12.fits
-rw-rw-r-- 1 rfinn rfinn 105K Jul 12 21:18 VF-122.386+22.680-INT-20190207-lmp001-data-rfinn-2023-Jul-12.fits
-rw-rw-r-- 1 rfinn rfinn  11M Jul 12 21:18 VF-171.935+25.655-INT-20190207-p078-data-rfinn-2023-Jul-12.fits
-rw-rw-r-- 1 rfinn rfinn 102K Jul 12 21:18 VF-150.623+24.661-HDI-20200227-p006-data-rfinn-2023-Jul-12.fits
-rw-rw-r-- 1 rfinn rfinn 102K Jul 12 21:18 VF-149.471+32.364-INT-20190211-p045-data-rfinn-2023-Jul-12.fits

```
Move this to the inactive directory before stacking the tables.  NOTE: looked at the coadd in more detail, and the one galaxy in the FOV has a filter correction of over a factor of 8.  This galaxy was observed at the BOK, so I am moving this image to `/data-pool/Halpha/coadds/all-virgo-coadds/inactive`.

```
mv VF-171.935+25.655-INT-20190207-p078* inactive/.
```


I wrote a program to stack all of the output tables into one table.  Run this from the output directory, such as 

```
/data-pool/Halpha/halphagui-output-20230712
```

To run the program, type:
```
python ~/github/Virgo/programs/stack-gui-halpha-tables.py
```
The output is
```
(venv) rfinn@draco:/data-pool/Halpha/halphagui-output-20230712$ python ~/github/Virgo/programs/stack-gui-halpha-tables.py
Found 224 files to stack

getting total number of lines
nlines = 876
filling in output table
writing output table
```

Rerunning again on March 22, 2024 and get the following output:
```
(virgo) rfinn@draco:/data-pool/Halpha/halphagui-output-20240104$ python ~/github/Virgo/programs/stack-gui-halpha-tables.py 
Found 226 files to stack

getting total number of lines
nlines = 873
filling in output table
writing output table

```
This creates
```python
outtab_name = 'halphagui-output-combined-{}.fits'.format(str_date_today)
```

### Output from 2024-05-22

Running and get
```
Found 225 files to stack

getting total number of lines
nlines = 869
filling in output table
writing output table
```

### Transferring to Laptop
From laptop:
```
cd ~/research/Virgo/halpha-tables/
scp draco:/data-pool/Halpha/halphagui-output-20230712/halphagui-output* .
```
#### QC Checks
I opened the 2022-05-24 file in topcat and sorted by `GAL_RA`.  A total of 28 galaxies have `ELLIP_RA == 0`, and these come from several different coadds. However, a large number come from `VF-208.704+40.670-BOK-20210417-VFID2068` so going to run that one again.

```
python ~/github/halphagui/batch_gui.py --oneimage /data-pool/Halpha/coadds/all-virgo-coadds/VF-208.704+40.670-BOK-20210417-VFID2068-r-shifted.fits
```
### Incorporate into v2 catalogs
To incorporate the halpha info into the v2 tables, I need to update the filename in `write_subtables_v2.py` and then rerun that:

```python
# rebuilding catalogs
%run ~/github/Virgo/programs/write_subtables_v2.py --version v2 --north
c.runall()
```

Or run from the command line as:
```python
# rebuilding catalogs
python ~/github/Virgo/programs/write_subtables_v2.py --version v2 --north
```

The normal output regarding the `get_halpha` function looks like this:
```
######################
Running get_halpha
######################

number of duplicates =  164
Halpha sources that are listed multiple times in the halpha file:
	1 observation :  525
	2 observations:  141
	3 observations:  23
number of columns after removing cols =  228
number of Halpha matches =  689
calculating snr
setting HAflag
writing hafile
finished writing hafile
```

Finally, upload the new halpha file `vf_v2_halpha.fits` to the google drive folder.  And then rsync the tables to draco:

```
cd ~/research/Virgo/tables-north/v2/
rsync -avz * draco:research/Virgo/tables-north/v2/.
```

# Run color-based continuum subtraction

See instructions [here](https://github.com/rfinn/havirgo/wiki/01-%E2%80%90-Workflow) for reprojecting legacy g and r images to halpha, and then creating continuum subtraction

# Build webpage for cutouts
In order for the webpage to have the right images in the **Next** and **Previous** links, all of the cutouts need to be in the same directory.  This is the case for /data-pool/Halpha/halphagui-output-20230711/cutouts/

I rewrote `build_web_cutouts2.py` so that I can run this is parallel.

Then move to the cutout directory to build the webpages:
```
cd /data-pool/Halpha/halphagui-output-20230711/cutouts/
```

As of now, you will need to edit build_web_cutouts2.py to point to the correct file with the combined halpha results, like `halphagui-output-combined-2024-Jan-04.fits`.  TODO - find the latest output file in an automated way, or call the program to stack the files and then look for the latest one.

### Test one

```
python ~/github/havirgo/python/build_web_cutouts2.py --oneimage VFID3236-NGC2592-BOK-20220425-VFID3248
```

### Run the full sample

and run the code to build the webpage for each cutout:
```
parallel --eta python ~/github/havirgo/python/build_web_cutouts2.py --oneimage :::: virgo-cutouts.txt
```

This one goes pretty fast.  According to the ETA line of the parallel command:
```
ETA: 0s Left: 0 AVG: 0.19s  local:0/718/100%/0.2s 
```
So the correct math is
```
718*.2/60 = 2.39 min
```
Not too bad!

The second time through I got a little longer time:
```
ETA: 0s Left: 0 AVG: 0.28s  local:0/718/100%/0.3s 
```
NOTE: a lot of the legacy images did not transfer the first time, or the second or third time, for that matter.  I don't know if this is because I am querying the website too many times.  Would be good to figure out a solution for this...

### To Fill In Galaxies with Missing Legacy Images

For some reason, getting the legacy images fails a lot!  I think it is because I am querying too quickly and exceeded some kind of request rate threshold that is in place.  TODO: revisit email thread about this, and maybe add a delay before each query.  (BTW, I LOVE draco!)

Move to cutouts directory, e.g.:

```
cd /data-pool/Halpha/halphagui-output-20230818/cutouts
```
Then run the following:
```
python ~/github/havirgo/python/runone_cutout_web.py VFID0474-WISEAJ114424.53+605302.6-BOK-20210417-VFID0520
```

# Build index page for cutouts

Move to the html director (`/data-pool/Halpha/html_dev/cutouts`):
```
cd /data-pool/Halpha/html-dev/cutouts/
```

Then run
```
python ~/github/havirgo/python/build_cutout_index.py
```

# Sync webpages to live website
When finished, I move the html files from draco to facultyweb.siena.edu.
```
cd ..
```

```
rsync -avz cutouts fitsxfr.siena.edu:/var/www/html/fits/virgo/.

```