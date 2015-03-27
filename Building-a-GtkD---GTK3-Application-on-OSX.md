This is not intended to be a comprehensive guide, just a list of tips that should save debugging time.

# Compiling GTK
Follow the instructions on the [Gnome Wiki](https://wiki.gnome.org/Projects/GTK+/OSX/Building).
Be sure to run `jhbuild build meta-gtk-osx-gtk3` as documented towards the bottom of the page.

# Compiling GtkD
Simply running `make -f GNUMakefile gtkd` from the GtkD directory should be enough.

# Compiling the Application
Here is a makefile snippet that should help create the correct linker flags on OSX and Linux:
```makefile
UNAME := $(shell uname)
ifeq ("$(UNAME)", "Darwin")
	GTK_LIBS := -L-L$(HOME)/gtk/inst/lib -L-rpath -L$(HOME)/gtk/inst/lib\
		-L-lgtk-3 -L-lgdk-3 -L-latk-1.0 -L-lgio-2.0 -L-lpangocairo-1.0\
		-L-lgdk_pixbuf-2.0 -L-lcairo-gobject -L-lpango-1.0 -L-lcairo -L-lgobject-2.0\
		-L-lglib-2.0
else
	GTK_LIBS := $(shell pkg-config gtk+-3.0 --libs | sed -e "s/-l/-L-l/g")
endif
```

# Packaging the Application
Follow the directions on the [Gnome Wiki](https://wiki.gnome.org/Projects/GTK%2B/OSX/Bundling) for bundling, but with the following changes:
### .bundle file changes
Add the following items to your .bundle file:
```xml
  <data>
    ${prefix}/etc
  </data>
  <data>
    ${prefix}/share/glib-2.0/schemas
  </data>
  <icon-theme icons="all">
    hicolor
  </icon-theme>
```
* `/etc`: This needs to be included so that various files necessary for GTK3 widgets will be included in the bundle.
* `/share/glib-2.0/schemas`: This line causes other files necessary for the GTK file chooser widget (and possibly others) to be included in your .app. See [this Stack Overflow question](http://stackoverflow.com/questions/9678301/can-not-use-gtk3-filechooser-on-mac-osx) for details.
* `icon-theme`: Use `all` to include enough icons for GTK to work correctly.
