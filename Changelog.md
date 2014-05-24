Next Release
------------

**General Improvements (all mods):**

*Gameplay changes:*
* Fixed unloading passengers moving unnecessarily far from their transport.
* Fixed the unload cursor sometimes being displayed for transports even when they were unable to unload.
* Fixed units staying selected and contributing to control groups when becoming cloaked or hidden in fog.
* Fixed the game sometimes crashing when deploying and activating the guard cursor at the same time.
* Fixed unit build time calculation (accounts for the current power state, not the power state when it was queued).
* Fixed a crash when connecting to a server with an unavailable map.
* Fixed walls not updating when neighboring sections were sold or destroyed.
* Fixed a bug where a player could queue production of multiple build-limited units. [#5188]
* Fixed a number of bugs related to the tech tree. [#5233]
* Fixed a crash when dead units are unloaded from a transport. [#5324]
* Fixed a crash when aircraft are ordered to a different airfield / helipad. [#5390]
* Fixed a glitch that prevented units on bridges from being targetable. [#5381]
* Fixed units retaliating against the support-power structures after being damaged by a support power. [#5329]
* Fixed Nuclear missile travel time to be independent of map size.
* Fixed units being unable to guard planes or helicopters.
* Fixed own/allied units blocking production exits.
* Added placeable beacons that highlight an area to allies and spectators (Hotkey: `F9`). [#4682, #4930, #5093]
* Added automatic beacons to support powers. [#4815, #4920, #4930, #4959]
* Added radar notifications for units or buildings under attack, and for beacon events.
* Added AttackMove and Guard abilities to Aircraft and Helicopters.
* Added cheat button to grow map resources.
* Adjusted default pause hotkey from `F9` (now used for beacons) to `F8`.
* Adjusted husks to be damageable (use force-fire to destroy them), and appear darkened (burnt) to distinguish them.
* Adjusted Support powers to reveal their target area (only) when they strike.

*In-game UI changes:*
* Fixed chat synchronization in replays.
* Fixed unclickable area on the right edge of the production palette.
* Added the Abort Mission Confirmation dialog to avoid miss-clicks. [#5180]
* Added `Ctrl+T` shortcut for selection of all units matching the types of the currently selected ones across the screen and map.
* Added a hotkey toggle for pixel doubling (default `.`) [#5142]
* Added an error dialog if the server connection is lost.
* Added a combined shroud view of every player to the replay viewer and spectator mode.
* Added playback speed controls to replays.
* Added a new cursor type for attacking targets that are out of range.
* Added a warning dialog when force starting a match.
* Improved the observer/replay view selector with teams, factions, player colors, and hotkeys.
* Improved chat scrolling behavior. [#5191]
* Adjusted the READY overlay to blink when a building is ready to place. [#5178]
* Adjusted unit order lines to display when a unit is selected.
* Removed health bars and selection boxes from walls.

*Main menu / Lobby changes:*
* The UI logic has been unified between TD and RA/D2K, allowing all mods to provide the same options.
* Fixed an issue where names would reset in the lobby. [#5115]
* Fixed a bug where a bot could be automatically added to maps that don't support them. [#5143]
* Added a new mod selection window, which now appears on the first game start.
* Added a Singleplayer menu that provides direct access to the missions and skirmishes vs bots.
* Added an Extras menu for miscellaneous extras to reduce clutter from the primary menu.
* Added a community news panel. [#5279]
* Added a preference for the (mousewheel / trackpad) scroll-panel scroll speed. [#5297]
* Added filters and file management to the replay browser. [#5215]
* Added animations to the color-picker preview image.
* Added a check for unsupported maps to the lobby. [#5353]
* Added the ability for admins to disable spectators from joining a multiplayer game.
* Added support for custom map previews in the lobby.  Map authors can include a map.png inside their oramap package.
* Improved spawn point selection in the lobby. [#5192]
* Improved chat scrolling behavior. [#5307]
* Improved the MP server browser to fetch unknown map details from the OpenRA content site.
* Improved the asset browser file list to sort names in alphabetical order.
* Moved the MP create game and direct connect buttons to the server browser window.

***Dune 2000:***
* Added the Atreides grenadier from the 1.06 patch.
* Added randomized tiles for Sand and Rock terrain.
* Added shroud by default (can be disabled via the lobby settings).
* Added shrapnel when buildings are destroyed.
* Added active animations for all structures. [#5119, #5124, #5134, #5138, #5373, #5376, #5393]
* Added the BLOXXMAS terrain tiles from the 1.06 patch.
* Added concrete plates and building weathering.
* Adjusted Saboteur to allow demolition of vehicles, but not walls.
* Adjusted Engineers to allow capturing of unit husks (which are repaired to 25% health).
* Improved turret rendering to integrate visually with walls.
* Removed the build radius restrictions.

**Red Alert:**
* Fixed Chronoshift to properly kill infantry cargo (fixed unbuildable tanya glitch).
* Fixed transparency glitches in the sniper icon.
* Fixed Spies having an enemy team-color health bar when disguised as a friendly unit.
* Fixed an issue where husks were hidden under the refinery bib. [#5306]
* Fixed ore mine artwork in the interior tileset. [#5316]
* Fixed spies not being removed from the minimap after they infiltrate a structure.
* Fixed Gem Mines having an incorrect land footprint.
* Fixed Gap generators spinning when disabled or low-power. [#5138]
* Fixed Shock Trooper tooltip having the incorrect unit name. [#5020]
* Added player colors to Engineers.
* Added more player color to the bottom edge of SAM sites. [#4909]
* Added dirt patches ("mini-bibs") under bib-less buildings.
* Added door open/closing animations to the naval transport.
* Added splash effect when aircraft crash into water. [#5346]
* Added additional terrain-specific artwork for the Allied Barracks and the Missile Silo.
* Added Phase Transport, an Allied high-tech infantry transport which can cloak. [#4855]
* Added cloak detection to Attack Dogs, Snipers, Mobile Radar Jammers, Camo Pillboxes, Phase Transports, Radar Domes, and Spy Planes. [#4855]
* Added Hijacker, a Soviet infantry unit with a vehicle hijacking ability.
* Added maps: Blitzkrieg, Burlesca, Seaside 2.
* Adjusted Tanya to allow demolition of bridges and vehicles, but not walls.
* Adjusted Mechanics to allow capturing of unit husks (which are repaired to 25% health).
* Adjusted Allied and Soviet factions to both build general-purpose mines, instead of AT and AP mines respectively. [#4827]
* Adjusted balancing of Mobile Flak (renamed from Flak truck), Mobile Radar Jammer, Mammoth Tank, Chrono Tank, AA Gun, SAM Site. [#4407, #4766, #4810, #4855, #4960, #5020, #5070, #5086, #5219]
* Adjusted AI names "Easy AI" to "Rush AI", "Hard AI" to "Turtle AI", and "Island Map AI" to "Naval AI". [#4613]
* Improved chinook rotor animation. [#4805]
* Improved explosions for several vehicles. [#5091]
* Improved infantry death sounds. [#5236, #5242]
* Improved the corners of the dialog borders.
* Improved attack-move mouse cursor.
* Improved Chrono tank ordering: tanks can be teleported in groups by holding SHIFT or ALT while issuing a move order.
* Removed maps: Battle Lake, Crossing the River, Doughnut Hole, Ice Woods, Island Hoppers (KOTH), Mad Scramble, Nishnekolymsk, Strip Mine, Free Coasts.
* Removed redundant AI types: "Test AI", "High-Tech AI", "Long-Range AI", "Tank AI". [#4613]
* Removed the hardcoded missions. These will be later reimplemented using lua.
* Replaced the previous shellmaps with a new lua-scripted version.

**Tiberian Dawn:**
* Fixed various glitches in the tilesets with passable cliffs and rocks. [#5289]
* Fixed helicopter reload behavior. [#5345]
* Fixed MCV not crushing infantry. [#5212]
* Fixed Chinook being unable to land on Tiberium, and improved rotor animation. [#4805]
* Fixed dinosaurs not being able to collect crates.
* Fixed Obelisk of Light charge animation and sound effects. [#4699, #4803]
* Fixed the cursors used for sabotaging and capturing buildings/units (they were swapped).
* Fixed tech structures counting towards victory/loss. [#5146]
* Fixed Comm. Center and Advanced Comm. Center radar dishes spinning during low power. [#5138]
* Improved infantry death sounds. [#5236, #5242]
* Improved tree footprints to allow unit movement through forests.
* Improved or replaced several mouse cursors.
* Adjusted Commando to allow demolition of bridges, but not walls.
* Adjusted Commando to no longer shoot (ineffectively) at vehicles or buildings. [#5063]
* Adjusted balance of most other units and structures to reduce the effectiveness of static defences, and more clearly define unit roles. [#4526, #4724, #5132, #5186, #5194, #5212, #5246, #5254, #5286]
* Adjusted Engineers to allow capturing of unit husks (which are repaired to 25% health).
* Renamed "Easy AI" to "Cabal", "Normal AI" to "Watson", and "Hard AI" to "HAL 9001". [#4613]
* Added dirt patches ("mini-bibs") under bib-less buildings.
* Added new maps:  Letters from Lexington, Pirates and Empires, White Acres, Year 501, Pressure, Profit Over People [#5275, #5407]

**Engine:**
* The contents of OpenRA.FileFormats.dll have been merged into OpenRA.Game.exe, and namespaces reorganized.
* Converted many traits properties to use world coordinates. OpenRA.Utility includes a command for automating the unit conversions (see [Upgrading mods to a new release](https://github.com/OpenRA/OpenRA/wiki/Upgrading-mods-to-a-new-release)).
* Added support for rectangular cells with forced perspective.
* Added initial support for Tmp(TS) sprites.
* Added GainsUnitUpgrades trait for leveling specific unit upgrades - firepower, armor, speed.
* Added support for crates to level up specific unit upgrades.
* Merged CrateDrop functionality into CrateSpawner.
* Added support to CrateSpawner for spawning multiple types of crates.
* Added a new Launch.Replay=$FILEPATH parameter for OpenRA.Game.exe to instantly start watching a *.rep file.
* Added HackyAI settings: ExcessPowerFactor, MinimumExcessPower, IdleBaseUnitsMaximum, RushAttackScanRadius, ProtectUnitScanRadius, RallyPointScanRadius. See the traits documentation for more information.
* Added HitAnimPalette trait for LaserZap projectiles. Laser hit animations can now specify individual palettes. Defaults to effect palette.
* Added RenderNameTag trait to show the player's name above an actor.
* Added ExplosionPalette and WaterExplosionPalette traits to Warheads to allow custom explosion palettes. Defaults to effect palette.
* Bullet, Missile and GravityBomb projectiles can now define a custom palette (see RA Torpedo weapon for reference).
* Fixed performance issues with units pathing to naval transports.
* Fixed unit moving to transports that have moved.
* Updated shroud-based traits to use world units.
* Renamed AttackTesla into AttackCharge and un-hardcoded initial charge delay and delay for additional charges.
* Updated RenderBuildingCharge so you can set a custom charge sequence name (default is active).
* Added IEffectiveOwner interface for traits/logic that temporarily alter an actor's apparent owner.
* Renamed Spy trait to Disguise, SpyToolTip trait to DisguiseToolTip, and RenderSpy trait to RenderDisguise.
* Overhauled the internal map management and preview generation code.
* Muzzleflash definitions have moved from WithMuzzleFlash to each Armament. Only one WithMuzzleFlash is now required per actor.
* Added an AttackGarrisoned trait that allows passengers to fire through a set of defined ports.
* Maps can define initial cargo for actors by adding "Cargo: actora, actorb, ..." to the actor reference.
* Modified Teleport activity to use the best/closest open cell to the target destination for teleports (for ChronoshiftPower this only applies on the return trip).
* Renamed ChronoshiftDeploy trait to PortableChrono.
* Added LineBuildNode trait to filter which structure(s) a LineBuild actor can be attached to.
* Fixed an exploit where you could add control groups on enemy units.
* Loading performance measurements are now written to perf.log. [#5184]
* New trait DeathSounds which makes it possible to disable, customize and play at actor position. [#5236]
* Added a [new lua interface](https://github.com/OpenRA/OpenRA/wiki/New-Lua-Interface) for scripted maps.  The previous interface is now deprecated. [#5190]
* SDL2 is now used for all platforms. SDL 1.2 and Cg support have been removed. [#5226]
* Replaced legacy Tao bindings with OpenTK derived bindings included in SDL2-CS. [#5248]
* Removed XQuartz dependency under OSX, fixing the long first-startup delay. [#5244]
* Many effects can now specify custom palettes. [#5125, #5137, #5185, #5217, #5218, #5238, #5329, #5392]
* Helicopters now automatically take off and move to their rallypoint after being repaired or rearmed. [#5250]
* The chat widget now accepts console commands. Type `/help` to show a list of them. [#5253]
* Improved caching of mod and map rules for significantly reduced load times. [#5234]
* Added support for tech levels as included in the original games. [#5280]

**Server:**
* Message of the day is now shared between all mods and a default motd.txt gets created in the user directory.

**Map Editor and OpenRA.Utility:**
* Fixed the editor flood fill tool on similar grass/snow/desert tiles.
* Moved legacy INI/MPR map import to OpenRA.Utility
* Added support for file globs to `OpenRA.Utility --shp` under windows. [#5266]
* Added an `--upgrade-mod` feature to upgrade the yaml of mods to the latest specifications.

**Build system and packages:**
* Removed portable install option from Windows installer as the game left without write access breaks content download and error log generation.
* Added HTML documentation to the Windows installer.
* Fixed broken FreeType 2 dependency for Fedora RPM.
* Added SDL 2 as a dependency for the RPM package.
* Added a counterpart to the Makefile for Windows users.  Run make.cmd to see options for compiling the source code.
* `make clean` will now remove the intermediate files created by MonoDevelop. [#5089, #5128]

**Mod / Custom map compatibility:**
* Altitude is no longer parsed from actor templates in maps. Specify CenterPosition instead.
* system.yaml has been split into four files for all mods: misc.yaml, ai.yaml, player.yaml and world.yaml.
* Run `OpenRA.Utility.exe --upgrade-mod <mod> 20131223` to automatically upgrade mod rules.
* Run `OpenRA.Utility.exe --upgrade-map <map path> 20131223` to automatically upgrade custom map rules.
* Mods must add `WithBuildingPlacedAnimation` or `WithBuildingPlacedOverlay` to restore the construction yard crane animation. [#5124]
* Mods must add the new `StartGameNotification` to restore the "battle control initialized" notification. [#4999]
* Added a new trait Demolishable for buildings to handle the C4 demolition.
* Mods that use custom TileSize must specify both width and height.
* If you spot black tiles in your Dune 2000 ARRAKIS maps, replace them with the remaining sand and rock tiles. Go to Map → Fix Open Areas to randomize them.
* The TestFile check in mod.yaml has been renamed to TestFiles (plural!) and now supports a comma-separated list of assets that are required to load the game.
* DisabledOverlay has been split from RenderBuilding. Use it together with RequiresPower and CanPowerDown for buildings or directly with Husk.
* Added support for custom map previews that replace the minimap in the game browser and lobby. Add map.png inside the map package.
* The UI definition files have changed. Refer to the RA or TD mod.yaml and adjust the ChromeLayout of your mod.yaml to match.
* A new cursor definition is required for "attackoutsiderange".
* Mods can now include a 96x96 logo.png for the mod selector.
* Mods can now include a 296x196 preview.png for the mod selector.

Changes from earlier releases can be found on the [[Historical Changelogs]] page.