## Synopsis

    connectome2tck [ options ]  tracks_in assignments_in prefix_out

- *tracks_in*: the input track file
- *assignments_in*: text file containing the node assignments for each streamline
- *prefix_out*: the output file / prefix

## Description

extract streamlines from a tractogram based on their assignment to parcellated nodes


## Options

#### Options for determining the content / format of output files

+ **-nodes list**<br>only select tracks that involve a set of nodes of interest

+ **-exclusive**<br>only select tracks that exclusively connect nodes from within the list of nodes of interest

+ **-files option**<br>select how the resulting streamlines will be grouped in output files. Options are: per_edge, per_node, single (default: per_edge)

+ **-exemplars image**<br>generate a mean connection exemplar per edge, rather than keeping all streamlines (the parcellation node image must be provided in order to constrain the exemplar endpoints)

+ **-keep_unassigned**<br>by default, the program discards those streamlines that are not successfully assigned to a node. Set this option to generate corresponding outputs containing these streamlines (labelled as node index 0)

#### Options for importing / exporting streamline weights

+ **-tck_weights_in path**<br>specify a text scalar file containing the streamline weights

+ **-prefix_tck_weights_out prefix**<br>provide a prefix for outputting a text file corresponding to each output file, each containing only the streamline weights relevant for that track file

#### Standard options

+ **-info**<br>display information messages.

+ **-quiet**<br>do not display information messages or progress status.

+ **-debug**<br>display debugging messages.

+ **-force**<br>force overwrite of output files.

+ **-nthreads number**<br>use this number of threads in multi-threaded applications

+ **-failonwarn**<br>terminate program if a warning is produced

+ **-help**<br>display this information page and exit.

+ **-version**<br>display version information and exit.

---

MRtrix 0.3.12-1056-g72603c8e, built Dec 11 2015



**Author:** Robert E. Smith (r.smith@brain.org.au)

**Copyright:** Copyright (C) 2008 Brain Research Institute, Melbourne, Australia.
This is free software; see the source for copying conditions.
There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

