The latest versions of OpenRA are distributed using the portable [AppImage](https://appimage.org/) format.  These packages contain all of the files and libraries (except for Mono) required to run OpenRA on any modern 64 bit Linux distribution.

After you download the AppImage file for the OpenRA mod(s) that you wish to play you must make them executable.  You can do this by right clicking on the file in your file manager and activate the **Properties** panel. Switch to the **Permissions** tab and enable the **Allow executing file as program** checkbox. You can now double click the AppImage to play!

![](https://i.imgur.com/VDnTIHR.png)

This can also be done using the terminal:
```
$ chmod a+x OpenRA-*-x86_64.AppImage
$ ./OpenRA-*-x86_64.AppImage
```

By default, OpenRA will not attempt to integrate with your operating system (aside from storing data in the `~/.openra` directory).  If you would like to install launcher shortcuts, icons, and MIME types (the `openra-*://` protocol that lets you join a server directly from your web browser) then you must install [appimaged](https://github.com/AppImage/appimaged), provided by the AppImage team.  OpenRA also integrates with AppImageUpdate (described on the appimaged page) to enable simple updates through your software launcher.

