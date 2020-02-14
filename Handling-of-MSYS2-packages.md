## For users

MSYS2 packages are available from a repository hosted on the [mrtrix.org](https://www.mrtrix.org/) website. This includes a lightweight packages for Qt5 (only 19MB compared to the 1.3GB of the standard package), and pre-compiled packages for _MRtrix3_ itself. 

To use these packages, you need to add the repository to the package manager's list (`pacman`). This is done by adding these lines at the end of the `/etc/pacman.conf` file:
```
[mrtrix3]
SigLevel = Optional TrustAll
Server = https://www.mrtrix.org/msys2
```

This can be done in one go by copy/pasting this into the MSYS2 command-line:
```
printf "\n[mrtrix3]\nSigLevel = Optional TrustAll\nServer = https://www.mrtrix.org/msys2\n" >> /etc/pacman.conf
```

After this, you can install the packages using `pacman`:
```
pacman -Syu mingw-w64-x86_64-qt5-mrtrix mingw-w64-x86_64-mrtrix3 
```

> You can use the default Qt5 package provided by the MSYS2 project if you wish, rather than our stripped-down version. Note however that it requires a 1.3GB download, and takes up more than 7GB of disk space once installed. The version we supply is sufficient to run _MRtrix3_ or develop your own applications if you wish.
>
> To install the official MSYS2-supplied version of Qt5, just strip out the trailing `-mrtrix` from the first (qt) package name above.

### Updating already installed packages

You can update like you would the rest of your installation:
```
pacman -Syu
```
will bring all your packages up to date, including the _MRtrix3_ ones. 

