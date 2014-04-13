## Welcome to GtkD

__GtkD__ is object oriented D library which is binding of
[GTK+](http://www.gtk.org/)
library which is highly usable, rich and cross-platform Graphical User Interface(GUI). Project is released under the LGPL license.

## Features
 - 64 bits Windows support
 - Wraps GTK+ 3.10 API
 - Wraps GStreamer 1.2 API
 - Open GL support is back.

### Latest Release is 2.3.2 (2014-04-13)

The eleventh release of GtkD for DMD1/DMD2 is now available: 
  [gtkD-2.3.2.zip](http://master.dl.sourceforge.net/project/gtkd-packages/sources/GtkD-2.3.2.zip)

## Gtk 3 vs. Gtk 2

The latest version linked above wraps Gtk3, if you need Gtk2 you can use the latest release from the Gtk2 branch. That is up to date with the last Gtk2 release, and will only receive bug fixes from now on:
  [gtkD-1.7.4.zip](http://master.dl.sourceforge.net/project/gtkd-packages/sources/GtkD-1.7.4.zip)

## Dependencies

For use all GtkD feature you need to have the following libraries:

- atk
- gtk3
- gdk-pixbuf2
- pango
- gtkglext3
- gtksourceview3
- gstreamer
- gstreamer-plugins-base

## Installation
> __Linux Users__: be sure to have the latest 3.x GTK+ libraries installed!

 - ### Debian, Ubuntu, LinuxMint, etc:
   [APT repository for D](http://d-apt.sourceforge.net/)

   [[Manually setting up a GDC tool chain on Debian Testing]]

 - ### Fedora:
   Since [Fedora](http://fedoraproject.org/) 17 GtkD is in official repo, all you have to do is:
    
    ```bash
yum install gtkd
    ```
 
 - ### Windows
   [[Installing on Windows]]


### Notes:

> __Windows Users__: Please use a GTK+ installer:
 [version 3.10 (32 bits)](http://master.dl.sourceforge.net/project/gtkd-packages/gtk3-runtime/gtk3-runtime_3.10.6_32-bit.exe) or  [version 3.10 (64 bits)](http://master.dl.sourceforge.net/project/gtkd-packages/gtk3-runtime/gtk3-runtime_3.10.6_64-bit.exe).

> __Mac OS X Users__: use the new OS X native GTK+ installer (beta) from 
[gtk-osx](http://gtk-osx.sourceforge.net/). See also [[Mac-OS-X-Notes]]. 