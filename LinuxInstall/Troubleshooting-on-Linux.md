Below is a list of problems that you may encounter during installation or running of _MRtrix3_, along with suggested solutions.

## OpenGL version 3.3 not supported

This will typically lead to MRView crashing with a message such as:

    mrview: [ERROR] GLSL log [vertex shader]: ERROR: version '330' is not supported

There are three main reasons for this:

1. you're trying to run MRView using X11 forwarding. This will not work without some effort, see [the remote display FAQ entry](Remote-display) for details. 

2. your installation genuinely does not support OpenGL 3.3. In this case, the solution will involve figuring out:
    - whether your graphics hardware can support OpenGL 3.3 at all;
    - whether your Linux distribution provides any drivers for your graphics hardware that can support OpenGL 3.3;
    - if not, whether the manufacturer of your graphics hardware provides drivers for Linux that can be installed on your distribution;
    - how to install these drivers - a process that is invariably distribution-specific, and beyond the scope of this document. If you're having serious issues with this, you should consider asking on the [MRtrix3 Google+ community forum](https://plus.google.com/u/0/communities/111072048088633408015), you will often find others have come across similar issues and can provide useful advice. If you do, make sure you provide as much information as you can (at the very least, your exact distribution, including which version of it, the exact model of your graphics hardware, and what you've tried so far). 

3. your installation _does_ support OpenGL 3.3, but only provides access to the 3.3 functionality through the _core profile_, not through the _compatibility profile_. This seems to be an issue particularly on more recent versions of Ubuntu 14.04. To see whether this is the problem, you only need to add the line:

        NeedOpenGLCoreProfile: 1

    to your MRtrix configuration file (typically, `~/.mrtrix.conf`). If it doesn't work, you're probably stuck with reason 2...