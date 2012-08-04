OpenRA comes with a easy understandable [map editor](Mapping). With this tool you can create or edit maps that already exist. Though there is a limit of what you can do in this program, we'll try to cover the most things in this document. Right now OpenRA does not provide graphical tools for SHP editing, however it's command line tools allow you to convert 8-bit PNGs with an indexed palette (this is important) to SHP files so you can use the image editor of your choice to do the actually editing and OpenRA's tool for conversion. You can even use scripts or interface it with source code from OpenRA.Game.exe to automatize this. There are also other tools like [SHP Builder](http://www.ppmsite.com/?go=shpbuilderinfo) or [XCC Utilities](http://xhp.xwis.net/) that have a graphical interface.

# How to use OpenRA Utility?
While Linux user should be familiar with the command line and simply add `mono` or `mono --debug` (additional information if something goes wrong) in front of all the following commands. Windows user run **cmd.exe**. Simply double clicking OpenRA.Utility.exe will not work as it is not GUI tool.

Navigate to your OpenRA directory: `cd Program Files` `cd OpenRA`
Execute OpenRA.Utility.exe to see a help windows with it's syntax: `OpenRA.Utility.exe`
```
Usage: OpenRA.Utility.exe [OPTION] [ARGS]

  --settings-value KEY     Get value of KEY from settings.yaml
  --shp PNGFILE FRAMEWIDTH     Convert a single PNG with multiple frames appended after another to a SHP
  --png SHPFILE PALETTE [--noshadow]     Convert a SHP to a PNG containing all of its frames, optionally removing the shadow
  --extract MOD[,MOD]* FILES     Extract files from mod packages
  --tmp-png MOD[,MOD]* THEATER FILES      Extract terrain tiles to PNG
  --remap SRCMOD:PAL DESTMOD:PAL SRCSHP DESTSHP     Remap SHPs to another palette
  --r8 R8FILE PALETTE START END FILENAME [--noshadow] [--infrantry] [--vehicle] [--projectile] [--building] [--wall] [--tileset]     Convert Dune 2000 DATA.R8 to PNGs choosing start- and endframe as well as type for correct offset to append multiple frames to one PNG named by filename optionally removing the shadow.
  --transpose SRCSHP DESTSHP START N M [START N M ...]     Transpose the N*M block of frames starting at START.
```
## How to convert an icon with OpenRA Utility?
The procedure not very complicated, although it has it's quirks due to the nature of the SHP format.

1. Get the palette of the game, e.g. Red Alert: `OpenRA.Utility --extract ra temperat.pal`
1. Extract the SHP file you want to edit or use as a template from the .MIX archives: `OpenRA.Utility --extract ra ttnkicon.shp` with ttnkicon.shp beeing the cameo for the tesla tank. 
1. Get a PNG file with the right palette settings by extracting it using the right palette setting: `OpenRA.Utility --png ttnkicon.shp temperat.pal`
1. Use Photoshop, [Paint.NET](http://www.getpaint.net), [GIMP](http://www.gimp.org/) (or any other program that uses the palette formats) to open the newly created ttnkicon.png and save the color table of the picture or edit the PNG file right here. If you want to start from scratch be sure convert your PNG format to 8bit/channel, using the custom palette saved before otherwise the in-game result will be pixel garbage.
1. `OpenRA.Utility --shp YourPNGfile.png 64` with 64 beeing the width of the cameo file

## How to read Dune 2000 DATA.R8
This is automated in `OpenRA.Mods.D2k/Widgets/Logic/D2kExtractGameFilesLogic.cs` and there are graphical tools like [Dune2k+ Toolkit](http://code.google.com/p/dune2000plusone/), but I am documenting this anyway. It currently only works with the Dune 2000 1.03 *.R8 files.

1. `OpenRA.Utility.exe --r8 DATA.R8 mods/d2k/bits/d2k.pal 206 457 "rifle" --infantry` will extract the rifleman. The numbers are the frame range to locate the images in the DATA.R8 (you have to adjust the path or copy it into OpenRA's main directory. It will be svfed as rifle.png and the parameter `--infantry` makes sure it calculates the offset values correctly (which is hardcoded into DATA.R8) and reorders the frames so that the units facing rotate counter-clockwise.
1. `OpenRA.Utility.exe --shp rifle.png 48` to convert this to rifle.shp.
1. This will still look ugly because Dune 2000 infantry animation still differ in frame order so use `OpenRA.Utility.exe --transpose rifle.shp 8 8 6 56 8 5 112 8 3 136 8 5` to fix this. Only infantry and the ornithopter require this step.

If you want to create a file for use with OpenRA tileset builder use `OpenRA.Utility.exe --r8 BLOXBASE.R8 mods/d2k/bits/d2k.pal 0 799 BASE --tileset` which will append all tiles in a 20x40 (with 32 pixel tile size) PNG.

# How to create a new tileset using OpenRA TilesetBuilder?
This one is a user-friendly GUI tool, but it is currently not distributed with a release ([issue 2316](https://github.com/OpenRA/OpenRA/issues/2316)) so you have to start [Compiling](Compiling) yourself. You need to edit `defaults.yaml` in the `OpenRA.Tilesetbuilder` folder if you don't want to edit Dune 2000 tilesets. Once done start `OpenRA.TilesetBuilder.exe` It will ask you for a palette (or extract it from the file itself) and a tile size. RA and CnC use 24 (default) while D2k uses 32. You can select tiles by keeping the mouse pressed and assign terrain types using the buttons on the left. Toggle the overlay in the main toolbar to see which is already marked. Click save to save a *.tsx XML file next to your .png file and export to find them in your `My Documents\OpenRA\Tilesets` folder together with the .yaml file required for OpenRA.