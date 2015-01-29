MRtrix applications can read & write data in any of the common data types. The MRtrix image file format can be used to store images in any of these formats, while other image formats may only support a subset of these data types. When a data type is requested that isn't supported by the image format, a hopefully suitable alternative data type will be used instead. 

Below is a list of the supported data type and their specifiers for use on the command-line. Note that MRtrix is not sensitive to the case of the specifier: `uint16le` will work just as well as `UInt16LE`.

Specifier | Description
--- | ---
Bit | bitwise data
Int8 | signed 8-bit (char) integer
UInt8 | unsigned 8-bit (char) integer
Int16 | signed 16-bit (short) integer (native endian-ness)
UInt16 | unsigned 16-bit (short) integer (native endian-ness)
Int16LE | signed 16-bit (short) integer (little-endian)
UInt16LE | unsigned 16-bit (short) integer (little-endian)
Int16BE | signed 16-bit (short) integer (big-endian)
UInt16BE | unsigned 16-bit (short) integer (big-endian)
Int32 | signed 32-bit int (native endian-ness)
UInt32 | unsigned 32-bit int (native endian-ness)
Int32LE | signed 32-bit int (little-endian)
UInt32LE | unsigned 32-bit int (little-endian)
Int32BE | signed 32-bit int (big-endian)
UInt32BE | unsigned 32-bit int (big-endian)
Float32 | 32-bit floating-point (native endian-ness)
Float32LE | 32-bit floating-point (little-endian)
Float32BE | 32-bit floating-point (big-endian)
Float64 | 64-bit (double) floating-point (native endian-ness)
Float64LE | 64-bit (double) floating-point (little-endian)
Float64BE | 64-bit (double) floating-point (big-endian)
CFloat32 | complex 32-bit floating-point (native endian-ness)
CFloat32LE | complex 32-bit floating-point (little-endian)
CFloat32BE | complex 32-bit floating-point (big-endian)
CFloat64 | complex 64-bit (double) floating-point (native endian-ness)
CFloat64LE | complex 64-bit (double) floating-point (little-endian)
CFloat64BE | complex 64-bit (double) floating-point (big-endian)
