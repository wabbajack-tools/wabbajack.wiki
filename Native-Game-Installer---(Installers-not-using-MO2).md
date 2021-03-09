# Using Wabbajack with lists that don't use MO2

## Setup the folder structure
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