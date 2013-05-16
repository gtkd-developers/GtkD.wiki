## Building library

1. Download newest GTK+ runtime installer from [here](https://github.com/gtkd-developers/GtkD/downloads)

2. Download GtkD sources from [here](https://github.com/gtkd-developers/GtkD/zipball/master)

3. Run the Build.d file with rdmd. `rdmd Build.d` (Build it with the -m64 flag if you want to build a 64 bits GtkD version. `rdmd -m64 Build.d`)

# Installing library

1. Open directory where dmd.exe is installed, for example `C:\D\windows\bin\`

2. Open `sc.ini` in your editor

3. Find `DFLAGS` key, and add at end of the line:

        "-I%@P%\..\..\src"

4. Copy `GtkDExtractionDir\src` to `dmddir\src`

5. Copy `GtkD.lib` to `dmddir\windows\lib`