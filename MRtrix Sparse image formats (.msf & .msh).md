These new image formats are designed for applications where the number of discrete elements within a voxel may vary between voxels. The most likely use case here is where each voxel contains some number of discrete fibre populations ('fixels'), and some information associated with each of these elements must be stored. Since only as many elements are as required for any particular voxel are actually stored, rather than having to store the maximum possible number for all voxels and padding with empty data, the format is referred to as 'sparse'.

Much like the standard MRtrix image formats (.mif and .mih), there are two different image file extensions available. One (.msh) separates the image header information and raw data into separate files, while the other (.msf) encodes all information relevant to the image into a single file.

However unlike these established formats, sparse images contain _two_ separate raw data fields. The first of these behaves identically to standard images: a single intensity value for every image element. The second stores sparse image data. For any particular image element, the intensity value within the standard image field defines a _pointer_ to a location within the sparse image field, where the sparse data relevant for that image element can be found.

## Additional image header features / contents

These image formats have some features within the image header that differ from the standard MRtrix image formats:

* The 'magic number' that appears at the start of the file must read 'mrtrix sparse image'.
* Key:value pair 'sparse_data_name' defines the _name_ of the class used in the sparse data field. This class name is typically not reader-friendly; the value that appears is that provided by the C++ call `typeid(XYZ).name()` for a class called XYZ. This is necessary to ensure that the data stored in the sparse field can be interpreted correctly.
* Key:value pair 'sparse_data_size' defines the size (in bytes) of the class used to store the sparse data.
* The 'datatype' field MUST be a 64-bit integer, with the same endianness as the system. A 64-bit integer type is required because the standard image data provides pointers to the sparse data in memory, while the endianness is tested to ensure that the sparse data can be interpreted correctly. Note that sparse images cannot be transferred and used between systems with different endianness.
* In addition to the 'file' key, a second key 'sparse_file' is also required, which provides the path to the beginning of the sparse image data. In the .msf format, this provides an offset from the start of the file to the start of the sparse data field; in the .msh format, a second associated data file with the extension .sdat is generated on image creation, and the path to this file is defined in the hedaer.

## Sparse data storage

Within the sparse data field, there is no delimiting information or identifying features; the image format relies on the integers stored in the standard image field to provide offset pointers to appropriate locations within the sparse field.

From the data position defined by such an offset, the first 4 bytes provide a 32-bit integer (with native endianness), which specifies the number of discrete elements stored. This is followed by data to fill precisely that number of instances of the sparse data class. Note that no endianness conversion can be performed on this data; data is read and written using a straight memory copy.