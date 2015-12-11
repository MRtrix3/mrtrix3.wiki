## Synopsis

    act_anat_prepare_freesurfer [ options ] input output

- *input*: The input image series; this should be one of the 'aseg' images provided by FreeSurfer
- *output*: The output 5TT image

## Description

Generate a 5TT image suitable for ACT from a FreeSurfer segmentation

#### Standard options

+ **[ -h --help ]**<br>show this help message and exit

+ **-continue <TempDir> <LastFile>**<br>Continue the script from a previous execution; must provide the temporary directory path, and the name of the last successfully-generated file

+ **-nocleanup**<br>Do not delete temporary directory at script completion

+ **-nthreads number**<br>Use this number of threads in MRtrix multi-threaded applications (0 disables multi-threading)

+ **-tempdir /path/to/tmp/**<br>Manually specify the path in which to generate the temporary directory

+ **-quiet**<br>Suppress all console output during script execution

+ **-verbose**<br>Display additional information for every command invoked

#### References

ACT: Smith, R. E.; Tournier, J.-D.; Calamante, F. & Connelly, A. Anatomically-constrained tractography: Improved diffusion MRI streamlines tractography through effective use of anatomical information. NeuroImage, 2012, 62, 1924-1938


---

**Author:** Robert E. Smith (robert.smith@florey.edu.au)

**Copyright:** Copyright (C) 2008 Brain Research Institute, Melbourne, Australia. This is free software; see the source for copying conditions. There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
