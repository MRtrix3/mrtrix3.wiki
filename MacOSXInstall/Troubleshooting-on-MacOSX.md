Below is a list of problems that you may encounter during installation or running of _MRtrix3_, along with suggested solutions.


## Conflicts with previous versions of Qt

If previous versions of Qt were already installed on the system, they can sometimes conflict with the installation of _MRtrix3_. This can manifest in many ways, but the two most obvious one are:

- `./configure` reports using the older version, but `./build` completes without errors. However, MRView crashes, complaining about OpenGL version not being sufficient.
- `./configure` reports the correct version of Qt, but `./build` fails with various error messages (typically related to refined macros, with previous definitions elsewhere in the code).

TODO - add solutions...