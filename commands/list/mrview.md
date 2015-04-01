## Synopsis

    mrview [ options ] [ image ... ]

- *image*: an image to be loaded.

## Description

the MRtrix image viewer.

Basic scripting can be performed at startup, using the -run or -batch options. Each command consists of a single line of text, with the first word interpreted as the command. Valid commands are:

view.mode index<br>  Switch to view mode specified by the integer index. as per the view menu.

view.size width,height<br>  Set the size of the view area, in pixel units.

view.reset<br>  Reset the view according to current image. This resets the FOV, projection, and focus.

view.fov num<br>  Set the field of view, in mm.

view.focus x,y,z<br>  Set the position of the crosshairs in scanner coordinates, with the new position supplied as a comma-separated list of floating-point values. 

view.voxel x,y,z<br>  Set the position of the crosshairs in voxel coordinates, relative the image currently displayed. The new position should be supplied as a comma-separated list of floating-point values. 

view.fov num<br>  Set the field of view, in mm.

view.plane num<br>  Set the viewing plane, according to the mappping 0: sagittal; 1: coronal; 2: axial.

view.lock<br>  Set whether view is locked to image axes (0: no, 1: yes).

image.select index<br>  Switch to image number specified, with reference to the list of currently loaded images.

image.load path<br>  Load image specified and make it current.

image.reset<br>  Reset the image scaling.

image.colourmap index<br>  Switch the image colourmap to that specified, as per the colourmap menu.

image.range min max<br>  Set the image intensity range to that specified

tool.open index<br>  Start the tool specified, indexed as per the tool menu

window.position x,y<br>  Set the position of the main window, in pixel units.

window.fullscreen<br>  Show fullscreen or windowed (0: windowed, 1: fullscreen).

exit<br>  quit MRView.

overlay.load path<br>  Loads the specified image on the overlay tool.

overlay.opacity value<br>  Sets the overlay opacity to floating value [0-1].

overlay.colourmap index<br>  Sets the colourmap of the overlay as indexed in the colourmap dropdown menu.

tractography.load path<br>  Load the specified tracks file into the tractography tool

capture.folder path<br>  Set the output folder for the screen capture tool

capture.prefix path<br>  Set the output file prefix for the screen capture tool

capture.grab<br>  Start the screen capture process

fixel.load path<br>  Load the specified MRtrix sparse image file (.msf) into the fixel tool


## Options

+ **-run command**<br>run command specified in string at start time

+ **-batch file**<br>run commands in batch script at start time

#### Standard options

+ **-info**<br>display information messages.

+ **-quiet**<br>do not display information messages or progress status.

+ **-debug**<br>display debugging messages.

+ **-force**<br>force overwrite of output files.

+ **-nthreads number**<br>use this number of threads in multi-threaded applications

+ **-failonwarn**<br>terminate program if a warning is produced

+ **-help**<br>display this information page and exit.

+ **-version**<br>display version information and exit.

#### References

Tournier, J.-D.; Calamante, F. & Connelly, A. MRtrix: Diffusion tractography in crossing fiber regions. Int. J. Imaging Syst. Technol., 2012, 22, 53-66

---

MRtrix 0.3.12-304-g9979917d, built Apr  1 2015



**Author:** J-Donald Tournier (d.tournier@brain.org.au) & Dave Raffelt (d.raffelt@brain.org.au)

**Copyright:** Copyright (C) 2008 Brain Research Institute, Melbourne, Australia.
This is free software; see the source for copying conditions.
There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

