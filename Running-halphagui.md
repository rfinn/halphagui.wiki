


# Starting with Union coadds

If you are starting with coadds from Becky, there are a few things we need to do to the images before starting the gui.
* calibrate zeropoint
* normalize images by exposure time - code expects images in units of ADU/s

# Starting the gui
more to come

video of session start to finish

# Uncataloged Objects!

- We see some galaxies with H-alpha emission that are not in the AGC or NSA catalogs.
We want to keep track of these. 

- The goal would be to add them to AGC and then redo analysis for field with these included.  

- After you have selected the galaxies in the field of view, you should scan the H-alpha image for any additional extended or point sources that show narrow-band emission.

- To add an uncataloged object, move the mouse over the object in the coadd window.  
  - press 'u' 
- This will create a table with id, x, y, ra, dec.  A fits version of the table gets written every time a new object is added.  The file - halpha-uco.... .fits - is stored in the current directory