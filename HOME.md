## Welcome to GtkD

__GtkD__ is object oriented D library which is binding of
[GTK+](http://www.gtk.org/)
library which is highly usable, rich and cross-platform Graphical User Interface(GUI). Project is released under the LGPL license.

## Features
 - 64 bits Windows support
 - Wraps GTK+ 3.x API
 - Open GL support is back.
 - Works with Phobos and Tango
 - Works with D 1.0 and D 2.0

### Latest Release is 2.1.0 (2012-12-03)

The eighth release of GtkD for DMD1/DMD2 is now available: 
  [gtkD-2.1.zip](https://github.com/downloads/gtkd-developers/GtkD/GtkD-2.1.zip)

## Gtk 3 vs. Gtk 2

The latest version linked above wraps Gtk3, if you need Gtk2 you can use the latest release from the Gtk2 branch. That is up to date with the last Gtk2 release, and will only receive bug fixes from now on:
  [gtkD-1.7.zip](https://github.com/downloads/gtkd-developers/GtkD/GtkD-1.7.zip)

## Dependencies

For use all GtkD feature you need to have below libraries:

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
   [APT repository for D](https://code.google.com/p/d-apt/wiki/APT_Repository#APT_repository_for_D)

 - ### Fedora:
   Since [Fedora](http://fedoraproject.org/) 17 GtkD is in official repo, all you have to do is:
    
    ```bash
yum install gtkd
    ```
 
 - ### Windows
   [[Installing on Windows]]


### Notes:

> __Windows Users__: Please use a GTK+ installer:
 [version 3.6 (32 bits)](https://github.com/downloads/gtkd-developers/GtkD/Gtk-Runtime-3.6-Setup.exe) or  [version 3.6 (64 bits)](https://github.com/downloads/gtkd-developers/GtkD/Gtk-Runtime-3.6-Setup%2864-bits%29.exe).

> __Mac OS X Users__: use the new OS X native GTK+ installer (beta) from 
[gtk-osx](http://gtk-osx.sourceforge.net/). See also [[Mac-OS-X-Notes]]. 