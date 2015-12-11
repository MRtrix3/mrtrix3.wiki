## Synopsis

    revpe_distcorr [ options ] pe_axis image1of2 image2of2 series output

- *pe_axis*: The phase encode direction / axis; can be an axis number (0, 1 or 2) or a code (e.g. AP, LR, IS)
- *image1of2*: The first image of the reversed-PE image pair
- *image2of2*: The second image of the reversed-PE image pair
- *series*: The image series to be corrected; note that the phase-encode direction of this series should be identical to the FIRST image of the reversed-PE pair
- *output*: The output corrected image series

## Description

Perform EPI distortion correction of a volume series using a reversed phase-encode image pair to estimate the inhomogeneity field

#### Standard options

+ **[ -h --help ]**<br>show this help message and exit

+ **-continue <TempDir> <LastFile>**<br>Continue the script from a previous execution; must provide the temporary directory path, and the name of the last successfully-generated file

+ **-nocleanup**<br>Do not delete temporary directory at script completion

+ **-nthreads number**<br>Use this number of threads in MRtrix multi-threaded applications (0 disables multi-threading)

+ **-tempdir /path/to/tmp/**<br>Manually specify the path in which to generate the temporary directory

+ **-quiet**<br>Suppress all console output during script execution

+ **-verbose**<br>Display additional information for every command invoked

#### References

eddy/topup: Andersson, J. L. & Sotiropoulos, S. N. An integrated approach to correction for off-resonance effects and subject movement in diffusion MR imaging. NeuroImage, doi:10.1016/j.neuroimage.2015.10.019

FSL: Smith, S. M.; Jenkinson, M.; Woolrich, M. W.; Beckmann, C. F.; Behrens, T. E.; Johansen-Berg, H.; Bannister, P. R.; De Luca, M.; Drobnjak, I.; Flitney, D. E.; Niazy, R. K.; Saunders, J.; Vickers, J.; Zhang, Y.; De Stefano, N.; Brady, J. M. & Matthews, P. M. Advances in functional and structural MR image analysis and implementation as FSL. NeuroImage, 2004, 23, S208-S219


---

**Author:** Robert E. Smith (robert.smith@florey.edu.au)

**Copyright:** Copyright (C) 2008 Brain Research Institute, Melbourne, Australia. This is free software; see the source for copying conditions. There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
