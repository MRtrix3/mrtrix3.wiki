## The problem

The GUI components in MRtrix3 (`mrview` & `shview`) use the OpenGL 3.3 API to
make full use of modern graphics cards. Unfortunately, X11 forwarding is not
supported for OpenGL >= 3. There are a number of reasons for
this:

- OpenGL 1 & 2 used the [OpenGL fixed function
  pipeline](https://www.opengl.org/wiki/Fixed_Function_Pipeline) (now
deprecated), whereas OpenGL >= 3 relies much more explicitly on
[shaders](https://www.opengl.org/wiki/Shader) and [buffer
objects](https://www.opengl.org/wiki/Buffer_Object). Amongst other things, the
use of buffer objects implies that potentially very large amounts of data be
downloaded onto the GPU. In a X11 forwarding context, this would mean
transferring these data over the network, which would probably end up being
prohibitively slow in a sufficient number of situations that including support
for it into the [GLX](http://en.wikipedia.org/wiki/GLX) was not thought to be
worth the effort. 

- X11 is unbelievably outdated, even according to the
  [X.org](http://www.x.org/wiki/) developers themselves (as very clearly
explained in this [linux.conf.au
talk](https://www.youtube.com/watch?v=RIctzAQOe44)). Current development
efforts are going into its replacement,
[Wayland](http://wayland.freedesktop.org/), which will start replacing X11
in earnest over the next few years (it's already available and usable on the
latest distributions). Thankfully, remote display capability is planned for
Wayland, and [support for it has already been
added](http://www.phoronix.com/scan.php?page=news_item&px=MTM0MDg). 

So it is not possible to use `mrview` or `shview` over a standard remote X11
connection.


## Why does MRtrix3 use OpenGL 3.3 if it come with such limitations?

Because it's clearly the most future-proof option. The [older OpenGL versions
are deprecated](https://www.opengl.org/wiki/Fixed_Function_Pipeline), and not
recommended for modern applications. The OpenGL 3.3 API is much closer to the
way modern graphics hardware works, and can therefore provide better
performance. Finally, as explained above, X11 will eventually be phased out
anyway...


## What can be done about this?

There are a number of options available to deal with this, each with their
own idiosyncraties. The simplest is to render locally (option 1), the other
options require a fair bit of setting up on the server, and potentially also on
the clients. 

#### 1. Use MRView locally

This is the simplest option, and allows the use of the local graphics hardware
(much like X11 forwarding would have). To use this relatively seamlessly, the simplest
option is to access the remote data using a network filesystem, such as
[SSHFS](http://en.wikipedia.org/wiki/SSHFS),
[SMB](http://en.wikipedia.org/wiki/Server_Message_Block) or
[NFS](http://en.wikipedia.org/wiki/Network_File_System), and run MRView
locally, loading the data from the network share. While this may seem
inefficient, bear in mind that MRtrix3 will typically only load the data it
needs to, so operation will probably not be slower than it would
have been with the MRtrix 0.2.x version. Besides, the largest data files are
likely to be track files (which will need to be loaded in their entirety);
in the MRtrix 0.2.x version these needed to be streamed in whole over the
network _for every screen update_. 

Of the networked filesystems listed above, the simplest to use would probably
be [SSHFS](http://en.wikipedia.org/wiki/SSHFS), since it shouldn't require any
additional setup on the server (assuming users already have an SSH account),
and is readily available on all platforms (using
[Win-SSHFS](https://code.google.com/p/win-sshfs/) on Windows,
[OSXFuse](http://osxfuse.github.io/) on MacOSX).


#### 2. Use an OpenGL-capable VNC server

Using the [VNC
protocol](http://en.wikipedia.org/wiki/Virtual_Network_Computing), the server
is responsible for doing all the rendering remotely, and sends the resulting
screen updates over the network. With this approach, users are presented with a
full-blown desktop environment running on the server. This may consume too
many resources on the remote server, depending on the desktop environment used.
Also, since rendering is performed on the remote server, it needs to be
equipped with an OpenGL 3.3 capable graphics stack - this means decent hardware
_and_ an up to date driver.  However, it has the advantage of being widely
supported and readily available on all platforms, with many implementations
available.  The only tricky part here is ensuring the VNC server is
OpenGL-capable. As far as I can tell,
[x11vnc](http://www.karlrunge.com/x11vnc/) can be used for this.



#### 3. Use VirtualGL to allow OpenGL forwarding within X11

The [VirtualGL project](http://www.virtualgl.org/) offers a means of rendering
OpenGL graphics on the remote server, and sending the updated contents of the OpenGL
window to the local display, alongside the normal X11 connection. This provides
a means of running `mrview` in a potentially more familiar X11 over SSH
session. As with the VNC solution, rendering needs to be performed on the
remote server, meaning it needs to be equipped with an OpenGL 3.3 capable
graphics stack - this means decent hardware _and_ an up to date driver. Also,
it requires the installation of additional software on the local system.
Finally, for this to work, all OpenGL commands need to be prefixed with
`vglrun` (not particularly problematic as this can be scripted or aliased).
This has been reported to work well with MRtrix3. 

