## Synopsis

    tcknodeextract [ options ]  tracks_in nodes_image_in prefix_out

- *tracks_in*: the input track file
- *nodes_image_in*: the input parcellated anatomical image
- *prefix_out*: the output track file prefix

## Description

extract streamlines from a tractogram based on their connectivity to parcellated nodes.<br> 

By default, this command will create one track file for every edge in the connectome; 

see available command-line options for altering this behaviour.


## Options

+ **-nodes_between list**<br>output track files only for connections between a particular set of nodes of interest; only connections where both nodes appear in this list will be output to file

+ **-nodes_to_any list**<br>output track files only for connections involving a particular set of nodes of interest; any connections where one of the nodes appears on this list will be output to file

+ **-per_node**<br>output one track file containing the streamlines connecting each node, rather than one for each edge

+ **-keep_unassigned**<br>by default, the program discards those streamlines that are not successfully assigned to a node pair. Set this option to generate output files containing these streamlines (labelled as node index 0)

#### Structural connectome streamline assignment option

+ **-assignment_voxel_lookup**<br>use a simple voxel lookup value at each streamline endpoint

+ **-assignment_radial_search radius**<br>perform a radial search from each streamline endpoint to locate the nearest node.<br>Argument is the maximum radius in mm; if no node is found within this radius, the streamline endpoint is not assigned to any node. 

+ **-assignment_reverse_search max_dist**<br>traverse from each streamline endpoint inwards along the streamline, in search of the last node traversed by the streamline. Argument is the maximum traversal length in mm (set to 0 to allow search to continue to the streamline midpoint).

+ **-assignment_forward_search max_dist**<br>project the streamline forwards from the endpoint in search of a parcellation node voxel. Argument is the maximum traversal length in mm.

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

MRtrix 0.3.12-304-g9979917d, built Apr  1 2015



**Author:** Robert E. Smith (r.smith@brain.org.au)

**Copyright:** Copyright (C) 2008 Brain Research Institute, Melbourne, Australia.
This is free software; see the source for copying conditions.
There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

