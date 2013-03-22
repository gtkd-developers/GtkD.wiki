## Building library

1. Download newest GTK+ runtime installer from [here](https://github.com/gtkd-developers/GtkD/downloads)

2. Download GtkD sources from [here](https://github.com/gtkd-developers/GtkD/zipball/master)

3. Create new file named `dgen.d` (anywhere) and build it. Source code can be found at end of this page.
   (Build it with the -m64 flag if you want to build a 64 bits GtkD version.)

4. Copy compiled executable to `GtkDextractionDir\src` and open command line there.

5. In command line, type:

        dgen

6. If you have DLL loading problems make sure the **GTK_BASEPATH** environment variable is either unset, or set to the path of Gtk-Runtime (e.g. `"C:\Program Files (x86)\Gtk-Runtime"`). **GTK_BASEPATH** might already be set to Gtk# Runtime, but that runtime is missing the needed DLLs for GtkD.

# Installing library

1. Open directory where dmd.exe is installed, for example `C:\D\windows\bin\`

2. Open `sc.ini` in your editor

3. Find `DFLAGS` key, and add at end of the line:

        "-I%@P%\..\..\src"

4. Copy `GtkDExtractionDir\src` to `dmddir\src`

5. Copy `GtkD.lib` to `dmddir\windows\lib`


# Source
`dgen.d` source code:

```d
import std.stdio, std.path, std.file,
    std.process, std.string;

void main(string[] args)
{	
    build(listDFiles());
}

string listDFiles()
{
    string files;
    auto entries = dirEntries(".", SpanMode.breadth);
	
    foreach(DirEntry entry; entries) {
        if(entry.isDir == false && entry.name.extension == ".d" && entry.name.baseName != "dgen.d") {
            files ~= entry.name[2..$] ~ " ";
        }
    }
	
    return files;
}

void build(string dfiles)
{
    version(Win64)
    {
        string f = format("-m64 -c -lib -ofGtkD.lib %s", dfiles);
        std.file.write("build.rf", f);
        system("dmd @build.rf");
    }
    else
    {
        string f = format("-c -ofGtkD.o %s", dfiles);
        std.file.write("build.rf", f);
        system("dmd @build.rf");
        system("lib -c GtkD.lib GtkD.o");
        std.file.remove("GtkD.o");
    }

    std.file.remove("build.rf");
}
```