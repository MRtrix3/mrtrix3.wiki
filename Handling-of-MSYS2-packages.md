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

## For package maintainers

### Building the MRtrix3 package

From an up to date MSYS2 installation, clone this repo, `cd` into it, and type `./run.sh`. This should create the package (suffix `.tar.xz`). 

### Building the Qt5 package

From an up to date MSYS2 installation, clone this repo, `cd` into its `qt5` folder, then issue the following command:
```
MINGW_INSTALLS=mingw64 makepkg-mingw -sCLf
```
One thing to watch out for is that due to Windows filesystem limitations (260 character maximum for the full path), the build may fail if you start it from a folder whose full path is already quite long... You may need to move this close to the filesystem root and avoid long folder names.

### Uploading the package to the repo

1. clone the `MRtrix3.github.io` repo from the `MRtrix3` GitHub organisation, and `cd` into it. If you've already cloned the repo, make sure it's up to date with a `git pull`.

2. copy the package file into the `msys2/` folder, and add it to the git staging area with a `git add msys2/<package_file>`

3. `cd msys2/` into that folder, and add the file to the repo with this command:
   ```
   repo-add mrtrix3.db.tar.gz <package_file>
   ```

4. `cd ..` to go back to parent folder, and `git commit -a` to commit these changes

5. upload to repo with a `git push`, and wait a few minutes for GitHub's servers to update the website (using Jekyll). 

NOTE: it's likely that the symbolic link might end up in a mess on MSYS2. You may need to clone the repo onto a Unix system that supports symbolic links, and fix up the links. It should look like this:
```
mingw-w64-x86_64-mrtrix3-3.0_RC3_latest-1-x86_64.pkg.tar.xz
mingw-w64-x86_64-qt5-mrtrix-5.13.2-1-any.pkg.tar.xz
mrtrix3.db -> mrtrix3.db.tar.gz
mrtrix3.db.tar.gz
mrtrix3.files -> mrtrix3.files.tar.gz
mrtrix3.files.tar.gz
```
Alternatively, make sure you _don't_ add `mrtrix3.db` and `mrtrix3.files` to your commit, which will leave the symbolic links as they are on the parent repo.