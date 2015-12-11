## Synopsis

    dwibiascorrect [ options ] input output

- *input*: The input image series to be corrected
- *output*: The output corrected image series

## Description

Perform B1 field inhomogeneity correction for a DWI volume series

#### Standard options

+ **[ -h --help ]**<br>show this help message and exit

+ **-continue <TempDir> <LastFile>**<br>Continue the script from a previous execution; must provide the temporary directory path, and the name of the last successfully-generated file

+ **-nocleanup**<br>Do not delete temporary directory at script completion

+ **-nthreads number**<br>Use this number of threads in MRtrix multi-threaded applications (0 disables multi-threading)

+ **-tempdir /path/to/tmp/**<br>Manually specify the path in which to generate the temporary directory

+ **-quiet**<br>Suppress all console output during script execution

+ **-verbose**<br>Display additional information for every command invoked

#### References

fast: Zhang, Y.; Brady, M. & Smith, S. Segmentation of brain MR images through a hidden Markov random field model and the expectation-maximization algorithm. IEEE Transactions on Medical Imaging, 2001, 20, 45-57

FSL: Smith, S. M.; Jenkinson, M.; Woolrich, M. W.; Beckmann, C. F.; Behrens, T. E.; Johansen-Berg, H.; Bannister, P. R.; De Luca, M.; Drobnjak, I.; Flitney, D. E.; Niazy, R. K.; Saunders, J.; Vickers, J.; Zhang, Y.; De Stefano, N.; Brady, J. M. & Matthews, P. M. Advances in functional and structural MR image analysis and implementation as FSL. NeuroImage, 2004, 23, S208-S219


---

**Author:** Robert E. Smith (robert.smith@florey.edu.au)

**Copyright:** Copyright (C) 2008 Brain Research Institute, Melbourne, Australia. This is free software; see the source for copying conditions. There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
