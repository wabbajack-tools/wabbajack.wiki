### Overview of the compilation process

Wabbajack relies primarily on three sources of information during compilation

1. An installed modlist (MO2 or Vortex folder)
2. A folder of downloaded archives 
3. Metadata about the downloaded archives

#### Download Metadata
The metadata about the downloads is normally stored as `.meta` ini files with the same names as the mod archives. So `My_mod.7z` is expected to also have a file named `My_mod.7z.meta`. The format of this file is compatible with the ini data found in MO2's download folders, but is more of an extension instead of a hard dependency. 

As an example, the `.meta` file for MO2 itself may look like this: 

```ini
[General]
gameName=skyrimspecialedition
modID=6194
fileID=119741
```

This meta data is then passed through a stack of ini parsers in Wabbajack until one of the parsers returns a valid download state for the given data. In this case, the only downloader that can match is the `NexusDownloader`. We can see in this example that we have all the data required to download this file from the Nexus. We have the game, the mod id and the file id. 

##### Direct URL downloaders
If a downloader can parse all the information it needs from a URL it's common for that downloader to only use the `directURL` ini field. MEGA, Google Drive, Dropbox, Bethesda.NET, and many others use this format. An example of such an INI is this:

```ini
[General]
directURL=https://bethesda.net/en/mods/skyrim/mod-detail/3000658
```

As long as some downloader can create a download state from the INI, the attached download is considered a valid source for compilation. So at this point Wabbajack has a folder of downloaded archives, and enough information to download these archives. Now the next step is hashing.

#### Content Hashing
The next step in the compilation process is to build a database of all the files involved in the compilation process. So Wabbajack will fire up the Virtual File System (VFS) and begin [hashing](https://github.com/wabbajack-tools/wabbajack/wiki/Hashing-Overview) all the content of all the files in the MO2 directory and the download directory. But the process doesn't stop there, Wabbajack also hashes all the contents of all the archives in all the folders. By the end of this process the compiler will have access to the name, size, hash, and location of every file even if that file is in a BSA inside a 7zip, inside a rar file. 

##### Downloading VFS data
Content hashing considers data to be immutable. That is to say if a file changes, the hash will also change. So if one machine hashes the contents of an archive, there really isn't a reason for any other machine to ever also hash that file, instead the metadata about the archive could be downloaded to the new machine. Wabbajack's build server hashes tens of thousands of mods and archives, in order to speed up the hashing process on modlist author's machines. So during this rather long hashing process, the VFS will occasionally content the Wabbajack Build server and say "hey do you have information about file X", and the server will respond with "sure, here's all the hashes for the files in that archive, along with their names and file sizes". This can save hours during compilation as some BSAs in Bethesda games can contain tens of thousands of files. 

Once this data is hashed, or downloaded, it is saved to disk in the `vfs_compile_cache` and is only updated and re-hashed when the source files change. 

#### Simple view of Compilation
Once all the files are hashed, the compilation process should seem pretty simple. 

1. For every file in the MO2 folder, find a file in the downloads with the matching hash. 
2. Mark that file as being from that archive, and go to the next file. 
3. Goto to 1. and match the next file
4. Once all files are matched
5. Gather all the download states for the archives in use. 
6. Save all the meta information into a data structure
  * Save the Archive download states
  * Save the pairings of "From archive X take file Y and copy it to location Z"
7. Write out a .wabbajack file. 

At the end of the day, that's all Wabbajack is: a program that figures out how to create a output folder given downloaded archives, and information on where to get those archives. 
