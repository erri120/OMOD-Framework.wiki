Before doing anything with the Framework you will have to include it to any project that will use it.

Either use the `.dll` or create a submodule using `git submodule add https://github.com/erri120/OMOD-Framework.git` and add the project inside Visual Studio as a reference.

The namespace for the Framework is `OMODFramework`. The `OblivionModManager` namespace is intended to be public because the compiled cSharp installation script has to access functions under that namespace.

```cSharp
using OMODFramework;

Framework f = new Framework();
```
You start by creating a new instance of the `Framework` class which we will be required for all operations. This is it for getting started. Everything else depends on your use case.