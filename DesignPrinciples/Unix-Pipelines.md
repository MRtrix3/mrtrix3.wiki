## Unix pipelines

The output of one program can be fed straight through to the input of another
program via pipes in a single command. The appropriate syntax is illustrated in
this example:

```ShellSession
$ dwi2tensor /data/DICOM_folder/ - | tensor2metric - -vector ev.mif
dwi2tensor: [done] scanning DICOM folder "/data/DICOM_folder/"
dwi2tensor: [100%] reading DICOM series "ep2d_diff"...
dwi2tensor: [100%] reformatting DICOM mosaic images...
dwi2tensor: [100%] loading data for image "ACME (hm) [MR] ep2d_diff"...
dwi2tensor: [100%] estimating tensor components...
tensor2metric: [100%] computing tensor metrics...
```

This command will execute the following actions:

- [[dwi2tensor]] will load the input diffusion-weighted data in DICOM format
  from the folder `/data/DICOM_folder/` and compute the corresponding tensor
components. The resulting data set is then fed into the pipe.

- [[tensor2metric]] will access the data set from the pipe, generate an
  eigenvector map and store the resulting data set as `ev.mif`. 

The two stages of the pipeline are separated by the `|` symbol, which indicates
to the system that the output of the first command is to be used as input for
the next command. The image that is to be fed to or from the pipeline is
specified for each program using a single dash '-' where the image would
normally be specified as an argument.

For this to work properly, it is important to know which arguments each program
will interpret as input images, and which as output images. For example, this
command will fail:

```ShellSession
dwi2tensor - /data/DICOM_folder/ | tensor2metric - ev.mif
```

In this example, [[dwi2tensor]] will hang waiting for input data (its first
argument should be the input DWI data set). This will also cause tensor2metric
to hang while it waits for [[dwi2tensor]] to provide some input.

##### Advanced pipeline usage

Such pipelines are not limited to two programs. Complex operations can be
performed in one line using this technique. Here is a longer example:

```ShellSession
$ dwi2tensor /data/DICOM_folder/ - | tensor2metric - -vector - | mrcalc -
mask.nii -mult - | mrview -
dwi2tensor: [done] scanning DICOM folder "/data/DICOM_folder/"
dwi2tensor: [100%] reading DICOM series "ep2d_diff"...
dwi2tensor: [100%] reformatting DICOM mosaic images...
dwi2tensor: [100%] loading data for image "ACME (hm) [MR] ep2d_diff"...
dwi2tensor: [100%] estimating tensor components...
tensor2metric: [100%] computing tensor metrics...
mrcalc: [100%] computing: (./mrtrix-tmp-VihKrg.mif * mask.nii) ...
```

This command will execute the following actions:

- [[dwi2tensor]] will load the input diffusion-weighted data in DICOM format
  from the folder /data/DICOM_folder/ and compute the corresponding tensor
components. The resulting data set is then fed into the pipe.

- [[tensor2metric]] will access the tensor data set from the pipe, generate an
  eigenvector map and feed the resulting data into the next stage of the
pipeline.

- [[mrcalc]] will access the eigenvector data set from the pipe, multiply it by
  the image mask.nii, and feed the resulting data into the next stage of the
pipeline.

- [[mrview]] will access the masked eigenvector data set from the pipe and
  display the resulting image.



##### How is it implemented?

The procedure used in MRtrix to feed data sets down a pipeline is somewhat
different from the more traditional use of pipes. Given the large amounts of
data typically contained in a data set, the 'standard' practice of feeding the
entire data set through the pipe would be prohibitively inefficient. MRtrix
applications access the data via memory-mapping (when this is possible), and do
not need to explicitly copy the data into their own memory space. When using
pipes, MRtrix applications will simply generate a temporary file and feed its
filename through to the next stage once their processing is done. The next
program in the pipeline will then simply read this filename and access the
corresponding file. The latter program is then responsible for deleting the
temporary file once its processing is done.

This implies that any errors during processing may result in undeleted
temporary files. By default, these will be created within the current directory
with a filename of the form mrtrix-tmp-XXXXXX.xyz (note this can be changed by
specifying a custom `TmpFilePrefix` in the [[MRtrix configuration file]]). If a
piped command has failed, and no other MRtrix programs are currently running,
these can be safely deleted.


