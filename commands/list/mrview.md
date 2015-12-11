## Synopsis

    mrview [ options ] [ image ... ]

- *image*: an image to be loaded.

## Description

the MRtrix image viewer.


## Options

#### View options

+ **-mode index**<br>Switch to view mode specified by the integer index. as per the view menu.

+ **-load image**<br>Load image specified and make it current.

+ **-reset**<br>Reset the view according to current image. This resets the FOV, projection, and focus.

+ **-fov value**<br>Set the field of view, in mm.

+ **-focus x,y,z**<br>Set the position of the crosshairs in scanner coordinates, with the new position supplied as a comma-separated list of floating-point values.

+ **-voxel x,y,z**<br>Set the position of the crosshairs in voxel coordinates, relative the image currently displayed. The new position should be supplied as a comma-separated list of floating-point values.

+ **-plane index**<br>Set the viewing plane, according to the mappping 0: sagittal; 1: coronal; 2: axial.

+ **-lock yesno**<br>Set whether view is locked to image axes (0: no, 1: yes).

+ **-select_image index**<br>Switch to image number specified, with reference to the list of currently loaded images.

+ **-autoscale**<br>Reset the image scaling to automatically determined range.

+ **-colourmap index**<br>Switch the image colourmap to that specified, as per the colourmap menu.

+ **-intensity_range min,max**<br>Set the image intensity range to that specified

#### Window management options

+ **-size width,height**<br>Set the size of the view area, in pixel units.

+ **-position x,y**<br>Set the position of the main window, in pixel units.

+ **-fullscreen**<br>Start fullscreen.

+ **-exit**<br>quit MRView

#### Debugging options

+ **-fps**<br>Display frames per second, averaged over the last 10 frames. The maximum over the last 3 seconds is also displayed.

#### ROI editor tool options

+ **-roi.load image**<br>Loads the specified image on the ROI editor tool.

+ **-roi.opacity value**<br>Sets the overlay opacity to floating value [0-1].

#### Overlay tool options

+ **-overlay.load image**<br>Loads the specified image on the overlay tool.

+ **-overlay.opacity value**<br>Sets the overlay opacity to floating value [0-1].

+ **-overlay.colourmap index**<br>Sets the colourmap of the overlay as indexed in the colourmap dropdown menu.

#### Tractography tool options

+ **-tractography.load tracks**<br>Load the specified tracks file into the tractography tool.

#### ODF tool options

+ **-odf.load image**<br>Loads the specified image on the ODF tool.

#### Vector plot tool options

+ **-vector.load image**<br>Load the specified MRtrix sparse image file (.msf) into the fixel tool.

#### Connectome tool options

+ **-connectome.init image**<br>Initialise the connectome tool using a parcellation image.

+ **-connectome.load path**<br>Load a matrix file into the connectome tool.

#### Screen Capture tool options

+ **-capture.folder path**<br>Set the output folder for the screen capture tool.

+ **-capture.prefix string**<br>Set the output file prefix for the screen capture tool.

+ **-capture.grab**<br>Start the screen capture process.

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

MRtrix 0.3.12-1056-g72603c8e, built Dec 11 2015



**Author:** J-Donald Tournier (d.tournier@brain.org.au), Dave Raffelt (d.raffelt@brain.org.au) and Robert E. Smith (r.smith@brain.org.au)

**Copyright:** Copyright (C) 2008 Brain Research Institute, Melbourne, Australia.
This is free software; see the source for copying conditions.
There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

