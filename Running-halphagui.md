


# Starting with Union coadds

If you are starting with coadds from Becky, there are a few things we need to do to the images before starting the gui.
* calibrate zeropoint of R-band image

```
In [7]: %run ~/github/HalphaImaging/getzp.py --image R_final.fits --instrument h --filter R --nexptime                                                                           
nR_final.fits
saturation limit in ADU/s 222.2
----- SExtractor 2.19.5 started on 2019-09-24 at 18:09:21 with 1 thread

----- Measuring from: nR_final.fits
      "NRGb317_h01" / no ext. header / 4236x4235 / 32 bits (floats)
(M+D) Background: -0.000976788 RMS: 0.0362342  / Threshold: 0.253639   
      Objects: detected 2237     / sextracted 2176            

> All done (in 2.3 s: 1842.9 lines/s , 946.9 detections/s)
/Users/rfinn/anaconda3/lib/python3.7/site-packages/astropy/table/column.py:981: RuntimeWarning: invalid value encountered in greater
  return getattr(self.data, op)(other)
Using Aperture Magnitudes
number of points retained =  --
new ZP = 0.000, previous ZP = -23.176
number of points retained =  301
new ZP = -23.176, previous ZP = -23.154
number of points retained =  286
new ZP = -23.154, previous ZP = -23.151
number of points retained =  283
new ZP = -23.151, previous ZP = -23.149
number of points retained =  282
new ZP = -23.149, previous ZP = -23.149
working on this
WARNING: VerifyWarning: Keyword name 'LAMBDA_EFF (um)' is greater than 8 characters or contains characters not allowed by the FITS standard; a HIERARCH card will be created. [astropy.io.fits.card]
ZP = 23.149 +/- 0.002

In [8]: show()                                                                                                                                                                   



```

This pop up two figures like these:

![figure 1 from getzp.py](https://github.com/rfinn/halphagui/blob/master/for_wiki/getzp-fig1.png)

![figure 2 from getzp.py](https://github.com/rfinn/halphagui/blob/master/for_wiki/getzp-fig2.png)

* calibrate ZP for Halpha image (not continuum subtracted)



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