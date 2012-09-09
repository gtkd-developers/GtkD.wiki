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

### Latest Release is 2.0.0 (2012-09-09)

The seventh release of GtkD for DMD1/DMD2 is now available: 
  [gtkD-2.0.zip](https://github.com/downloads/gtkd-developers/GtkD/GtkD-2.0.zip)

## Gtk 3 vs. Gtk 2

If you want to use Gtk+ 2.x you can use version 1 of GtkD:
  [gtkD-1.6.zip](https://github.com/downloads/gtkd-developers/GtkD/GtkD-1.6.zip)

## Dependencies

For use all GtkD feature you need to have below libraries:

- atk
- gtk2
- gdk-pixbuf2
- pango
- gtksourceview3
- gstreamer
- gstreamer-plugins-base

## Installation
> __Linux Users__: be sure to have the latest 3.x GTK+ libraries installed!

 - ### Debian, Ubuntu, LinuxMint, etc:
   [APT Repository for D](https://code.google.com/p/d-apt/wiki/APT_Repository#APT_Repository_for_D)

 - ### Fedora:
   Since [Fedora](http://fedoraproject.org/) 17 GtkD is in official repo, all you have to do is:
    
    ```bash
yum install gtkd
    ```
 
 - ### Windows
   [[Installing on Windows]]


### Notes:

> __Windows Users__: Please use a GTK+ installer:
 [version 3.4](http://www.tarnyko.net/repo/GTK+-Runtime-3.4.2_(TARNYKO).exe).

> __Mac OS X Users__: use the new OS X native GTK+ installer (beta) from 
[gtk-osx](http://gtk-osx.sourceforge.net/). See also [[Mac-OS-X-Notes]]. 