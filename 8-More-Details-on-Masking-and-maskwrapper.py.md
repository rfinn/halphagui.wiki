## Running the program
maskwrapper.py can be run as a standalone program, rather than as part of the gui.

```
usage: maskwrapper.py [-h] [--image IMAGE] [--haimage HAIMAGE]
                      [--sepath SEPATH] [--config CONFIG] [--auto]

Run gui for making an mask

optional arguments:
  -h, --help         show this help message and exit
  --image IMAGE      r-band image
  --haimage HAIMAGE  this is typically the continuum-subtracted Halpha image.
                     If no image is provided, the middle panel is left blank.
  --sepath SEPATH    path to source extractor config files (e.g.
                     ~/github/HalphaImaging/astromatic/ - this is default if
                     no path is given.)
  --config CONFIG    source extractor config file. default is
                     default.sex.HDI.mask
  --auto             set this to run the masking software automatically. the
                     default is false, meaning that the gui window will open
                     for interactive use.

```

To start the program:
```
python ~/github/halphagui/maskwrapper.py --image VFID2762-NGC3788-v19p088-R.fits --haimage VFID2762-NGC3788-v19p088-CS.fits
```
If you are running on one image only, you can give the same image name for the --image and --haimage fields.


The following screen should appear:

![maskwrapper window](https://github.com/rfinn/halphagui/blob/master/for_wiki/maskwrapper1.png)


## Help menu

To access the help menu, click the help button or type 'h'.  The following text will print out in the terminal window.

```
Click on mask or r/ha image, then enter:
 	 r = remove object in mask at the cursor position;
 	 c = add CIRCULAR mask at cursor position;
 	 b = add BOX mask at cursor position;
 	 g = grow the size of the current masks;
 	 o = if target is off center (and program is removing the wrong object);
 	 h = print this menu; 
 	 w = write the mask image;

Display shortcuts (click on image to adjust):
 	 scroll  = zoom
 	 `       = zoom to fit
 	 space+s = enable contrast adjustment, click+drag, scroll wheel
 	 space   = exit contrast adjustment
 	 a       = automatically set contrast

Click Red X to close window

```

## Adjusting the Display Contrast

you adjust the contrast by clicking on the image, then type space+s.  you can then adjust the max/min by scrolling around, and the mouse wheel will adjust the contrast.  type s again to exit contrast adjustment.

if you type a after clicking in the image window, you can reset the auto display parameters.

![adjusting contrast](https://github.com/rfinn/halphagui/blob/master/for_wiki/maskwrapper2.png)

## Adjusting the Size of the Masked Regions

there is a menu box to enter box size for when you add a mask.  this also adjusts the radius of the circle.  The default size is 7.  This is the length/width of the box, and the radius of the circle.

# Masking Out GAIA Stars

Stars can be automatically masked out using a <a href="https://www.legacysurvey.org/dr9/external/#external-catalogs-used-for-masking">catalog of stars</a> provided by the <a href="https://www.legacysurvey.org/>Legacy Survey</a>.

