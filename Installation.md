

## Required Python Modules
* numpy
* matplotlib
* astropy 
* photutils
* scipy
* pyqt5
* datetime
* ginga

### photutils
I ran into errors when installing with pip, so instead I did:
```
conda install photutils -c astropy
```
And ran tests:

```
>>> import photutils
>>> photutils.test()
```
For more details, see https://photutils.readthedocs.io/en/stable/install.html
### Ginga installation

see here https://ginga.readthedocs.io/en/stable/install.html
  * I installed on my debian system using 
```
conda install ginga -c conda-forge

```
  * then test that ginga runs
  * on my linux machine, got the following errorhad to run the following
```
(py36) rfinn@coma:~/github$ ginga
qt.qpa.plugin: Could not load the Qt platform plugin "xcb" in "" even though it was found.
This application failed to start because no Qt platform plugin could be initialized. Reinstalling the application may fix this problem.

Available platform plugins are: eglfs, linuxfb, minimal, minimalegl, offscreen, vnc, wayland-egl, wayland, wayland-xcomposite-egl, wayland-xcomposite-glx, webgl, xcb.

Aborted
```

To get more details on the error message, I typed
```
export QT_DEBUG_PLUGINS=1
```
and then ran ginga again.

The last paragraph of messages is:

```
Got keys from plugin meta data ("xcb")
QFactoryLoader::QFactoryLoader() checking directory path "/home/rfinn/.conda/envs/py36/bin/platforms" ...
Cannot load library /home/rfinn/.conda/envs/py36/lib/python3.6/site-packages/PyQt5/Qt/plugins/platforms/libqxcb.so: (libxkbcommon-x11.so.0: cannot open shared object file: No such file or directory)
QLibraryPrivate::loadPlugin failed on "/home/rfinn/.conda/envs/py36/lib/python3.6/site-packages/PyQt5/Qt/plugins/platforms/libqxcb.so" : "Cannot load library /home/rfinn/.conda/envs/py36/lib/python3.6/site-packages/PyQt5/Qt/plugins/platforms/libqxcb.so: (libxkbcommon-x11.so.0: cannot open shared object file: No such file or directory)"
qt.qpa.plugin: Could not load the Qt platform plugin "xcb" in "" even though it was found.
This application failed to start because no Qt platform plugin could be initialized. Reinstalling the application may fix this problem.

Available platform plugins are: eglfs, linuxfb, minimal, minimalegl, offscreen, vnc, wayland-egl, wayland, wayland-xcomposite-egl, wayland-xcomposite-glx, webgl, xcb.

```
* so I started searching for libxkbcommon-x11.so

```
aptitude search libxkbcommon
```

which returned:
```
(py36) rfinn@coma:~/github$ aptitude search libxkbcommon
p   libxkbcommon-dev                                          - library interface to the XKB compiler - development files          
p   libxkbcommon-dev:i386                                     - library interface to the XKB compiler - development files          
p   libxkbcommon-x11-0                                        - library to create keymaps with the XKB X11 protocol                
p   libxkbcommon-x11-0:i386                                   - library to create keymaps with the XKB X11 protocol                
p   libxkbcommon-x11-dev                                      - library to create keymaps with the XKB X11 protocol - development f
p   libxkbcommon-x11-dev:i386                                 - library to create keymaps with the XKB X11 protocol - development f
i A libxkbcommon0                                             - library interface to the XKB compiler - shared library             
p   libxkbcommon0:i386   
```
* I installed 

```
sudo aptitude install libxkbcommon-x11-0 
```
* still didn't fix all the errors.  Installed

```
sudo aptitude install libqt5gui5
```
* still no luck
```
sudo aptitude install libqt5designer5
```


```
export QT_API=pyqt5
```

## Required Software
* galfit
* source extractor

