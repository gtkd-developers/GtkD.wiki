## Building library

1. Download newest GTK+ runtime installer from [here](http://gtkd.org/download.html)

2. Download GtkD sources from [here](https://github.com/gtkd-developers/GtkD/zipball/master)

3. Run the Build.d file with rdmd. `rdmd Build.d` (Build it with the -m64 flag if you want to build a 64 bits GtkD version. `rdmd -m64 Build.d`)

# Installing library

1. Open directory where dmd.exe is installed, for example `C:\D\windows\bin\`

2. Open `sc.ini` in your editor

3. Find `DFLAGS` key, and add at end of the line:

        "-I%@P%\..\..\src"

4. Copy `GtkDExtractionDir\src` to `dmddir\src`

5. Copy `GtkD.lib` to `dmddir\windows\lib`

# Testing Installation

1. Create a new blank file named `hello.d`.

2. Copy the source code into it.

        import gtk.MainWindow;
        import gtk.Label;
        import gtk.Main;
        
        void main(string[] args)
        {
            Main.init(args);
            MainWindow win = new MainWindow("Hello World");
            win.setDefaultSize(200, 100);
            win.add(new Label("Hello World"));
            win.showAll();
            Main.run();
        }

3. Compile and link

        dmd hello.d -L+gtkd.lib
          or, alternatively, assuming C:\D is where your D installation is:
        dmd hello.d -IC:\D\dmd2\src -L C:\D\dmd2\windows\lib\gtkd.lib -L/SUBSYSTEM:WINDOWS

4. If it built successfully, it shouldn't print any output. You can now run `hello.exe` to see the program.