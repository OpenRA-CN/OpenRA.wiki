This is the **changelog for the development branch**, not the [changelog for the current stable release](https://github.com/OpenRA/OpenRA/wiki/Changelog). Archived changelogs from previous releases can be found on the [historical changelogs](https://github.com/OpenRA/OpenRA/wiki/Historical-Changelogs) page.

**Next**
-------

**General Improvements**
-------------------------
* Fixed an issue that could prevent infantry from moving into range to attack a target. [[#13620](https://github.com/OpenRA/OpenRA/pull/13620)]
* Fixed issues with unit pathfinding when moving to a repair depot rally point. [[#13093](https://github.com/OpenRA/OpenRA/pull/13093)]
* Fixed faction-specific support powers not being enabled by the "Build Everything" cheat. [[#12859](https://github.com/OpenRA/OpenRA/pull/12859)]
* Fixed several issues with queued unit orders. [[#13508](https://github.com/OpenRA/OpenRA/pull/13508), [#13528](https://github.com/OpenRA/OpenRA/pull/13528)]
* Fixed a visual gitch when using the repair cursor on damaged units. [[#13181](https://github.com/OpenRA/OpenRA/pull/13181)]
* Fixed several issues with mouse and hotkey scrolling. [[#13096](https://github.com/OpenRA/OpenRA/pull/13096), [#13115](https://github.com/OpenRA/OpenRA/pull/13115), [#13310](https://github.com/OpenRA/OpenRA/pull/13310)]
* Fixed duplicated AI names when multiple of the same type are in a game. [[#13232](https://github.com/OpenRA/OpenRA/pull/13232)]
* Fixed an issue that could prevent the "quick install" assets from being extracted on non-english locales. [[#13573](https://github.com/OpenRA/OpenRA/pull/13573)]
* Fixed multiplayer games starting automatically with only one player when the game admin switches to a spectator slot. [[#13271](https://github.com/OpenRA/OpenRA/pull/13271)]
* Fixed an issue that could reset a player's color when switching slots in the lobby. [[#13201](https://github.com/OpenRA/OpenRA/pull/13201)]
* Fixed the screenshot hotkey not working in menus. [[#13186](https://github.com/OpenRA/OpenRA/pull/13186)]
* Fixed "Connection Failed" errors when connecting to a server hosting a map with invalid custom rules. [[#12976](https://github.com/OpenRA/OpenRA/pull/12976)]
* Fixed several issues with the global chat UI and behaviour. [[#12971](https://github.com/OpenRA/OpenRA/pull/12971), [#13185](https://github.com/OpenRA/OpenRA/pull/13185)]
* Fixed inconsistent message prefixes for system messages in the game chat. [[#12974](https://github.com/OpenRA/OpenRA/pull/12974)]
* Fixed several visual glitches related to tooltips. [[#13005](https://github.com/OpenRA/OpenRA/pull/13005), [#13365](https://github.com/OpenRA/OpenRA/pull/13365), [#13409](https://github.com/OpenRA/OpenRA/pull/13409), [#13541](https://github.com/OpenRA/OpenRA/pull/13541), [#13602](https://github.com/OpenRA/OpenRA/pull/13602)]
[#13535](https://github.com/OpenRA/OpenRA/pull/13535), [#13521](https://github.com/OpenRA/OpenRA/pull/13521)]
* Added detection of LAN games to the multiplayer server list. [[#13132](https://github.com/OpenRA/OpenRA/pull/13132), [#13351](https://github.com/OpenRA/OpenRA/pull/13351)]
* Added support for game admins changing the Team and Spawn of other players. [[#13002](https://github.com/OpenRA/OpenRA/pull/13002)]
* Added a new 'Scroll-zoom Modifier' option `None` for simpler/faster zooming. [[#13066](https://github.com/OpenRA/OpenRA/pull/13066)]
* Added new tooltips to the spectator production statistics. [[#13007](https://github.com/OpenRA/OpenRA/pull/13007)]
* Added the ability to install maps from the replay browser. [[#13233](https://github.com/OpenRA/OpenRA/pull/13233)]
* Improved the ordering of games in the multiplayer server list. [[#12973](https://github.com/OpenRA/OpenRA/pull/12973), [#13413](https://github.com/OpenRA/OpenRA/pull/13413)]
* Improved in-game performance and memory usage. [[#13502](https://github.com/OpenRA/OpenRA/pull/13502), [#13461](https://github.com/OpenRA/OpenRA/pull/13461), [#13485](https://github.com/OpenRA/OpenRA/pull/13485), [#13527](https://github.com/OpenRA/OpenRA/pull/13527), 
* Replaced the in-game mod chooser with OS-level shortcuts for each game. [[#13049](https://github.com/OpenRA/OpenRA/pull/13049), [#13172](https://github.com/OpenRA/OpenRA/pull/13172), [#13133](https://github.com/OpenRA/OpenRA/pull/13133), [#13380](https://github.com/OpenRA/OpenRA/pull/13380)]

**Gameplay Improvements**
-------------------------
* Added a unit command bar with buttons to issue common commands and change unit stances. [[#13263](https://github.com/OpenRA/OpenRA/pull/13263), [#13488](https://github.com/OpenRA/OpenRA/pull/13488), [#13548](https://github.com/OpenRA/OpenRA/pull/13548), [#13552](https://github.com/OpenRA/OpenRA/pull/13552), [#13593](https://github.com/OpenRA/OpenRA/pull/13593)]
* Improved unit targeting and damage calculations to account for the physical size of buildings. [[#13196](https://github.com/OpenRA/OpenRA/pull/13196), [#13448](https://github.com/OpenRA/OpenRA/pull/13448), [#13460](https://github.com/OpenRA/OpenRA/pull/13460), [#13495](https://github.com/OpenRA/OpenRA/pull/13495), [#13497](https://github.com/OpenRA/OpenRA/pull/13497), [#13529](https://github.com/OpenRA/OpenRA/pull/13529)]
  * Units will now fire at multiple locations on most structures.
  * Units that enter structures (commandos, spies, etc) no longer have to run to the middle of large structures.
* Changed the "Defend" stance to no longer automatically target non-combat structures. [[#13520](https://github.com/OpenRA/OpenRA/pull/13520), [#13542](https://github.com/OpenRA/OpenRA/pull/13542)]

**Red Alert**
-------------------------
* Fixed Rush AI building too many airfields and helipads. [[#13500](https://github.com/OpenRA/OpenRA/pull/13500)]
* Fixed ship wakes not animating. [[#13627](https://github.com/OpenRA/OpenRA/pull/13627)]
* Fixed helicopters not travelling to the closes helipad to reload. [[#13178](https://github.com/OpenRA/OpenRA/pull/13178)]
* Fixed the repair cursor not working for ships. [[#13104](https://github.com/OpenRA/OpenRA/pull/13104)]
* Fixed some code workarounds in allies05a. [[#12896](https://github.com/OpenRA/OpenRA/pull/12896)]
* Fixed black tile on template 438 of the desert tileset in the map editor. [[#13622](https://github.com/OpenRA/OpenRA/pull/13622)]
* Changed also setting the primary building when setting a rallypoint while holding the CTRL key. [[#12977](https://github.com/OpenRA/OpenRA/pull/12977)]
* Balance changes:
  * Added weapon strafing to the Yak. [[#13522](https://github.com/OpenRA/OpenRA/pull/13522)]

**Tiberian Dawn**
-------------------------
* Fixed helicopters not repairing on their helipad. [[#13388](https://github.com/OpenRA/OpenRA/pull/13388)]
* Balance changes: [[#13056](https://github.com/OpenRA/OpenRA/pull/13056), [#13139](https://github.com/OpenRA/OpenRA/pull/13139), [#13556](https://github.com/OpenRA/OpenRA/pull/13556), [#13636](https://github.com/OpenRA/OpenRA/pull/13636)]
  * Changed Commando target scan radius from 6 to 8 so it will fire at maximum range when attack moving.
  * Increased the flame infantry attack spread from 341 to 468.
  * Adjusted Airstrike damage versus non-defense structures to account for larger hit zones.
  * Orca damage increased from 25 to 28.
  * Apache ammo reload reduced from 200 to 40.
  * Apache ammo reload amount reduced from 10 to 1.
  * Sam now fires two missiles and does extra damage.
  * Sam range increase from 8c0 to 10c0.
  * Sam range limit from 9c614 to 12c0.
  * Humvee damag vs light increased from 50 to 55.
  * Crate can now spawn Viceroids.
  * Crate can now trigger an atomic explosion.
  * Crate veterancy level now gives general rank instead of stripe 1.

**Dune 2000**
-------------------------
* Fixed concrete slabs being visible on radar. [[#13537](https://github.com/OpenRA/OpenRA/pull/13537)]
* Fixed and improved several tileset issues in the map importer and map editor. [[#12784](https://github.com/OpenRA/OpenRA/pull/12784), [#13297](https://github.com/OpenRA/OpenRA/pull/13297)]
* Added new higher resolution mod logo. [[#13211](https://github.com/OpenRA/OpenRA/pull/13211)]
* Added campaign missions Ordos 2a, 2b, 3a, 3b and 4, Atreides 5, Harkonnen 3a, 3b and 4. [[#12880](https://github.com/OpenRA/OpenRA/pull/12880), [#13047](https://github.com/OpenRA/OpenRA/pull/13047), [#13063](https://github.com/OpenRA/OpenRA/pull/13063), [#12785](https://github.com/OpenRA/OpenRA/pull/12785), [#13118](https://github.com/OpenRA/OpenRA/pull/13118), [#13156](https://github.com/OpenRA/OpenRA/pull/13156), [#13259](https://github.com/OpenRA/OpenRA/pull/13259), [#13324](https://github.com/OpenRA/OpenRA/pull/13324), [#13377](https://github.com/OpenRA/OpenRA/pull/13377)]
* Added new maps from the original game: [[#12900](https://github.com/OpenRA/OpenRA/pull/12900), [#12904](https://github.com/OpenRA/OpenRA/pull/12904), [#12903](https://github.com/OpenRA/OpenRA/pull/12903), [#12901](https://github.com/OpenRA/OpenRA/pull/12901), [#12902](https://github.com/OpenRA/OpenRA/pull/12902), [#13395](https://github.com/OpenRA/OpenRA/pull/13395), [#13396](https://github.com/OpenRA/OpenRA/pull/13396), [#13397](https://github.com/OpenRA/OpenRA/pull/13397), [#13398](https://github.com/OpenRA/OpenRA/pull/13398)]
* Updated Habbanya Erg and Imperial Basin maps. [[#13399](https://github.com/OpenRA/OpenRA/pull/13399)]
* Balancing:
  * Changed airstrike damage to account for hit-shape changes. [[#13465](https://github.com/OpenRA/OpenRA/pull/13465)]
  * Units now reveal shroud for a short amount of time after they are killed. [[#12999](https://github.com/OpenRA/OpenRA/pull/12999)]

**Engine / Modding (Game logic)**
-------------------------
* Fixed contrails getting rendered between loading in and loading out position. [[#12882](https://github.com/OpenRA/OpenRA/pull/12882)]
* Fixed `GrantConditionOnPrerequisite` not refreshing when the actor's owner changes. [[#12981](https://github.com/OpenRA/OpenRA/pull/12981)]
* Fixed that actors could perform actions other than moving while inside a tunnel. [[#13149](https://github.com/OpenRA/OpenRA/pull/13149)]
* Fixed duplicate muzzle rendering. [[#13088](https://github.com/OpenRA/OpenRA/pull/13088)]
* Fixed `VeteranProductionIcons` overlay not being removed when the prerequisite is removed. [[#13117](https://github.com/OpenRA/OpenRA/pull/13117)]
* Fixed armaments blocking the use of other armaments in `AttackGarrisoned`. [[#13110](https://github.com/OpenRA/OpenRA/pull/13110)]
* Fixed that some traits implemented their own `INotifyCreated` instead of using the inherited one from their base trait. [[#13410](https://github.com/OpenRA/OpenRA/pull/13410)]
* Fixed harvesters harvesting resources from underground. [[#13160](https://github.com/OpenRA/OpenRA/pull/13160)]
* Fixed mobile units not returning to the ground layer when becoming idle. [[#13159](https://github.com/OpenRA/OpenRA/pull/13159)]
* Fixed `RangeMultiplier` regression. [[#13219](https://github.com/OpenRA/OpenRA/pull/13219)]
* Fixed isometric world coordinates to measure 1024 along the cell axes. [[#13253](https://github.com/OpenRA/OpenRA/pull/13253)]
* Fixed PNGLoader crash with palette containing less than 256 colors. [[#13391](https://github.com/OpenRA/OpenRA/pull/13391)]
* Fixed incomplete logging of yaml ruleset exceptions. [[#13372](https://github.com/OpenRA/OpenRA/pull/13372)]
* Fixed unit tests failing in some development environments. [[#13517](https://github.com/OpenRA/OpenRA/pull/13517)]
* Fixed a crash in `SpreadDamageWarhead` if `Range` or `Spread` is equal to or greater than `32c0`. [[#13645](https://github.com/OpenRA/OpenRA/pull/13645)]
* Fixed that helicopters with minimum weapon range of zero could hang the game under certain circumstances. [[#13608](https://github.com/OpenRA/OpenRA/pull/13608)]
* Fixed hit checking and improved debugging visuals. [[#13340](https://github.com/OpenRA/OpenRA/pull/13340)]
* Fixed that starting any mod resulted in a bogus exception in debug.log. [[#13367](https://github.com/OpenRA/OpenRA/pull/13367)]
* Fixed units uncloaking when selfhealing or receiving 0 (rounded down) damage. [[#12969](https://github.com/OpenRA/OpenRA/pull/12969)]
* Added `HitShape` trait, moved `Shape` from `Health` there and renamed it to `Type`. `HitShape` also houses targetable offsets. [[#13314](https://github.com/OpenRA/OpenRA/pull/13314)]
* Added `WithTurretedAttackAnimation` trait. [[#13143](https://github.com/OpenRA/OpenRA/pull/13143)]
* Added an `Offset` property to `SpawnActorOnDeath`. [[#13106](https://github.com/OpenRA/OpenRA/pull/13106)]
* Added a `RangeCircleMode` property to `RenderRangeCircle`. [[#13431](https://github.com/OpenRA/OpenRA/pull/13431)]
* Added a note about `EnemyWatcher` being required for `On(Player)Discovered`. [[#12989](https://github.com/OpenRA/OpenRA/pull/12989)]
* Added airburst support to `Bullet`. [[#12634](https://github.com/OpenRA/OpenRA/pull/12634)]
* Added `TerrainHeightAware` toggle to `Missile`, allowing to disable it in mods with flat terrain for better performance. [[#13628](https://github.com/OpenRA/OpenRA/pull/13628)]
* Added `TrackTarget` and `DamageDuration` properties to `TeslaZap`. [[#13475](https://github.com/OpenRA/OpenRA/pull/13475)]
* Added forward movement support to `GravityBomb`. [[#12606](https://github.com/OpenRA/OpenRA/pull/12606)]
* Added `ChangesTerrain` trait to allow map overlay actors to change the terrain type. [[#11774](https://github.com/OpenRA/OpenRA/pull/11774)]
* Added lint check and exception for when no player owns the world of a map. [[#13270](https://github.com/OpenRA/OpenRA/pull/13270)]
* Added support for customizing the `LightPaletteRotator` trait. [[#13161](https://github.com/OpenRA/OpenRA/pull/13161)]
* Added `StartBurstReport`, `AfterFireSound` and `AfterFireSoundDelay` to weapons. [[#13204](https://github.com/OpenRA/OpenRA/pull/13204), [#13292](https://github.com/OpenRA/OpenRA/pull/13292)]
* Added `RevealOnDeath` trait for revealing shroud after an actor dies. [[#12999](https://github.com/OpenRA/OpenRA/pull/12999)]
* Added `RevealDisguiseOn` field to the `Disguise` trait. [[#13214](https://github.com/OpenRA/OpenRA/pull/13214)]
* Added `LocalOrientation` field to the `WithVoxelBarrel` trait. [[#13293](https://github.com/OpenRA/OpenRA/pull/13293)]
* Added `KillCargo` and `FlashScreen` fields to `PortableChrono`. [[#13354](https://github.com/OpenRA/OpenRA/pull/13354)]
* Added more detailed error message when creating invalid frozen actors. [[#13155](https://github.com/OpenRA/OpenRA/pull/13155)]
* Added support for granting conditions on different actor stances. [[#13389](https://github.com/OpenRA/OpenRA/pull/13389)]
* Added `EnergyWall` trait for temporary barriers that cause damage when activated. [[#13025](https://github.com/OpenRA/OpenRA/pull/13025)]
* Added support for granting a condition while the make animation plays. [[#13025](https://github.com/OpenRA/OpenRA/pull/13025)]
* Added `Reject` field to `RejectsOrders` for blacklisting orders. [[#13202](https://github.com/OpenRA/OpenRA/pull/13202)]
* Added multiple sprite body support to animation traits. [[#13294](https://github.com/OpenRA/OpenRA/pull/13294), [#13350](https://github.com/OpenRA/OpenRA/pull/13350)]
* Added `AutoTargetPriority` trait for smarter `AutoTarget` logic. [[#13383](https://github.com/OpenRA/OpenRA/pull/13383)]
* Added `ForceDisplayAtGroundLevel` boolean to `CreateEffectWarhead`. [[#13456](https://github.com/OpenRA/OpenRA/pull/13456)]
* Added `GrantConditionOnBotOwner` trait to enable logic for AI-owned actors. [[#13382](https://github.com/OpenRA/OpenRA/pull/13382)]
* Added support for untargetable building cells. [[#13553](https://github.com/OpenRA/OpenRA/pull/13553)]
* Added weapon strafing support. [[#13522](https://github.com/OpenRA/OpenRA/pull/13522)]
* Added forwards compatibility to saved settings by keeping unknown settings. [[#13226](https://github.com/OpenRA/OpenRA/pull/13226)]
* Changed projectile/warhead victim scan radius auto-calculation to trigger on negative values, to allow disabling them with `0`. [[#13544](https://github.com/OpenRA/OpenRA/pull/13544)]
* Changed aircraft flying in circles to be considered idle. [[#13021](https://github.com/OpenRA/OpenRA/pull/13021)]
* Changed default `Scale` of `RenderVoxels` from 10 to 12 to give Westwood voxels their correct size. [[#13210](https://github.com/OpenRA/OpenRA/pull/13210)]
* Changed the `StartGame` method in `BlankLoadScreen` to be virtual, allowing mods to override it. [[#13402](https://github.com/OpenRA/OpenRA/pull/13402)]
* Changed the `GrantConditionOnDeploy.IsValidTerrain` method to be more flexible. [[#13519](https://github.com/OpenRA/OpenRA/pull/13519)]
* Improved Lua scripting documentation for `Reinforce` & `ReinforceWithTransport`. [[#12986](https://github.com/OpenRA/OpenRA/pull/12986)]
* Improved condition system. [[#13074](https://github.com/OpenRA/OpenRA/pull/13074), [#13134](https://github.com/OpenRA/OpenRA/pull/13134)]
* Improved `Transforms` logic. [[#12919](https://github.com/OpenRA/OpenRA/pull/12919)]
* Renamed `SupplyTruck` and `AcceptsSupplies` traits to `DeliversCash` and `AcceptsDeliveredCash`, respectively, while adding stance and type support. [[#13000](https://github.com/OpenRA/OpenRA/pull/13000)]
* Renamed and partially refactored `Bib` to `WithBuildingBib` and moved it to Mods.Cnc. [[#13561](https://github.com/OpenRA/OpenRA/pull/13561)]
* Removed the dead `ActorGroupProxy` trait. [[#12860](https://github.com/OpenRA/OpenRA/pull/12860)]
* Removed `ApplyToAllTargetablePositions` hack from `Rectangle` hit-shape. [[#13563](https://github.com/OpenRA/OpenRA/pull/13563)]
* Expanded line build logic with condition granting and segment features (see `LineBuild`, `GrantConditionOnLineBuildDirection`, `LineBuildSegmentExternalCondition`, & the [TS mod laser fence](https://github.com/OpenRA/OpenRA/pull/13025/commits/0ddb63111723db70e4fc77f51e7ff962539392f4)). [[#13025](https://github.com/OpenRA/OpenRA/pull/13025)]
* Disallowed attacking from tunnels and from underground. [[#12924](https://github.com/OpenRA/OpenRA/pull/12924)]
* Refactored `Building` footprint logic. [[#13561](https://github.com/OpenRA/OpenRA/pull/13561)]
* Refactored some logic to remove `IDisable` in favor of condition-based solutions (work in progress). [[#12955](https://github.com/OpenRA/OpenRA/pull/12955), [#12996](https://github.com/OpenRA/OpenRA/pull/12996)]
* Refactored `Building.Footprint` and replaced `FootprintUtils`. [[#13553](https://github.com/OpenRA/OpenRA/pull/13553)]
* Refactored `CreateEffectWarhead`s `ImpactTypes`. [[#13543](https://github.com/OpenRA/OpenRA/pull/13543)]
* Unhardcoded mod package loaders. [[#13223](https://github.com/OpenRA/OpenRA/pull/13223), [#13345](https://github.com/OpenRA/OpenRA/pull/13345), [#13347](https://github.com/OpenRA/OpenRA/pull/13347), [#13559](https://github.com/OpenRA/OpenRA/pull/13559)]
* Made the `IsCloseEnoughToBase` function virtual. [[#13381](https://github.com/OpenRA/OpenRA/pull/13381)]
* Made `SpawnActorOnDeath` & `Explodes` conditional. [[#13576](https://github.com/OpenRA/OpenRA/pull/13576), [#13342](https://github.com/OpenRA/OpenRA/pull/13342)]

**Map Editor**
-------------
* Fixed the value of the total resource display. [[#13318](https://github.com/OpenRA/OpenRA/pull/13318)]
* Added error dialogue if saving a map in the editor failed. [[#13150](https://github.com/OpenRA/OpenRA/pull/13150)]
* Added support for multiple terrain categories per template. [[#13339](https://github.com/OpenRA/OpenRA/pull/13339)]
* Added Actor Categories and Categories dropdown filter. [[#13353](https://github.com/OpenRA/OpenRA/pull/13353)]

**Packaging / Utilities / Mod Support**
-------------
* Added mod selection to the Windows game launcher script. [[#13033](https://github.com/OpenRA/OpenRA/pull/13033)]
* Added support for using the Windows game launcher script with parameters. [[#13116](https://github.com/OpenRA/OpenRA/pull/13116)]
* Added support for per-mod launchers on Windows. [[#12966](https://github.com/OpenRA/OpenRA/pull/12966)]
* Added a `VERSION` file to explicitly declare the engine version of the game. [[#13443](https://github.com/OpenRA/OpenRA/pull/13443)]
* Added pre-registration of mod metadata during Windows / .deb installation. [[#13539](https://github.com/OpenRA/OpenRA/pull/13539)]
* Added support for mods to customize the URLs used for ingame news, master server and map repository access. [[#13141](https://github.com/OpenRA/OpenRA/pull/13141)]
* Added ability to run Dune 2000, Tiberian Dawn, and Tiberian Sun from MonoDevelop / Xamarin Studio as alternate run configurations with Red Alert as the default run configuration. [[#12906](https://github.com/OpenRA/OpenRA/pull/12906)]
* Added ability to specify custom mod search paths for dedicated servers and utility commands using the `MOD_SEARCH_PATHS` environment variable. [[#12828](https://github.com/OpenRA/OpenRA/pull/12828)]
* Fixed a crash when using Support directory. [[#13525](https://github.com/OpenRA/OpenRA/pull/13525)]
* Fixed crash in yaml testing when the sprite image is `null`. [[#13466](https://github.com/OpenRA/OpenRA/pull/13466)]
* Overhauled launch-game.sh used for launching in OS X/Linux/POSIX systems. [[#12992](https://github.com/OpenRA/OpenRA/pull/12992)]
* Overhauled all packaging scripts. [[#13215](https://github.com/OpenRA/OpenRA/pull/13215)]
* Split install-core into finer grained targets for the mod template. [[#13612](https://github.com/OpenRA/OpenRA/pull/13612)]
* Moved code style checking to its own executable. [[#13611](https://github.com/OpenRA/OpenRA/pull/13611)]
* Improved the windows make and launcher scripts. [[#13359](https://github.com/OpenRA/OpenRA/pull/13359)]
* Improved compatibility with 3rd-party mod dlls on Windows. [[#13190](https://github.com/OpenRA/OpenRA/pull/13190)]
* Reworked zip (oramap) file loading/saving. [[#13344](https://github.com/OpenRA/OpenRA/pull/13344), [#13613](https://github.com/OpenRA/OpenRA/pull/13613)]
* Replaced the CURRENTENGINE description with OLDENGINE for upgrading. [[#13531](https://github.com/OpenRA/OpenRA/pull/13531)]
* Removed support for loading .oramod files, and loading mods from the support directory. [[#13049](https://github.com/OpenRA/OpenRA/pull/13049)]
* Removed `.oramod` and `.orarep` file type handlers from Windows and Linux. [[#12909](https://github.com/OpenRA/OpenRA/pull/12909)]

Notes for downstream Linux packagers:
* The files generated by our `install-linux-*` Makefile targets have changed, including the launch scripts, application icons, and mime metadata.  If you modify or otherwise rely on the specific installed files then you will need to update your scripts.
* All OpenRA-based mods (including our default distribution) are expected to register themselves by writing a metadata file to `/var/games/openra/ModMetadata/` during installation.  Please note that this directory should not be writeable by regular users for security reasons (the metadata files define paths that are executed during mod-switches).  See our Debian [postinst](https://github.com/OpenRA/OpenRA/blob/eba930293a476f28273fe2b6ead90f89b8036fd0/packaging/linux/deb/DEBIAN/postinst) and [prerm](https://github.com/OpenRA/OpenRA/blob/eba930293a476f28273fe2b6ead90f89b8036fd0/packaging/linux/deb/DEBIAN/prerm) scripts for example usage.