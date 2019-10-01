This is where the fun begins.
Before we start some codeing you will need to understand that this is not an installer. This is a framework and the implementation remains on your side. This means that you will have to create all GUI elements and handle all functions that the script runner requires. Check the example project in this repo for a complete and somewhat working installer.

```cSharp
Framework f = new Framework();

f.SetOBMMVersion(1, 1, 12); // latest official obmm version, use this
f.SetTempDirectory("absolute-path-to-temp"); // default is Path.Combine(Path.GetTempDir(),"obmm")
f.SetDLLPath("erri120.OMODFramework.dll"); // better safe than sorry, just do this and dont complain about file not found

OMOD omod = new OMOD("absolute-path-please.omod", ref f);
```
Now that you have everything setup, extract all files.
```cSharp
string dataPath = omod.ExtractDataFiles();
string pluginsPath = omod.ExtractPlugins();
```
This will ensure the extraction before script execution and will give you two variables needed for later.