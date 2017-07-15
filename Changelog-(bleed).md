This is the **changelog for the development branch**, not the [changelog for the current stable release](https://github.com/OpenRA/OpenRA/wiki/Changelog). Archived changelogs from previous releases can be found on the [historical changelogs](https://github.com/OpenRA/OpenRA/wiki/Historical-Changelogs) page.

**Next**
-------

**General Improvements**
-------------------------
* Fixed the "Build Everything" cheat not enabling faction-specific support powers. [[#12859](https://github.com/OpenRA/OpenRA/pull/12859)]
* Fixed that infantry sometimes did not move close enough to shoot. [[#13620](https://github.com/OpenRA/OpenRA/pull/13620)]
* Fixed units uncloaking when selfhealing or receiving 0 (rounded down) damage. [[#12969](https://github.com/OpenRA/OpenRA/pull/12969)]
* Fixed pathfinding when units leave a repair depot. [[#13093](https://github.com/OpenRA/OpenRA/pull/13093)]
* Fixed bridge repairing not working as a queued order. [[#13508](https://github.com/OpenRA/OpenRA/pull/13508)]
* Fixed move not working as a queued order when combined with other commands. [[#13528](https://github.com/OpenRA/OpenRA/pull/13528)]
* Fixed games starting with only one player when the server admin is a spectator. [[#13271](https://github.com/OpenRA/OpenRA/pull/13271)]
* Fixed an issue that could prevent downloaded asset installation on non-english locales. [[#13573](https://github.com/OpenRA/OpenRA/pull/13573)]
* Added a unit command bar to issue common commands and change unit stances. [[#13488](https://github.com/OpenRA/OpenRA/pull/13488), [#13548](https://github.com/OpenRA/OpenRA/pull/13548), [#13552](https://github.com/OpenRA/OpenRA/pull/13552), [#13593](https://github.com/OpenRA/OpenRA/pull/13593)]
* Changed structure hit-boxes to reflect their size and allow units to fire on multiple locations. [[#13196](https://github.com/OpenRA/OpenRA/pull/13196), [#13448](https://github.com/OpenRA/OpenRA/pull/13448), [#13460](https://github.com/OpenRA/OpenRA/pull/13460), [#13497](https://github.com/OpenRA/OpenRA/pull/13497), [#13529](https://github.com/OpenRA/OpenRA/pull/13529)]
* Changed units entering buildings to go to the closest point of the building, not the middle, lessening their chances of being crushed. [[#13495](https://github.com/OpenRA/OpenRA/pull/13495)].
* Changed the "Defend" stance so that units will no longer automatically target non-defense structures. [[#13520](https://github.com/OpenRA/OpenRA/pull/13520), [#13542](https://github.com/OpenRA/OpenRA/pull/13542)]
* Improved in-game performance and memory usage. [[#13502](https://github.com/OpenRA/OpenRA/pull/13502), [#13461](https://github.com/OpenRA/OpenRA/pull/13461), [#13485](https://github.com/OpenRA/OpenRA/pull/13485), [#13527](https://github.com/OpenRA/OpenRA/pull/13527), [#13535](https://github.com/OpenRA/OpenRA/pull/13535), [#13521](https://github.com/OpenRA/OpenRA/pull/13521)]

**UI Improvements**
-------------------------
* Fixed an issue that could reset a player's color when switching slots in the lobby. [[#13201](https://github.com/OpenRA/OpenRA/pull/13201)]
* Fixed repair cursor visual feedback target where repair facility was flashing instead. [[#13181](https://github.com/OpenRA/OpenRA/pull/13181)]
* Fixed that middle-mouse-button scrolling could move in the wrong direction when close to map border. [[#13096](https://github.com/OpenRA/OpenRA/pull/13096)]
* Fixed that Joystick scrolling could get stuck. [[#13310](https://github.com/OpenRA/OpenRA/pull/13310)]
* Fixed that making screenshots in menu wasn't possible. [[#13186](https://github.com/OpenRA/OpenRA/pull/13186)]
* Fixed not being able to connect to a server with a map containing bogus custom rules. [[#12976](https://github.com/OpenRA/OpenRA/pull/12976)]
* Fixed several issues with the global chat. [[#13185](https://github.com/OpenRA/OpenRA/pull/13185)]
* Fixed that global chat name was reset when connecting. [[#12971](https://github.com/OpenRA/OpenRA/pull/12971)]
* Fixed scrolling keys getting stuck under certain circumstances. [[#13115](https://github.com/OpenRA/OpenRA/pull/13115)]
* Fixed flickering tooltips on the Slow game speed. [[#13365](https://github.com/OpenRA/OpenRA/pull/13365)]
* Fixed the server browser not displaying the current mod first. [[#13413](https://github.com/OpenRA/OpenRA/pull/13413)]
* Added automatic detection of multiplayer LAN games. [[#13132](https://github.com/OpenRA/OpenRA/pull/13132), [#13351](https://github.com/OpenRA/OpenRA/pull/13351)]
* Added numbering to AIs in-game if there is more than one of the same type. [[#13232](https://github.com/OpenRA/OpenRA/pull/13232)]
* Added tooltip to Lobby Map title. [[#13005](https://github.com/OpenRA/OpenRA/pull/13005)]
* Added new 'Scroll-zoom Modifier' option `None` for simpler/faster zooming. [[#13066](https://github.com/OpenRA/OpenRA/pull/13066)]
* Added tooltips to the production statistics. [[#13007](https://github.com/OpenRA/OpenRA/pull/13007)]
* Added support for installing maps from the replay browser. [[#13233](https://github.com/OpenRA/OpenRA/pull/13233)]
* Added forwards compatibility to saved settings by keeping unknown settings. [[#13226](https://github.com/OpenRA/OpenRA/pull/13226)]
* Changed all ingame message prefixes to be more consistent. [[#12974](https://github.com/OpenRA/OpenRA/pull/12974)]
* Changed also setting the primary building when setting a rallypoint while holding the CTRL key. [[#12977](https://github.com/OpenRA/OpenRA/pull/12977)]
* Changed the sort order of in-progress games in the multiplayer browser to ascending by play time. [[#12973](https://github.com/OpenRA/OpenRA/pull/12973)]
* Changed lobby so hosts can change Team and Spawn of any player. [[#13002](https://github.com/OpenRA/OpenRA/pull/13002)]
* Changed tooltips for unoccupied spawnpoints in the replay browser to be disabled. [[#13409](https://github.com/OpenRA/OpenRA/pull/13409)]
* Improved lobby faction tooltips. [[#13541](https://github.com/OpenRA/OpenRA/pull/13541), [#13602](https://github.com/OpenRA/OpenRA/pull/13602)]
* Replaced the mod chooser with a dedicated content manager. [[#13049](https://github.com/OpenRA/OpenRA/pull/13049), [#13172](https://github.com/OpenRA/OpenRA/pull/13172), [#13133](https://github.com/OpenRA/OpenRA/pull/13133), [#13380](https://github.com/OpenRA/OpenRA/pull/13380)]
* Replaced the `Cycle Stances` hotkey (`Ctrl-Z`) with a set of dedicated hotkeys for each stance (`Alt-A` to `Alt-F` by default). [#13263](https://github.com/OpenRA/OpenRA/pull/13263)]

**Red Alert**
-------------------------
* Fixed Rush AI building redundant airfields and helipads. [[#13500](https://github.com/OpenRA/OpenRA/pull/13500)]
* Fixed ship wakes not animating. [[#13627](https://github.com/OpenRA/OpenRA/pull/13627)]
* Fixed that helicopters needing reload were not choosing the closest pad. [[#13178](https://github.com/OpenRA/OpenRA/pull/13178)]
* Added ship repairing to repair command cursor. [[#13104](https://github.com/OpenRA/OpenRA/pull/13104)]
* Added weapon strafing to the Yak. [[#13522](https://github.com/OpenRA/OpenRA/pull/13522)]
* Removed some workarounds from allies05a. [[#12896](https://github.com/OpenRA/OpenRA/pull/12896)]
* Removed a black tile on template 438 of the desert tileset. [[#13622](https://github.com/OpenRA/OpenRA/pull/13622)]

**Tiberian Dawn**
-------------------------
* Fixed helicopters not being repaired on their helipad. [[#13388](https://github.com/OpenRA/OpenRA/pull/13388)]
* Several balance changes: [[#13056](https://github.com/OpenRA/OpenRA/pull/13056), [#13139](https://github.com/OpenRA/OpenRA/pull/13139), [#13556](https://github.com/OpenRA/OpenRA/pull/13556), [#13636](https://github.com/OpenRA/OpenRA/pull/13636)]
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
* Fixed that concrete was visible on radar. [[#13537](https://github.com/OpenRA/OpenRA/pull/13537)]
* Added missing tiles to arrakis.yaml, fixed some tiles and map editor categories and fixed the map import. [[#12784](https://github.com/OpenRA/OpenRA/pull/12784), [#13297](https://github.com/OpenRA/OpenRA/pull/13297)]
* Added campaign missions Ordos 2a, 2b, 3a, 3b and 4, Atreides 5, Harkonnen 3a, 3b and 4. [[#12880](https://github.com/OpenRA/OpenRA/pull/12880), [#13047](https://github.com/OpenRA/OpenRA/pull/13047), [#13063](https://github.com/OpenRA/OpenRA/pull/13063), [#12785](https://github.com/OpenRA/OpenRA/pull/12785), [#13118](https://github.com/OpenRA/OpenRA/pull/13118), [#13156](https://github.com/OpenRA/OpenRA/pull/13156), [#13259](https://github.com/OpenRA/OpenRA/pull/13259), [#13324](https://github.com/OpenRA/OpenRA/pull/13324), [#13377](https://github.com/OpenRA/OpenRA/pull/13377)]
* Added new maps from the original game: [[#12900](https://github.com/OpenRA/OpenRA/pull/12900), [#12904](https://github.com/OpenRA/OpenRA/pull/12904), [#12903](https://github.com/OpenRA/OpenRA/pull/12903), [#12901](https://github.com/OpenRA/OpenRA/pull/12901), [#12902](https://github.com/OpenRA/OpenRA/pull/12902), [#13395](https://github.com/OpenRA/OpenRA/pull/13395), [#13396](https://github.com/OpenRA/OpenRA/pull/13396), [#13397](https://github.com/OpenRA/OpenRA/pull/13397), [#13398](https://github.com/OpenRA/OpenRA/pull/13398)]
* Updated Habbanya Erg and Imperial Basin maps. [[#13399](https://github.com/OpenRA/OpenRA/pull/13399)]
* Changed all units to reveal shroud for a short amount of time after they are killed. [[#12999](https://github.com/OpenRA/OpenRA/pull/12999)]
* Updated the mods' logo and icons. [[#13211](https://github.com/OpenRA/OpenRA/pull/13211)]
* Balancing:
  * Changed airstrike damage to account for hit-shape changes. [[#13465](https://github.com/OpenRA/OpenRA/pull/13465)]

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