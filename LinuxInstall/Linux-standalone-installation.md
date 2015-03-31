## Standalone installation on Linux

In some cases, users need to install MRtrix3 on systems running older distributions, over which they have little or no control, for example centrally-managed HPC clusters. In such cases, there genuinely is no way to install the dependencies required to compile and run MRtrix3. There are two ways to address this problem: [static executables](#Static-build), and the [standalone packager](#Standalone-packager). With both approaches, you can compile MRtrix3 on a modern distro (within a virtual machine for example), package it up, and install it on any Linux system without worrying about dependencies.

## Important: setting the CPU architecture

By default, `configure` will cause the build script to generate code suitable to run on your current CPU (using the `-march=native` option). This means the executables will likely _not run_ on a different CPUs with different instruction sets, resulting in 'illegal instruction' runtime errors. If you intend to run MRtrix3 on a variety of different systems with a range of CPUs, or you have no idea what the CPU is on your target system, it is safest to specify a generic architecture when configuring MRtrix3, before invoking `./build`. For example, assuming a 64-bit build is needed:

    ARCH='x86-64' ./configure
    ./build

For a 32-bit build, substituting ARCH='i686' or similar should suffice. 


## Static build

The simplest approach to this problem is to build so-called [static executables](http://en.wikipedia.org/wiki/Static_library), which have no run-time dependencies. This can be accomplished by generating a static configuration before building the software, as follows.

First, obtain the code and extract or clone it on a modern distribution (Arch, Ubuntu 14.04, Mint 17, ..., potentially with a virtual machine if required). Then, from the main mrtrix3 folder:

```ShellSession
$ ./build clean
$ git pull
$ ARCH=x86-64 ./configure -static [-nogui]
$ ./build
```

Note that this requires the availability of static versions of the required libraries. This is generally not a problem, most distributions will provide those by default, with the exception of Qt. If you require a static build of MRView, you will most likely need to build a [static version of Qt](http://doc.qt.io/qt-5/linux-deployment.html#building-qt-statically) beforehand. Use the `-nogui` option to skip installation of GUI components, which rely on Qt.

You can then copy the contents of the `bin/` folder onto target systems, make sure their location is listed in the `PATH`, and start using these commands. 

## Standalone packager

In the rare cases where the [static build](#Static-build) procedure above doesn't work for you, MRtrix3 now includes the `package_mrtrix` script, which is designed to package an existing and fully-functional installation from one system, so that it can be installed as a self-contained standalone package on another system. What this means is that you can now compile MRtrix3 on a modern distro (within a virtual machine for example), package it up, and install it on any Linux system without worrying about dependencies.

**Note:** this is *not* the recommended way to install MRtrix3, and may not work for your system. This is provided on a best-effort basis, as a convenience for users who genuinely have no alternative. 

#### What it does

The `package_mrtrix` script is included in the top-level folder of the MRtrix3 package (if you don't have it, use `git pull` to update). In essence, all it does is collate all the dynamic libraries necessary for runtime operation into a single compressed archive, which you can then copy over and extract onto target systems. For a truly standalone installation, you need to add the `-standalone` option, which will also include any system libraries required for runtime operation from your current system, making them available on any target system. 


#### Limitations

- **OpenGL support:** this approach cannot magically make your system run MRView if it doesn't already support OpenGL 3.3 and above. This is a hardware driver issue, and can only be addressed by upgrading the drivers for your system - something that may or may not be possible.

- **GUI support:** while this approach collates all the X11 libraries that are needed to launch the program, it is likely that these will then dynamically attempt to load further libraries that reside on your system. Unfortunately, this can introduce binary compatibility issues, and cause the GUI components to abort. This might happen even if your system does have OpenGL 3.3 support. There is unfortunately no simple solution to this.

- **Installation on remote systems:** bear in mind that running the GUI components over a remote X11 connection is not possible, since the GLX protocol does not support OpenGL 3 and above. You may be able to use an OpenGL-capable VNC connection, but if that is not possible, there is little point in installing the GUI components on the remote server. The recommendation would be to configure with the `-nogui` option to skip the GUI components. You should also be able to access your data over the network (e.g. using SAMBA or SSHFS), in which case you would be able to display the images by running MRView locally and loading the images over the shared network drives. 

#### Instructions

First, obtain the code and extract or clone it on a modern distribution (Arch, Ubuntu 14.04, Mint 17, ..., potentially with a virtual machine if required). Then, from the main `mrtrix3` folder:

    ./build clean
    git pull
    ARCH='x86-64' ./configure [-nogui]
    ./build
    ./package_mrtrix -standalone

Then copy the resulting `mrtrix3.tar.gz` file to the desired location on the target system (maybe your own home folder) and type:

    tar xfz mrtrix3.tar.gz

To make the MRtrix3 command available on the command-line, the `bin/` folder needs to be added to your PATH (note this assumes that you're running the BASH shell):

    export PATH=$(pwd)/mrtrix3/bin:$PATH

The above will only set your PATH for the current session. To make this the default for new sessions, you should add the relevant line to your `~/.bashrc` file:

    echo export PATH=$(pwd)/mrtrix3/bin:\$PATH >> ~/.bashrc