## Required Catalogs
halpagui currently relies on
* NASA-Sloan Atlas
* Arecibo Galaxy Catalog

OR
* Virgo Filament catalog


## Required Software
* galfit - https://users.obs.carnegiescience.edu/peng/work/galfit/galfit.html
* source extractor (packages available for linux machines, and for mac through macports)


### source extractor installation

```
conda install -c conda-forge astromatic-source-extractor 
```

## Installation

These instructions are based on [these tutorials from software carpentry](https://carpentries-incubator.github.io/python-intermediate-development/12-virtual-environments/index.html) 

### create a virtual environment
```
cd github/halphagui
python3 -m venv venv
```
then activate environment
```
source venv/bin/activate
```

### Install required modules 
Install python requirements

```
pip3 install -r requirements.txt
```

## To install packages individually (not recommended)
### photutils
I ran into errors when installing with pip, so instead I did:
```
conda install photutils -c astropy
```
And was able to successfully run these tests: 

```
>>> import photutils
>>> photutils.test()
```
For more details, see https://photutils.readthedocs.io/en/stable/install.html

### statmorph installation

```
conda install -c conda-forge statmorph
```
### Ginga installation

see here https://ginga.readthedocs.io/en/stable/install.html
  * I installed on my debian system using 
```
conda install ginga -c conda-forge

```

### Update pyqt to latest version

``` 
sudo /usr/local/anaconda3/bin/pip install pyqt5
```

or if anaconda is installed in your home directory

``` 
pip install pyqt5
```

then explicitly tell ginga to use pyqt5
```
export QT_API=pyqt5
```

### Test ginga

```
ginga
```

  * on my linux machine, I get the following error, but ginga still runs:

```
libGL error: unable to load driver: swrast_dri.so
libGL error: failed to load driver: swrast
```

To identify where this file is

```
rfinn@localhost:~/github$ apt-file search swrast_dri.so
libgl1-mesa-dri: /usr/lib/x86_64-linux-gnu/dri/kms_swrast_dri.so
libgl1-mesa-dri: /usr/lib/x86_64-linux-gnu/dri/swrast_dri.so
```
These are installed on  my machine, but maybe it's in the wrong place?:

```
rfinn@localhost:~/github$ sudo aptitude search libgl1-mesa-dri
[sudo] password for rfinn: 
i A libgl1-mesa-dri                                                                - free implementation of the OpenGL API -- DRI modules    
```
Will look into this more later.  It doesn't seem to prevent the halphagui from running.

**SOLUTION**
- start python
- generate a plot with matplotlib
- show plot

then magically, ginga started to work!!!

## Scamp ##
- anaconda3 libraries were not found by scamp.
- made a symbolic link
  - sudo ln -s /usr/local/anaconda3/pkgs/openssl-1.0.2p-h14c3975_0/lib/libssl.so.1.0.0 /usr/lib/libssl.so.1.0.0
  - sudo ln -s /usr/local/anaconda3/pkgs/openssl-1.0.2p-h14c3975_0/lib/libcrypto.so.1.0.0 /usr/lib/libcrypto.so.1.0.0


## Older notes - skip these

To get more details on the error message, I typed
```
export QT_DEBUG_PLUGINS=1
```

here is another test:
```
rfinn@localhost:~/github$ LIBGL_DEBUG=verbose glxinfo|grep renderer
libGL: OpenDriver: trying /usr/lib/x86_64-linux-gnu/dri/tls/swrast_dri.so
libGL: OpenDriver: trying /usr/lib/x86_64-linux-gnu/dri/swrast_dri.so
libGL: Can't open configuration file /home/rfinn/.drirc: No such file or directory.
libGL: Can't open configuration file /home/rfinn/.drirc: No such file or directory.
libGL error: No matching fbConfigs or visuals found
libGL error: failed to load driver: swrast
X Error of failed request:  GLXBadContext
  Major opcode of failed request:  149 (GLX)
  Minor opcode of failed request:  6 (X_GLXIsDirect)
  Serial number of failed request:  23
  Current serial number in output stream:  22
rfinn@localhost:~/github$ locate swrast_dri.so
/usr/lib/x86_64-linux-gnu/dri/kms_swrast_dri.so
/usr/lib/x86_64-linux-gnu/dri/swrast_dri.so
```
