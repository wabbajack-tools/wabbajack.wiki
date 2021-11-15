### Wabbajack 2.5.3.1 (Stable Version)

<a href="https://linkify.me/ppg8IIa"><img src="https://github.com/aidenlab/JuiceboxLegacy/wiki/images/winlogo.png" width=100 align="middle"/></a>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://linkify.me/ppg8IIa">Wabbajack for Windows</a>

<a href="https://github.com/wabbajack-tools/wabbajack/releases"><img src="https://github.com/aidenlab/JuiceboxLegacy/wiki/images/maclogo.png" width=100 align="middle"/></a>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://github.com/wabbajack-tools/wabbajack/releases">Wabbajack for Mac</a>

<a href="https://github.com/wabbajack-tools/wabbajack/releases"><img src="https://www.rvmis.com/vendor/Tux.svg.png" width=100 align="middle"/></a>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://github.com/wabbajack-tools/wabbajack/releases">Wabbajack for Linux</a>


Create a folder in which to create the list, and optionally create a `downloads` folder in side this modlist folder. Now add all the mods to this base folder and place the raw downloads from the nexus into the `downloads`.

## Create the compiler settings
In the root of the modlist folder, create a file called "native_compiler_settings.json". Open it and set the contents to the following:

```json
{
 "ModListName": "MechWarrior5Mercenaries",
 "CompilingGame": "MW5Test",
 "CompilationSteps": [
   ["IgnoreStartsWith", "downloads"],
   ["IgnoreTaggedFolders"],
   ["IncludeConfigs"],
   ["IncludeDirectMatches"],
   ["IncludePatches"],
   ["IncludeTaggedFolders"],
   ["IncludeUnmatchedFilesInTaggedFolders"] 
  ]

}
```

CompilationSteps should be left as-is, but the other fields can be modified as needed.