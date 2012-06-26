## Welcome to GtkD

__GtkD__ is object oriented D library which is binding of
[GTK+](http://www.gtk.org/)
library which is highly usable, rich and cross-platform Graphical User Interface(GUI). Project is released under the LGPL license.

## Features
 - **Works with Phobos and Tango**
 - **Works with D 1.0 and D 2.0**
 - 64 bits support
 - Wraps GTK+ 2.22.x API
 - Supports GtkBuildable.

### Latest Release is 1.5.1 (2011-08-27)

The sixth release of GtkD for DMD1/DMD2 is now available: 
  [gtkD-1.5.1.zip](https://github.com/downloads/gtkd-developers/GtkD/gtkD-1.5.1.zip)

## Dependencies

For use all GtkD feature you need to have below libraries:

- atk
- gtk2
- gdk-pixbuf2
- pango
- mesa-libGL
- mesa-libGLU
- gtksourceview2
- gstreamer
- gstreamer-plugins-base

## Installation
> __Linux Users__: be sure to have the latest 2.x GTK+ libraries installed!

 - ### Debian:
   * Repository:
     * [APT Repository for D](https://code.google.com/p/d-apt/wiki/APT_Repository#APT_Repository_for_D)
   * Packages:
     * Dev: [libgtkd-dev_1.5.1+svn949-0_i386.deb](http://gtkd-packages.googlecode.com/files/libgtkd-dev_1.5.1+svn949-0_i386.deb) (10.2 MB)
     * Dev: [libgtkd-dev_1.5.1+svn949-0_amd64.deb](http://gtkd-packages.googlecode.com/files/libgtkd-dev_1.5.1+svn949-0_amd64.deb) (10.2 MB)
     * Doc: [libgtkd-doc_1.5.1+svn949-0_all.deb](http://gtkd-packages.googlecode.com/files/libgtkd-doc_1.5.1+svn949-0_all.deb) (4.9 MB)
     * The Library is compiled with [DMD](http://dlang.org/download.html)

 - ### Fedora:
   Since [Fedora](http://fedoraproject.org/) 17 GtkD is in official repo, all you have to do is:
    
    ```bash
yum install gtkd
    ```
 
 - ### Windows
   [[Installing on Windows]]


### Notes:

> __Windows Users__: Please use one of the official GTK+ installers:
 [version 2.22](http://sourceforge.net/projects/gtk-win/files/GTK%2B%20Runtime%20Environment/).

> __Mac OS X Users__: use the new OS X native GTK+ installer (beta) from 
[gtk-osx](http://gtk-osx.sourceforge.net/). See also [[Mac-OS-X-Notes]]. 