# Overview
The general idea is to build a WJ modlist that stores the game files inside the MO2 install folder. WJ will recognize these files and copy them from the end-user's game folder. This has the side-effect of keeping the game folder completely clean. 

# Preperation
1) Build a WJ list as normal
2) Create a folder in the MO2 base folder, let's call it `Stock Game`, so users don't think these are `Game Folder Files`
3) Copy in all the game files from your `Skyrim Special Edition` folder
4) Remap MO2 files, open `Mod Organizer.ini` and change `GamePath=` to `c:\\Path\\To\\MO2\\Stock\\Game`
5) Open MO2 and edit the custom executable paths for SKSE/Launcher/Skyrim to the new path inside the MO2 folder

# Optimization
Doing the above will add about 12GB of bloat to the installed modlist, but we can likely reduce this quite a bit. 

* Any `.ESMs` that have been cleaned are no longer required (as the cleaned files are in a mod), so delete those .ESMs from `Stock Game\\Data`
* Any `.BSA` that are 100% replaced with files by the same name can be removed. So if you're using `unofficial performance optimized textures`, you can safely delete all the Texture BSAs

# Final setup
You can now put any ENBs, .dlls, etc. Directly into the `Stock Game` folder.

Users should now be able to Install via WJ -> MO2 -> Run SKSE, removing the rather "complicated" step of copying game files into the game folder. This also allows multiple lists to be installed at one time that use the same base game, removing the need for a ENB manager.