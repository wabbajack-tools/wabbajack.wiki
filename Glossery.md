#### Archive
A file that is downloaded and may contain other files. `.7z`, `.rar`, `.zip` files are common formats for archives. However in Wabbajack this term is used to mean any file that is downloaded and used as a source for information in a mod list. So `.bsa` files and a raw `.esm` downloaded from Dropbox may also be called "Archives". 

#### Downloader
A plugin in the Wabbajack code that defines a way of creating a `Download State` from a ini file, and also a way to download the file pointed to by that state. 

#### Download State
The information required by a Wabbajack downloader to download a file. For the Nexus downloader this is the `gameName`, `modID` and `fileID`. For the Google Drive downloader this is the `fileId`. 