In order to configure a `.meta` file for a IPS4 site, use the following format:

Let's say we're making a meta for a file found at `https://www.loverslab.com/files/file/11116-test-file-for-wabbajack-integration`

Start by downloading the file and noting the name once it's downloaded. If you've downloaded the file more than once, Windows may include `(1)` on the end of the filename, so you'll need to remove that part from the filename. 

Now create a .meta file in this format:

```ini
[General]
ips4Site=<Site Name>
ips4Mod=<modID>
ips4File=<filename>
```

* ips4Site - is the site name for this download, currently this can be `Vector Plexus` or `Lovers Lab`
* ips4Mod - the number part of the URL, in this case its `11116`
* ips4File - the name of the file after it's downloaded (removing any extra text added by windows)

So for the example file above, our `.meta` would be:

```ini
[General]
ips4Site=Lovers Lab
ips4Mod=11116
ips4File=WABBAJACK_TEST_FILE.zip
```