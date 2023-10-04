# Required Catalogs

If you are running the halphgui in actual gui mode, you will need to have some source catalogs.

If we are just using some of the functions within halphagui, like photwrapper.py or maskwrapper.py, then you don't need these catalogs.


halpagui currently relies on
* NASA-Sloan Atlas
* Arecibo Galaxy Catalog

OR
* Virgo Filament catalog



# Python Installation



## Using a Virtual Environment (conda instructions below)
These instructions are based on [these tutorials from software carpentry](https://carpentries-incubator.github.io/python-intermediate-development/12-virtual-environments/index.html) 

### Create a Virtual Environment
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
## Creating a conda environment

Create a conda environment called halphagui (or whatever you want to name it):
```
conda create -n halphagui python=3.9
```

Then activate your new environment:
```
conda activate halphagui
```

And install the python requirements:

```
pip3 install -r requirements.txt
```

# Additional Required Software (non-python)
* galfit - https://users.obs.carnegiescience.edu/peng/work/galfit/galfit.html
* source extractor (packages available for linux machines, and for mac through macports)


### source extractor installation

```
conda install -c conda-forge astromatic-source-extractor 
```

### Scamp ##
- anaconda3 libraries were not found by scamp.
- made a symbolic link
  - sudo ln -s /usr/local/anaconda3/pkgs/openssl-1.0.2p-h14c3975_0/lib/libssl.so.1.0.0 /usr/lib/libssl.so.1.0.0
  - sudo ln -s /usr/local/anaconda3/pkgs/openssl-1.0.2p-h14c3975_0/lib/libcrypto.so.1.0.0 /usr/lib/libcrypto.so.1.0.0


### SWARP ##
On a mac, you can install swarp using macports (https://www.macports.org/).

In your terminal, type:
```
port install swarp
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


