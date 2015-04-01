## Synopsis

    mesh2pve [ options ]  source template output

- *source*: the mesh file (currently only .vtk files are supported)
- *template*: the template image
- *output*: the output image

## Description

convert a mesh surface to a partial volume estimation image.


## Options

+ **-first source_image**<br>indicates that the mesh file is provided by FSL FIRST, so the vertex locations need to be transformed accordingly (must provide the input image to FIRST)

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

Smith, R. E.; Tournier, J.-D.; Calamante, F. & Connelly, A. Anatomically-constrained tractography: Improved diffusion MRI streamlines tractography through effective use of anatomical information. NeuroImage, 2012, 62, 1924-1938

---

MRtrix 0.3.12-304-g9979917d, built Apr  1 2015



**Author:** Robert E. Smith (r.smith@brain.org.au)

**Copyright:** Copyright (C) 2008 Brain Research Institute, Melbourne, Australia.
This is free software; see the source for copying conditions.
There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

