Here are some informations, links, tutorials that you might need to know before starting the creation of a mod for OpenRA. 

# Installation
First of all, you must have installed OpenRA.
There are three kind of versions you might be interested in:
- the official release, always available from here: http://openra.net.
- the playtest (recommanded), which is a pre-compiled development version: http://openra.net/download/ 

More information about the installation can be found [here](https://github.com/OpenRA/OpenRA/wiki/Installation).

If you are a developer, you might also be interested in browsing these pages: 
- https://github.com/OpenRA/OpenRA/wiki/Branches-and-Releases
- https://github.com/OpenRA/OpenRA/wiki/Compiling
- https://github.com/OpenRA/OpenRA

IMPORTANT: Once you have installed OpenRA, make sure to install games contents too: [more information](https://github.com/OpenRA/OpenRA/wiki/Game-Content).



***
# Which tools (softwares) are needed to create a mod ?

**OpenRA.Editor** 
>OpenRA comes with a easy understandable map editor. With this tool you can create or edit maps that already exist. 
>- https://github.com/OpenRA/OpenRA/wiki/Mapping

**OpenRA Utility**
>  A command line tool that allows you to convert 8-bit PNGs with an indexed palette to SHP files.
>- https://github.com/OpenRA/OpenRA/wiki/Pixelart#how-to-use-openra-utility

**OpenRA TileSet Builder**
> This tool allows you to edit/create Tilesets.
>- http://www.sleipnirstuff.com/forum/viewtopic.php?f=83&p=280882
>- https://github.com/OpenRA/OpenRA/wiki/Pixelart#how-to-create-a-new-tileset-using-openra-tilesetbuilder

**SHP Viewer**
>This tool can preview your sprite in the way it will look in-game, with applying TS/RA2 shadows, turrets with offsets and custom color remaps. 
>- http://www.ppmsite.com/forum/viewtopic.php?t=28686 (download page)
>- https://github.com/katzsmile/OpenRA/tree/master/SHPViewer (source code)
>- https://github.com/OpenRA/OpenRA/issues/2532 (alternatives ?)

**OS SHP Builder**
> Description goes here
>- http://www.ppmsite.com/?go=shpbuilderinfo (download page)
>- http://www.ppmsite.com/forum/index.php?f=121 (support forum)
>- http://www.sleipnirstuff.com/forum/viewtopic.php?t=15980&highlight=shp (not compatible with RA1/TD)

**XCC Mixer**
>Many tools used to view/edit/convert game files.
>- http://xhp.xwis.net/ (Home page)
>- http://xhp.xwis.net/documents/guide_XCC_Mixer.html (Tutorial - how to use it)

**Palette tools**
>- http://randomselect.piiym.net/tools/ (ACT2PAL/PAL2ACT converters)
>- http://ra2.gamebanana.com/tools/3696 (OS Palette Editor)
>- http://www.selapa.net/swatchbooker/ (Swatch Booker)

**Voxel Section Editor III**
>Voxel Section Editor III (also known as VXLSE III) is an open source voxel creation and editing tool for Command & Conquer Tiberian Sun and Command & Conquer Red Alert 2 voxel files. 
>- http://www.ppmsite.com/?go=vxlseinfo 


***
# Tutorials

**Where to start? I am lost!**
>First of all, you can have a look at these pages:
>- https://github.com/OpenRA/OpenRA/wiki/Reverse-engineering
>- https://github.com/OpenRA/OpenRA/wiki/Modding%20Guide

**How to create a map? (with current graphics)**
>Just launch "OpenRA.Editor.exe" that is located in your game installation folder and follow this tutorial: 
>- https://github.com/OpenRA/OpenRA/wiki/Mapping

**How to modify current graphics (terrain tiles)?**
> **1. Make sure you have downloaded game contents (for ra, cnc, d2k).**

>After installing Openra and the 3 official mods (cnc, ra, d2k) you will find .mix files in your "C:\Users\yourusername\Documents\OpenRA\Content\ra\" folder. It seems they contain graphics of these mods. Note that you can't directly edit them, you have to extract/convert them to PNG files first.
>- https://github.com/OpenRA/OpenRA/wiki/Game%20Content

> **2. If you want to extract terrain tiles from the game, use OpenRA.Utility (the following command is an example):**
>
> `
> OpenRA.Utility.exe --tmp-png ra cliff01
> `

> **3. If you want to create a new tileset, check these pages:**
>- http://www.sleipnirstuff.com/forum/viewtopic.php?f=83&p=280882
>- http://content.open-ra.org/?p=detail&table=guides&id=407

**How to convert SHP to PNG files (for example, to edit units)?**
>To do this, you need OpenRA.Utility (command line only).
>- https://github.com/OpenRA/OpenRA/wiki/Pixelart#how-to-use-openra-utility
>
>Go to Start menu, and search for "cmd.exe". Run it. You'll notice a black terminal, it's an emulation of MS-DOS. There is no graphical interface yet. But don't worry, here is an example:
>Go to your OpenRA installation folder with:
> 
> `
> cd c:\program files\openra
> `
> 
> `
> openra.utility --extract ra temperat.pal && openra.utility --extract ra mig.shp && openra.utility --png mig.shp temperat.pal
> ` 
>
> This command will convert the MIG aircraft to the following files: mig.shp, mig.png and the temperat.pal (palette) file.

**Are there tutorials to help me create new units with 3DS MAX?**
>- https://github.com/OpenRA/OpenRA/wiki/Pixelart#converting-a-3d-infantry-model-to-sprites (infantry)
>- add here a tutorial for a vehicle for example

**How to set up the camera angle view correctly in 3DS MAX?**
>You can simply use one of these default .MAX scenes:
>- http://www.4shared.com/zip/msOdKEh1/aircraft_carrier.html
>- http://www.sleipnirstuff.com/forum/viewtopic.php?f=83&t=15123 (Raminator's default scene)

>Or you can also use this maxscript file (not tested):
>- http://www.2shared.com/file/NwbTyGSf/TDRA_SHP_TOOLS_0042ms.html

**How to correctly export frames of a unit created with 3DSMAX?**
>You can simply compile all rendered images with Sprite Sheet Packer:
>- http://spritesheetpacker.codeplex.com

>Alternatively, here are some maxscripts or plugins:
>- http://www.scriptspot.com/3ds-max/scripts/sprite-render-script (not tested)
>- http://www.scriptspot.com/3ds-max/scripts/sprite-sheet-renderer (not tested)

**How to deal with OpenRA palette files in Photoshop?**
>**ACT Files**
>- Open OpenRA and go to Assets Browser (enable it in Settings > Debug)
>- In the Assets Browser, load a unit and click SELECT TO PNG (to convert it) 
>- You'll find a new PNG image in your \My Documents\OpenRA\ folder 
>- Open this (PNG) image in Photoshop 
>- Go to Image - Mode - Color Table - Save the current palette as ACT file
>- Go to Swatch panel and choose "Replace Swatches"
>- Load the ACT file in your Swatches panel

>**PAL Files**

>Old Westwood games used different palette files (.PAL) than those used by Microsoft (the file type is the same but not compatible). That's why you get errors like "Could not load the color table because it is not a valid Microsoft palette file" when you try to use the .PAL palette file in Photoshop.

>So, I have tried several tools (converters) and it seems that the only one that supports Westwood palettes is ACT2PAL/PAL2ACT: http://randomselect.piiym.net/tools/

>You can test these .ACT files in your Photo Editing Software:
>- http://www.4shared.com/zip/42F3dCpn/RA_palette_files.html

**I need help editing the yaml file of my new vehicle**
>- http://www.sleipnirstuff.com/forum/viewtopic.php?f=83&p=278149#278149 (tank)
>- http://www.sleipnirstuff.com/forum/viewtopic.php?f=83&t=16262 (aircraft carrier)
>- https://github.com/OpenRA/OpenRA/wiki/Traits (complete documentation about Traits)

**Isn't there a tutorial for all the Photoshop steps?**
>In fact, you are not obliged to use the script from above, you can just import images from 3DSMAX and start editing them in Photoshop. Here is a step-by-step tutorial to help you:
>- https://github.com/OpenRA/OpenRA/wiki/Creation-of-a-new-unit-for-OpenRA-%28step-by-step%29

**How to import RA2 units (Voxel) to openra?**
>- http://www.sleipnirstuff.com/forum/viewtopic.php?f=82&p=281901#281901
>- http://openra-modding.tumblr.com/

**How can I change sound effects?**
>- http://www.sleipnirstuff.com/forum/viewtopic.php?f=83&t=16196



***
# Lexical

Before starting to create your mod, there are file formats you should know:

**AUD**
> AUD is a file extension for an audio file using AUD compression. AUD compression was created by Westwood Studios and is used in several computer games, including Command and Conquer and Red Alert. 
>- http://vladan.bato.net/cnc/aud3.txt (Audio file format)
>- http://www.sleipnirstuff.com/forum/viewtopic.php?f=83&t=16196 (how to change sound effects)

**BIN**
> Contains graphics for a map.
>- more links to come
>- more links to come

**FNT**
> Font file format used in Command&Conquer and Red Alert.
>- http://xhp.xwis.net/documents/ccfonts.txt
>- more links to come

**MIX** 
> MIX files are used to store other files, in the same way as ZIP files, but without compression. Used in Command&Conquer: Tiberian Dawn, Red Alert and Tiberian Sun. After installing OpenRA (and official mods), you will find .mix files in your "C:\Users\yourusername\Documents\OpenRA\Content\ra\" folder. Check out XCC Tools (below) if you want to edit these files.
>- https://github.com/OpenRA/OpenRA/wiki/Game%20Content
>- http://xhp.xwis.net/documents/MIX_Format.html
>- http://xhp.xwis.net/documents/cncmap1f.txt
>- http://xhp.xwis.net/documents/ccfiles4.txt
>- http://freecnc.org/dev/template-format/

**ORAMAP**
> OpenRA maps are created in a .oramap file extension, these files basically work as a .zip archive. Each map contains map.yaml, map.bin and several .shp files. The map.yaml contains basic information about the map.
>- https://github.com/OpenRA/OpenRA/wiki/Mapping

**PAL**
> OpenRA loads native RA/CnC palettes (.pal files) which are a list of 256 colors in the Westwood PAL format. If you plan to create new units, you will have to use the RA color palette in your Photo/Drawing Editing software.
>- https://github.com/OpenRA/OpenRA/wiki/Palettes-and-Remaps
>- http://freecnc.org/dev/pal-format/
>- http://www.sleipnirstuff.com/forum/viewtopic.php?f=83&p=279185 (palettes and Photoshop)
>- http://www.sleipnirstuff.com/forum/viewtopic.php?f=83&t=16176 (Tiberian Dawn and Red Alert Palette Files)
>- http://cnc-comm.com/community/index.php?action=downloads;sa=view;down=27 (useful palette files)

**R8, R16**
> File format used to store Dune2000 tilesets.
>- https://github.com/OpenRA/OpenRA/wiki/Pixelart
>- http://forum.dune2k.com/topic/18622-dune-2000-r8-r16-format-dune-2-pak-format/

**SNO**
> Seems to store tiles ? or some icons.. 
>- http://forums.revora.net/topic/52938-tmp-icon-handler/?hl=%2Bsno

**SHP**
>The .SHP files contain almost all the graphics : units, structures, trees, etc.
>- http://xhp.xwis.net/documents/ccfiles4.txt
>- https://raw.github.com/OpenRA/OpenRA/master/doc/shp%20dune%202.txt (Dune 2000 SHP file format)
>- http://www.sleipnirstuff.com/forum/viewtopic.php?f=83&t=15123 (SHP tools)

**TEM**
>It seems to be a file format that stores terrain images (not sure) 
>- link

**VXL**
> Tiberian Sun Voxel Animation Format
>- http://xhp.xwis.net/documents/VXL_Format.txt (Tiberian Sun voxel animation)
>- http://www.sleipnirstuff.com/forum/viewtopic.php?f=82&p=281901#281901 (Adding voxel support)
>- http://www.sleipnirstuff.com/forum/viewtopic.php?t=15327&highlight=isometry (Adding isometry)
>- [How to: import units from Red Alert 2 / TS to OpenRA](http://openra-modding.tumblr.com/)

**YAML**
> The map.yaml file contains basic information about the (.oramap) map file. 
>- https://github.com/OpenRA/OpenRA/wiki/Mapping
>- https://github.com/OpenRA/OpenRA/wiki/Trait-Documentation
>- https://github.com/OpenRA/OpenRA/wiki/Traits



***
# Resources (Graphics)
>- http://content.open-ra.org/
>- http://www.sleipnirstuff.com/forum/viewtopic.php?t=7114&highlight=explosion
>- http://www.sleipnirstuff.com/forum/viewtopic.php?t=7482&highlight=explosion
>- http://tinyurl.com/opengameart-org
>- http://www.reinerstilesets.de/2d-grafiken/2d-environment/


***
# Lacking ideas ?
>- https://github.com/OpenRA/OpenRA/wiki/Mapping-modding-Ideas


***
#Other links (from the modding community)
>- http://revora.net
>- http://www.ppmsite.com
>- http://d2kplus.com
>- http://www.moddb.com/games/openra
>- http://www.cncnz.com
-> http://www.cnclabs.com


***
# Credits
Thanks to all OpenRA developers.
Many documents where taken from the [XCC Home page](http://xhp.xwis.net/), thanks to Olaf van der Spek.