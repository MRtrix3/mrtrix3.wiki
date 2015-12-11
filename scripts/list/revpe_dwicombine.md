## Synopsis

    revpe_dwicombine [ options ] pe_axis series1 series2 output

- *pe_axis*: The phase encode direction / axis; can be an axis number (0, 1 or 2) or a code (e.g. AP, LR, IS)
- *series1*: The first input image series
- *series2*: The second input image series
- *output*: The output image series

## Description

Perform EPI distortion & recombination of a pair of image volumes, where the diffusion gradient table is identical between the two series, but the phase-encode direction is reversed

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

Skare2010: Skare, S. & Bammer, R. Jacobian weighting of distortion corrected EPI data. Proceedings of the International Society for Magnetic Resonance in Medicine, 2010, 5063


---

**Author:** Robert E. Smith (robert.smith@florey.edu.au)

**Copyright:** Copyright (C) 2008 Brain Research Institute, Melbourne, Australia. This is free software; see the source for copying conditions. There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
