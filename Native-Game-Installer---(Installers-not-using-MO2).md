Create a folder in which to create the list, and optionally create a `downloads` folder in side this modlist folder. Now add all the mods to this base folder and place the raw downloads from the nexus into the `downloads`.

## Create the compiler settings
In the root of the modlist folder, create a file called "ListName.compiler_settings". Open it and set the contents to the following:

```json
{
  "Source": "E:\\wj_tmp\\dishonored",
  "Downloads": "E:\\wj_tmp\\dishonored\\downloads",
  "Game": "Dishonored",
  "OutputFile": "E:\\wj_tmp"
}

```