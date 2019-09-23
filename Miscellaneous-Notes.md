## Other software ##
* Source Extractor

My goal is to create a gui interface that will handle the analysis process from making cutouts through surface photometry and radial profiles.  I haven't made a gui before, so this is going to be a learning experience.

My thought is to use qt designer to make the layout, and then to use ginga to handle the image display.  Sounds easy enough, right?  So far, not so much.  Here are some questions I have.


# Notes #

* For getting parameters that drawing objects take:
  * /Users/rfinn/anaconda3/lib/python3.7/site-packages/ginga/canvas/types/basic.py
 

* ellipse fitting - I used these examples to develop fit_ellipse routine 
  * https://photutils.readthedocs.io/en/stable/isophote.html
  * https://github.com/astropy/photutils-datasets/blob/master/notebooks/isophote/isophote_example4.ipynb
 
## some issues I ran into setting up ginga

when installing ginga using pip (anaconda 3.7), the util module is out of date.

* I downloaded the ginga source code from github, and then ran setup.py
* I then copied the util directory to my anaconda installation of ginga
  * cp -r ~/github/ginga/ginga/util ~/anaconda3/lib/python3.7/site-packages/ginga/.
* it's probably better to copy the entire package, but this is what I did for starters.

## some issue with getting qt to run

at first, I wasn't able to run any of the ginga examples, and this was because I hadn't defined an environment variable correctly.  Sorry - I can't remember the details now, but the instructions set to set the environment variable to qt, but it actually needed to be qt5.  

