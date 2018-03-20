OpenRA is designed to be highly moddable. Both RA and C&C are implemented as mods on top of the core engine, and other mods can choose to use as much or as little of that functionality as they like. At the simplest, a mod may just contain some custom MiniYaml definitions. More complex mods may need to introduce some custom traits, which are written in a .NET language (we prefer C#) and compiled into a DLL. At the most complex end of the spectrum, it is possible to use the engine without any of the RA behavior, although this involves an incredible amount of work (reinventing combat, production, resource management etc).

Read the [Trait Documentation](Traits) to see what game rules are available and how they work.

## Running the game with a mod

Get started with a fresh mod template by downloading the [Mod SDK](https://github.com/OpenRA/OpenRAModSDK) and following the [getting started](https://github.com/OpenRA/OpenRAModSDK/wiki/Getting-Started) guide to create a copy of one of the default mods.  Use the scripts in the SDK to launch your mod, OpenRA.Utility, or the dedicated server.

## Mod Directory Layout

Each mod has a directory inside the `mods` directory in the SDK (or game) root. It is the name of this directory which is used when naming mods to load. Everything related to a particular mod is contained within this directory (with the possible exception of user maps, which can be loaded from other locations too.)

The only file which is _absolutely required_ for a mod is `mod.yaml`. This contains the manifest for the mod, which the engine will use to load all the other pieces you need. By convention, other things are placed in subdirectories of the mod directory:

* `rules` contains MiniYaml files describing how to assemble actors (units/buildings/etc)
* `maps` contains maps.
* `tilesets` contains MiniYaml files describing the various tilesets -- temperate, snow, etc.
* `chrome` contains MiniYaml files describing the UI chrome
* `uibits` contains various textures used by the chrome
* `bits` contains various loose in-game assets -- SHPs, etc.

Nothing forces you to lay out a mod this way, but it's easier if everything is consistent.

## Adding a faction to your mod

[Click here for the in depth guide](Adding-a-new-faction).

## Adding units
* [Adding sprite based (SHP) units](Creating-a-new-unit)
* [Adding 3D voxel (VXL) units](https://github.com/OpenRA/OpenRA/wiki/Adding-a-voxel-unit-ingame)

## Adding a new weapon

[Click here for a brief guide](Adding-a-new-weapon).
