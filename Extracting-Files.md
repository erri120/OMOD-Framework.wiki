Extracting files will require you to set an internal variable for the framework:
```cSharp
Framework f = new Framework();

f.SetTempDirectory("some-absolute-path"); // needs to be absolute
```
If you do not set this than the default temp directory wil be 
```cSharp
Path.Combine(Path.GetTempPath(), "obmm");
```
You do not have to check if the folder exists.

Create a new instance of the `OMOD` class and get whatever you want:
```cSharp
OMOD omod = new OMOD("absolute-path-pls", ref f); // needs to be absolute

string dataPath = omod.ExtractDataFiles();
string pluginsPath = omod.ExtractPlugins(); // returns null if there is no plugins.crc
```
In case you wonder why there are two functions, one for data files and one for plugins:
It's because an `.omod` file is just an archive that contains a `data.crc` and maybe a `plugins.crc` file. These `.crc` files are compressed and need to be extracted seperately with results in two functions.