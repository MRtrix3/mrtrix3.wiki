This section provides the documentation for every command included in
MRtrix3. This is the same information that is displayed by each command when
invoked without options, or with the `-help` option.
  
Use the sidebar to access the documentation for a particular command.

Users migrating from _MRtrix_ 0.2.x may find it useful to look through the [table of equivalent MRtrix3 commands](MRtrix-0.2-equivalent-commands).


## Naming conventions

To make it easier to identify the commands you need, we've put in a bit of thought into the conventions used to name each command. These are based on short mnemonics for the different types of data that a particular command might operate on or produce, and for the types of actions the command might perform (see list below). Command names are then selected in one of two ways:

- two data type mnemonics can be tacked together with a '2' to indicate some form of conversion, if the action taken as part of that conversion is obvious (e.g. [[dwi2fod]])

- otherwise, a data type mnemonic can be suffixed with an action, such as _view_, _info_, _edit_, _calc_, etc. (e.g. [[tckgen]]).


Data type | Description
--- | ---
mr | generic image
mask | binary mask image
dwi | 4D image assumed to contain DWI data and associated gradient information (either in header or through external enc or bvecs/bvals files)
sh | 4D image assumed to contain SH coefficients
amp | 4D image assumed to contain amplitudes sampled on the sphere
fod | 4D image assumed to contain SH coefficients for the fibre orientation distribution
dcm | DICOM data
tck | track file
tsf | track scalar file
peaks | 4D image assumed to contain 3xN peak vectors
fixel | sparse image assumed to contain 3xN_i fixel vectors
5tt | 4D image assumed to contain 5 x volume fractions
label | 3D integer image assumed to contain anatomical labels
warp | 4D image assumed to contain deformation field (3 volumes)
dir | a text file containing directions as [ az el ] pairs (one per line)
