This is the changelog for the **upcoming stable release**. The [[changelog for the development branch|Changelog (bleed)]] can be found separately.  Additionally, changes from earlier releases can be found on the [historical changelogs](https://github.com/OpenRA/OpenRA/wiki/Historical-Changelogs) page.

**Playtest 20170930**
-------

**General Improvements**
-------
* Fixed global chat history timestamps resetting on rejoining servers and game ending. [[#14072](https://github.com/OpenRA/OpenRA/pull/14072)]
* Fixed some issues with AttackMove and AssaultMove. [[#14070](https://github.com/OpenRA/OpenRA/pull/14070)]
* Fixed in-game map installation on Windows and Linux. [[#14075](https://github.com/OpenRA/OpenRA/pull/14075)]

**Red Alert**
-------
* Added minelayer deployment to command bar plus some related fixes. [[#14074](https://github.com/OpenRA/OpenRA/pull/14074)]


**Playtest 20170923**
-------

**General Improvements**
------------------------
* Added "Assault Move" modifier (Ctrl) to attack move. [[#14010](https://github.com/OpenRA/OpenRA/pull/14010)]
* Fixed mouse pointer not being centered on buildings during placement. [[#14006](https://github.com/OpenRA/OpenRA/pull/14006)]
* Fixed music randomly stopping. [[#14017](https://github.com/OpenRA/OpenRA/pull/14017)]
* Fixed cheats re-enabling `OneShot` support powers. [[#14042](https://github.com/OpenRA/OpenRA/pull/14042)]

**Red Alert**
-------------------------
* Fixed water splashes appearing on bridges. [[#13990](https://github.com/OpenRA/OpenRA/pull/13990)]
* Fixed surface weapons damaging submerged submarines. [[#14058](https://github.com/OpenRA/OpenRA/pull/14058)]
* Fixed vehicles spawning infantry when killed. [[#14021](https://github.com/OpenRA/OpenRA/pull/14021)]
* Changed owner of all actors on Agenda from Creep to Neutral. [[#13972](https://github.com/OpenRA/OpenRA/pull/13972)]

**Dune 2000**
-------------------------
* Removed dummy support overlay (which caused pixel errors). [[#14007](https://github.com/OpenRA/OpenRA/pull/14007)]

**Packaging / Utilities**
-------------------------
* Always use noget to fetch dependencies. [[#14005](https://github.com/OpenRA/OpenRA/pull/14005)]


**Playtest 20170902**
-------

**General Improvements**
-------------------------
* Fixed a crash in the lobby if a player quits while the client tooltip is active. [[#13757](https://github.com/OpenRA/OpenRA/pull/13757)]
* Fixed some movement stuttering issues. [[#13830](https://github.com/OpenRA/OpenRA/pull/13830)]
* Fixed harvester docking activities getting lost under certain circumstances. [[#13714](https://github.com/OpenRA/OpenRA/pull/13714)]
* Fixed the UI getting stuck when hovering over it using middle mouse scrolling. [[#13812](https://github.com/OpenRA/OpenRA/pull/13812)]
* Fixed the map editor search fields never yielding focus, blocking Esc. [[#13965](https://github.com/OpenRA/OpenRA/pull/13965)]
* Fixed that dropdowns allowed scrolling the containing menu via mousewheel. [[#13921](https://github.com/OpenRA/OpenRA/pull/13921)]
* Fixed incorrect handling of move orders that are issued outside the map. [[#13715](https://github.com/OpenRA/OpenRA/pull/13715)]
* Fixed audio device names not being shown correctly. [[#13621](https://github.com/OpenRA/OpenRA/pull/13621)]
* Fixed aircraft leaving their ordered location in some situations. [[#13814](https://github.com/OpenRA/OpenRA/pull/13814)]
* Added a `ViewportEdgeScrollMargin` settings entry to improve use on touch screens. [[#13815](https://github.com/OpenRA/OpenRA/pull/13815)]
* Added 64/32 bit OpenRA process check to sysinfo. [[#13859](https://github.com/OpenRA/OpenRA/pull/13859)]
* Changed command bar buttons to not play the click sound when activated using a hotkey. [[#13782](https://github.com/OpenRA/OpenRA/pull/13782)]
* Changed default observer/replay setting to 'All players' if shroud is disabled. [[#13927](https://github.com/OpenRA/OpenRA/pull/13927)]
* Changed Attack-move and Guard command bar buttons to remove toggling and allow holding to reactivate. [[#13807](https://github.com/OpenRA/OpenRA/pull/13807)]

**Red Alert**
-------------------------
* Fixed bots being enabled on Poland Raid (they were supposed to be disabled for performance reasons). [[#13696](https://github.com/OpenRA/OpenRA/pull/13696)]
* Fixed MAD Tanks and Demo Trucks not deploying using the command bar button. [[#13700](https://github.com/OpenRA/OpenRA/pull/13700)]
* Fixed ammo boxes causing errors (because of duplicate `Targetable` values). [[#13758](https://github.com/OpenRA/OpenRA/pull/13758)]
* Fixed the Aftermath expansion installer metadata for Linux. [[#13760](https://github.com/OpenRA/OpenRA/pull/13760)]
* Fixed explosion effects on trees and other map actors. [[#13693](https://github.com/OpenRA/OpenRA/pull/13693), [#13961](https://github.com/OpenRA/OpenRA/pull/13961)]
* Fixed the SAM Site hitshape. [[#13738](https://github.com/OpenRA/OpenRA/pull/13738)]
* Fixed the SAM Site firing offset. [[#13808](https://github.com/OpenRA/OpenRA/pull/13808)]
* Fixed ground units being able to stay on a water tile (tile 409). [[#13786](https://github.com/OpenRA/OpenRA/pull/13786)]
* Fixed editor category of interior tile 384 (wall corner). [[#13792](https://github.com/OpenRA/OpenRA/pull/13792)]
* Fixed issues with mission scripts. [[#13819](https://github.com/OpenRA/OpenRA/pull/13819)]
* Fixed stances not being available on MiG and Yak. [[#13695](https://github.com/OpenRA/OpenRA/pull/13695)]
* Improved APC and Jeep muzzle offsets. [[#13957](https://github.com/OpenRA/OpenRA/pull/13957)]
* Changed landed aircraft to explode directly (instead of spawning a husk which then explodes). [[#13891](https://github.com/OpenRA/OpenRA/pull/13891)]
* Removed misplaced ore on Dual Cold Front. [[#13887](https://github.com/OpenRA/OpenRA/pull/13887)]
* Removed a misplaced ore mine on Opposite Force. [[#13958](https://github.com/OpenRA/OpenRA/pull/13958)]
* Added back MiGs on shellmap. [[#13909](https://github.com/OpenRA/OpenRA/pull/13909)]
* Added 2-player map 'Agenda' and updated 'Great Sahara 2'. [[#13828](https://github.com/OpenRA/OpenRA/pull/13828)]
* Balance:
  * Changed Silo and Kennel build Adjacency back to 2 cells. [[#13680](https://github.com/OpenRA/OpenRA/pull/13680)]
  * Fine-tuned some vision ranges, particularly versus generated gap. [[#13712](https://github.com/OpenRA/OpenRA/pull/13712), [#13878](https://github.com/OpenRA/OpenRA/pull/13878)]
  * Slightly re-increased Artillery damage versus infantry and buildings. [[#13877](https://github.com/OpenRA/OpenRA/pull/13877)]
  * Several more balance adjustments (head [here](https://github.com/OpenRA/OpenRA/pull/13790) for details). [[#13790](https://github.com/OpenRA/OpenRA/pull/13790), [#13930](https://github.com/OpenRA/OpenRA/pull/13930)]

**Tiberian Dawn**
-------------------------
* Fixed the SAM Site hitshape. [[#13738](https://github.com/OpenRA/OpenRA/pull/13738)]
* Fixed some prerequisites not being displayed. [[#13789](https://github.com/OpenRA/OpenRA/pull/13789)]
* Added husk to Supply Truck. [[#13795](https://github.com/OpenRA/OpenRA/pull/13795)]
* Balance changes: [[#13764](https://github.com/OpenRA/OpenRA/pull/13764)]
  * Engineer movement speed reduced to 48 from 56.
  * Helicopter crash damage increased to 100 from 40.
  * Rocket infantry damage against no armor reduced to 20 from 30.
  * Orca damage against no armor reduced to 30 from 50.
  * Increased HP and added heavy armor type to bridges. [[#13776](https://github.com/OpenRA/OpenRA/pull/13776)]

**Dune 2000**
-------------------------
* Fixed minor UI artwork glitch. [[#13834](https://github.com/OpenRA/OpenRA/pull/13834)]
* Fixed that harvester husks were drawn under the refinery. [[#13875](https://github.com/OpenRA/OpenRA/pull/13875)]
* Fixed incorrect sonic tank damage. [[#13870](https://github.com/OpenRA/OpenRA/pull/13870)]

**Engine / Modding (Game logic)**
-------------------------
* Fixed `EjectOnDeath` ejecting pilots at ground level when `EjectOnGround` is false.[[#13892](https://github.com/OpenRA/OpenRA/pull/13892)]
* Fixed `LaunchSound` and `LaunchSpeechNotification` not functioning on `SpawnActorPower`. [[#13740](https://github.com/OpenRA/OpenRA/pull/13740)]
* Fixed buildings spawned from `SpawnActorOnDeath` not properly occupying `=` footprint cells. [[#13796](https://github.com/OpenRA/OpenRA/pull/13796)]
* Fixed actors not ignoring disabled armaments. [[#13856](https://github.com/OpenRA/OpenRA/pull/13856)]
* Fixed line-damage projectiles not damaging units along the cardinal directions. [[#13894](https://github.com/OpenRA/OpenRA/pull/13894)
* Added `SkipMakeAnimation` flag to `GrantConditionOnDeploy` and `Sellable` traits. [[#13822](https://github.com/OpenRA/OpenRA/pull/13822)] 
* Removed obsolete `TargetWhenIdle` and `TargetWhenDamaged` from `AutoTarget` (use stances instead). [[#13695](https://github.com/OpenRA/OpenRA/pull/13695)]
* Improved the exception message when a Bridge's DemolishWeapon cannot be found. [[#13691](https://github.com/OpenRA/OpenRA/pull/13691)]

**Packaging / Utilities**
-------------------------
* Fixed the windows installer not being .NET 4.5 compatible. [[#13833](https://github.com/OpenRA/OpenRA/pull/13833)]
* Fixed Linux appdata metadata not matching split mod launchers. [[#13914](https://github.com/OpenRA/OpenRA/pull/13914)]
* Added support for generating weapon documentation. [[#11913](https://github.com/OpenRA/OpenRA/pull/11913), [#13933](https://github.com/OpenRA/OpenRA/pull/13933)]
* Changed the minimum required Mono version on macOS to 4.6. [[#13838](https://github.com/OpenRA/OpenRA/pull/13838)]
* Changed dependency fetching to use curl instead of wget. [[#13897](https://github.com/OpenRA/OpenRA/pull/13897)]
* Updated BeaconLib to version 1.0.1. [[#13824](https://github.com/OpenRA/OpenRA/pull/13824)]

**Playtest 20170722**
-------

**General Improvements**
-------------------------
* Fixed an issue that could prevent infantry from moving into range to attack a target. [[#13620](https://github.com/OpenRA/OpenRA/pull/13620)]
* Fixed issues with unit pathfinding when moving to a repair depot rally point. [[#13093](https://github.com/OpenRA/OpenRA/pull/13093)]
* Fixed issues with Harvester resource claim logic. [[#13646](https://github.com/OpenRA/OpenRA/pull/13646)]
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
* Fixed not being able to launch a mod after installing the required content. [[#13665](https://github.com/OpenRA/OpenRA/pull/13665)]
* Added detection of LAN games to the multiplayer server list. [[#13132](https://github.com/OpenRA/OpenRA/pull/13132), [#13351](https://github.com/OpenRA/OpenRA/pull/13351)]
* Added support for game admins changing the Team and Spawn of other players. [[#13002](https://github.com/OpenRA/OpenRA/pull/13002)]
* Added a new 'Scroll-zoom Modifier' option `None` for simpler/faster zooming. [[#13066](https://github.com/OpenRA/OpenRA/pull/13066)]
* Added new tooltips to the spectator production statistics. [[#13007](https://github.com/OpenRA/OpenRA/pull/13007)]
* Added the ability to install maps from the replay browser. [[#13233](https://github.com/OpenRA/OpenRA/pull/13233)]
* Improved the ordering of games in the multiplayer server list. [[#12973](https://github.com/OpenRA/OpenRA/pull/12973), [#13413](https://github.com/OpenRA/OpenRA/pull/13413)]
* Improved in-game performance and memory usage. [[#13502](https://github.com/OpenRA/OpenRA/pull/13502), [#13461](https://github.com/OpenRA/OpenRA/pull/13461), [#13485](https://github.com/OpenRA/OpenRA/pull/13485), [#13527](https://github.com/OpenRA/OpenRA/pull/13527), 
[#13535](https://github.com/OpenRA/OpenRA/pull/13535), [#13521](https://github.com/OpenRA/OpenRA/pull/13521)]
* Replaced the in-game mod chooser with OS-level shortcuts for each game. [[#13049](https://github.com/OpenRA/OpenRA/pull/13049), [#13172](https://github.com/OpenRA/OpenRA/pull/13172), [#13133](https://github.com/OpenRA/OpenRA/pull/13133), [#13380](https://github.com/OpenRA/OpenRA/pull/13380)]

**Gameplay Improvements**
-------------------------
* Added a unit command bar with buttons to issue common commands and change unit stances. [[#13263](https://github.com/OpenRA/OpenRA/pull/13263), [#13488](https://github.com/OpenRA/OpenRA/pull/13488), [#13548](https://github.com/OpenRA/OpenRA/pull/13548), [#13552](https://github.com/OpenRA/OpenRA/pull/13552), [#13593](https://github.com/OpenRA/OpenRA/pull/13593)]
* Improved unit targeting and damage calculations to account for the physical size of buildings. [[#13196](https://github.com/OpenRA/OpenRA/pull/13196), [#13314](https://github.com/OpenRA/OpenRA/pull/13314), [#13340](https://github.com/OpenRA/OpenRA/pull/13340), [#13448](https://github.com/OpenRA/OpenRA/pull/13448), [#13460](https://github.com/OpenRA/OpenRA/pull/13460), [#13495](https://github.com/OpenRA/OpenRA/pull/13495), [#13497](https://github.com/OpenRA/OpenRA/pull/13497), [#13529](https://github.com/OpenRA/OpenRA/pull/13529), [#13553](https://github.com/OpenRA/OpenRA/pull/13553), [#13561](https://github.com/OpenRA/OpenRA/pull/13561), [#13563](https://github.com/OpenRA/OpenRA/pull/13563), [#13672](https://github.com/OpenRA/OpenRA/pull/13672)]
  * Units will now fire at multiple locations on most structures.
  * Units that enter structures (commandos, spies, etc) no longer have to run to the middle of large structures.
* Changed the "Defend" stance to no longer automatically target non-combat structures. [[#13520](https://github.com/OpenRA/OpenRA/pull/13520), [#13542](https://github.com/OpenRA/OpenRA/pull/13542)]

**Red Alert**
-------------------------
* Fixed Rush AI building too many airfields and helipads. [[#13500](https://github.com/OpenRA/OpenRA/pull/13500)]
* Fixed ship wakes not animating. [[#13627](https://github.com/OpenRA/OpenRA/pull/13627)]
* Fixed some pixels on Longbow and Chinook sprites not being remapped. [[#13640](https://github.com/OpenRA/OpenRA/pull/13640)]
* Fixed helicopters not travelling to the closes helipad to reload. [[#13178](https://github.com/OpenRA/OpenRA/pull/13178)]
* Fixed the repair cursor not working for ships. [[#13104](https://github.com/OpenRA/OpenRA/pull/13104)]
* Fixed some code workarounds in allies05a. [[#12896](https://github.com/OpenRA/OpenRA/pull/12896)]
* Fixed black tile on template 438 of the desert tileset in the map editor. [[#13622](https://github.com/OpenRA/OpenRA/pull/13622)]
* Fixed supply trucks being selected by the "Select all combat units" hotkey. [[#13668](https://github.com/OpenRA/OpenRA/pull/13668)]
* Changed also setting the primary building when setting a rallypoint while holding the CTRL key. [[#12977](https://github.com/OpenRA/OpenRA/pull/12977)]
* Reorganized the templates for desert beaches. [[#13644](https://github.com/OpenRA/OpenRA/pull/13644#issuecomment-315799169)]
* Tweaked performance by reducing harvester ore scan radius from order/last mined position. [[#13640](https://github.com/OpenRA/OpenRA/pull/13640)]
* Increased distance of how far helicopters move from helipad after reloading. [[#13640](https://github.com/OpenRA/OpenRA/pull/13640)]
* Balance changes: [[#13640](https://github.com/OpenRA/OpenRA/pull/13640), [#13643](https://github.com/OpenRA/OpenRA/pull/13643), [#13653](https://github.com/OpenRA/OpenRA/pull/13653)]
  * Silo - Stores 3k - Build Adjacency: 4c0, up from 2c0
  * Kennel - Build adjacency: 4c0, up from 2c0
  * Service Depot - 30% faster repair speed, add traversable cells
  * War Factory, Soviet Tech Center, Sub Pen, Naval Yard - vision range: 5c0, up from 4c0
  * Unified cloak detection range on all defenses - range: 6c0 (Turret -1, Tesla Coil -2)
  * Dog - HP: 18, up from 12
  * +1c0 vision range for Medium, Heavy and Mammoth Tank
  * Increased vision range while powered from 5c0 to 6c0 on Missile Silo
  * Reduced vision range down to 6c0 from 10c0 on Iron Curtain and Chronosphere
  * Power-down/low-power reduces vision range down to 5c0 from 10c0 on Radar Dome, Iron Curtain and Chronosphere
  * Camo. Pillbox – cost $700, down from $800 - HP 400, down from 450
  * Walls/Sandbag/Fence - No longer gives experience
  * Hospital – vision range 4, up from 3 - HP 800, down from 1000
  * Oil Derrick - vision range 4, up from 3 - HP 800, down from 1000
  * Civilian/Technician – vision range 3, up from 2
  * Adjusted Artillery, Parabomb, Cruiser, Missile Sub, ABomb and Nuke Truck damage vs Wood to account for larger building hit-shapes
  * Swapped Sub Pen and Naval Yard armor type from Light to Wood
  * Swapped Gap Generator 1000 HP Wood armor to 500 HP Heavy armor

**Tiberian Dawn**
-------------------------
* Fixed helicopters not repairing on their helipad. [[#13388](https://github.com/OpenRA/OpenRA/pull/13388)]
* Balance changes: [[#13056](https://github.com/OpenRA/OpenRA/pull/13056), [#13139](https://github.com/OpenRA/OpenRA/pull/13139), [#13556](https://github.com/OpenRA/OpenRA/pull/13556), [#13636](https://github.com/OpenRA/OpenRA/pull/13636), [#13231](https://github.com/OpenRA/OpenRA/pull/13231)]
  * Added Supply Truck vehicle for transferring funds between players.
  * Commando will now identify targets at its maximum weapon range.
  * Increased the Flamethrower infantry attack spread.
  * Adjusted Airstrike damage versus non-defense structures to account for larger hit zones.
  * Orca damage increased by 10%.
  * Apache reloading changed to reload individual shots instead of full clips.
  * SAM Site range and damage increased.
  * Humvee damage vs light armor increased by 10%.
  * Added "bad" crate effects: Spawn Visceroid and Atomic explosion.
  * Adjusted Veterancy crate effect to grant elite status.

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
* Fixed `VeteranProductionIcons` overlay not being removed when the prerequisite is removed. [[#13117](https://github.com/OpenRA/OpenRA/pull/13117)]
* Fixed several issues with subterranean unit and tunnel logic. [[#12924](https://github.com/OpenRA/OpenRA/pull/12924), [#13149](https://github.com/OpenRA/OpenRA/pull/13149), [#13159](https://github.com/OpenRA/OpenRA/pull/13159), [#13160](https://github.com/OpenRA/OpenRA/pull/13160, [#13511](https://github.com/OpenRA/OpenRA/pull/13511)]
* Fixed a visual glitch with duplicated muzzle rendering. [[#13088](https://github.com/OpenRA/OpenRA/pull/13088)]
* Fixed armaments blocking the use of other armaments in `AttackGarrisoned`. [[#13110](https://github.com/OpenRA/OpenRA/pull/13110)]
* Fixed `RangeMultiplier` not working as expected. [[#13219](https://github.com/OpenRA/OpenRA/pull/13219)]
* Fixed PNGLoader crash with palette containing less than 256 colors. [[#13391](https://github.com/OpenRA/OpenRA/pull/13391)]
* Fixed a crash in `SpreadDamageWarhead` if `Range` or `Spread` is equal to or greater than `32c0`. [[#13645](https://github.com/OpenRA/OpenRA/pull/13645)]
* Fixed a rare game hang related to Aircraft with minimum weapon range of zero. [[#13608](https://github.com/OpenRA/OpenRA/pull/13608)]
* Fixed that starting any mod resulted in a bogus exception in debug.log. [[#13367](https://github.com/OpenRA/OpenRA/pull/13367)]
* Fixed units uncloaking when selfhealing or receiving 0 (rounded down) damage. [[#12969](https://github.com/OpenRA/OpenRA/pull/12969)]
* Fixed unknown setting values being erased from settings.yaml. [[#13226](https://github.com/OpenRA/OpenRA/pull/13226)]
* Added support for mod-defined mod package formats. [[#13223](https://github.com/OpenRA/OpenRA/pull/13223), [#13344](https://github.com/OpenRA/OpenRA/pull/13344), [#13345](https://github.com/OpenRA/OpenRA/pull/13345), [#13347](https://github.com/OpenRA/OpenRA/pull/13347), [#13559](https://github.com/OpenRA/OpenRA/pull/13559), [#13613](https://github.com/OpenRA/OpenRA/pull/13613), [#13666](https://github.com/OpenRA/OpenRA/pull/13666)]
* Added `WithTurretedAttackAnimation` trait. [[#13143](https://github.com/OpenRA/OpenRA/pull/13143)]
* Added an `Offset` property to `SpawnActorOnDeath`. [[#13106](https://github.com/OpenRA/OpenRA/pull/13106)]
* Added `ChangesTerrain` trait to allow map overlay actors to change the terrain type. [[#11774](https://github.com/OpenRA/OpenRA/pull/11774)]
* Added `TimeStep` and index properties to `LightPaletteRotator`. [[#13161](https://github.com/OpenRA/OpenRA/pull/13161)]
* Added a `RangeCircleMode` property to `RenderRangeCircle`. [[#13431](https://github.com/OpenRA/OpenRA/pull/13431)]
* Added `RevealOnDeath` trait for revealing shroud after an actor dies. [[#12999](https://github.com/OpenRA/OpenRA/pull/12999)]
* Added `RevealDisguiseOn` field to the `Disguise` trait. [[#13214](https://github.com/OpenRA/OpenRA/pull/13214)]
* Added `LocalOrientation` field to the `WithVoxelBarrel` trait. [[#13293](https://github.com/OpenRA/OpenRA/pull/13293)]
* Added `KillCargo` and `FlashScreen` properties to `PortableChrono`. [[#13354](https://github.com/OpenRA/OpenRA/pull/13354)]
* Added support for granting conditions on different actor stances. [[#13389](https://github.com/OpenRA/OpenRA/pull/13389)]
* Added `EnergyWall` trait for temporary barriers that cause damage when activated. [[#13025](https://github.com/OpenRA/OpenRA/pull/13025)]
* Added support for granting a condition while the make animation plays. [[#13025](https://github.com/OpenRA/OpenRA/pull/13025)]
* Added `Reject` field to `RejectsOrders` for blacklisting orders. [[#13202](https://github.com/OpenRA/OpenRA/pull/13202)]
* Added multiple sprite body support to animation traits. [[#13294](https://github.com/OpenRA/OpenRA/pull/13294), [#13350](https://github.com/OpenRA/OpenRA/pull/13350)]
* Added `AutoTargetPriority` trait to enable smarter `AutoTarget` logic. [[#13383](https://github.com/OpenRA/OpenRA/pull/13383)]
* Added `ForceDisplayAtGroundLevel` boolean to `CreateEffectWarhead`. [[#13456](https://github.com/OpenRA/OpenRA/pull/13456)]
* Added `GrantConditionOnBotOwner` trait to enable logic for AI-owned actors. [[#13382](https://github.com/OpenRA/OpenRA/pull/13382)]
* Added support for untargetable building cells. [[#13553](https://github.com/OpenRA/OpenRA/pull/13553)]
* Added weapon strafing support. [[#13522](https://github.com/OpenRA/OpenRA/pull/13522)]
* Added airburst support to `Bullet`. [[#12634](https://github.com/OpenRA/OpenRA/pull/12634)]
* Added `TerrainHeightAware` toggle to `Missile` for performance on non-heightmap-aware mods. [[#13628](https://github.com/OpenRA/OpenRA/pull/13628)]
* Added `TrackTarget` and `DamageDuration` properties to `TeslaZap`. [[#13475](https://github.com/OpenRA/OpenRA/pull/13475)]
* Added forward movement support to `GravityBomb`. [[#12606](https://github.com/OpenRA/OpenRA/pull/12606)]
* Added `StartBurstReport`, `AfterFireSound` and `AfterFireSoundDelay` to weapons. [[#13204](https://github.com/OpenRA/OpenRA/pull/13204), [#13292](https://github.com/OpenRA/OpenRA/pull/13292)]
* Added condition support to `SpawnActorOnDeath`. [[#13576](https://github.com/OpenRA/OpenRA/pull/13576)]
* Added condition support to `Explodes`. [[#13342](https://github.com/OpenRA/OpenRA/pull/13342)]
* Added `ReloadArmamentsBar` trait to display armament reload progress. [[#13432](https://github.com/OpenRA/OpenRA/pull/13432)]
* Improved logging of yaml ruleset exceptions. [[#13372](https://github.com/OpenRA/OpenRA/pull/13372)]
* Improved error messages when creating invalid frozen actors. [[#13155](https://github.com/OpenRA/OpenRA/pull/13155)]
* Improved line build logic with condition granting and segment features (see `LineBuild`, `GrantConditionOnLineBuildDirection`, `LineBuildSegmentExternalCondition`). [[#13025](https://github.com/OpenRA/OpenRA/pull/13025)]
* Changed RectangularIsometric coordinates to measure 1024 world units along the cell axes instead of the screen axis. [[#13253](https://github.com/OpenRA/OpenRA/pull/13253)]
* Changed projectile/warhead victim scan radius auto-calculation to trigger on negative values, to allow disabling them with `0`. [[#13544](https://github.com/OpenRA/OpenRA/pull/13544)]
* Changed aircraft flying in circles to be considered idle. [[#13021](https://github.com/OpenRA/OpenRA/pull/13021)]
* Changed default `Scale` of `RenderVoxels` from 10 to 12 to give Westwood voxels their correct size. [[#13210](https://github.com/OpenRA/OpenRA/pull/13210)]
* Changed the `GrantConditionOnDeploy.IsValidTerrain` method to be more flexible. [[#13519](https://github.com/OpenRA/OpenRA/pull/13519)]
* Changed condition statement parser to require whitespace between variable names and tokens. [[#13134](https://github.com/OpenRA/OpenRA/pull/13134)]
* Changed `SupplyTruck` and `AcceptsSupplies` traits to `DeliversCash` and `AcceptsDeliveredCash`, respectively, while adding stance and type support. [[#13000](https://github.com/OpenRA/OpenRA/pull/13000)]
* Changed and partially refactored `Bib` to `WithBuildingBib`. [[#13561](https://github.com/OpenRA/OpenRA/pull/13561)]
* Refactored some logic to remove `IDisable` in favor of condition-based solutions (work in progress). [[#12955](https://github.com/OpenRA/OpenRA/pull/12955), [#12996](https://github.com/OpenRA/OpenRA/pull/12996)]
* Refactored `CreateEffectWarhead`s `ImpactTypes`. [[#13543](https://github.com/OpenRA/OpenRA/pull/13543)]

**Map Editor**
-------------
* Fixed incorrect reporting of the total resource display. [[#13318](https://github.com/OpenRA/OpenRA/pull/13318)]
* Added error dialogue when saving a map fails. [[#13150](https://github.com/OpenRA/OpenRA/pull/13150)]
* Added support for multiple terrain categories per template. [[#13339](https://github.com/OpenRA/OpenRA/pull/13339)]
* Added Actor Categories and Categories dropdown filter. [[#13353](https://github.com/OpenRA/OpenRA/pull/13353)]
* Added search fields to the template and actor lists. [[#13596](https://github.com/OpenRA/OpenRA/pull/13596)]

**Packaging / Utilities / Mod Support**
-------------
* Fixed unit tests failing in some development environments. [[#13517](https://github.com/OpenRA/OpenRA/pull/13517)]
* Fixed a crash when using a local/portable Support directory. [[#13525](https://github.com/OpenRA/OpenRA/pull/13525)]
* Fixed lint crash when a sprite image is `null`. [[#13466](https://github.com/OpenRA/OpenRA/pull/13466)]
* Added a `VERSION` file to explicitly declare the engine version of the game. [[#13443](https://github.com/OpenRA/OpenRA/pull/13443)]
* Added a utility command pre-register mod metadata during Windows / .deb installation. [[#13539](https://github.com/OpenRA/OpenRA/pull/13539)]
* Added lint check and exception for when no player owns the world of a map. [[#13270](https://github.com/OpenRA/OpenRA/pull/13270)]
* Added mod selection to the Windows game launcher script. [[#13033](https://github.com/OpenRA/OpenRA/pull/13033)]
* Added support for mods to customize the URLs used for ingame news, master server and map repository access. [[#13141](https://github.com/OpenRA/OpenRA/pull/13141)]
* Added ability to run Dune 2000, Tiberian Dawn, and Tiberian Sun from MonoDevelop / Xamarin Studio as alternate run configurations with Red Alert as the default run configuration. [[#12906](https://github.com/OpenRA/OpenRA/pull/12906)]
* Changed packaging and launch scripts to support OS-level mod launchers and the mod SDK. [[#12828](https://github.com/OpenRA/OpenRA/pull/12828), [#12992](https://github.com/OpenRA/OpenRA/pull/12992), [#12966](https://github.com/OpenRA/OpenRA/pull/12966), [#13116](https://github.com/OpenRA/OpenRA/pull/13116), [#13215](https://github.com/OpenRA/OpenRA/pull/13215), [#13612](https://github.com/OpenRA/OpenRA/pull/13612)]
* Moved code style checking to its own executable. [[#13611](https://github.com/OpenRA/OpenRA/pull/13611)]
* Improved the windows make and launcher scripts. [[#13359](https://github.com/OpenRA/OpenRA/pull/13359)]
* Improved compatibility with 3rd-party mod dlls on Windows. [[#13190](https://github.com/OpenRA/OpenRA/pull/13190)]
* Removed support for loading .oramod files, and loading mods from the support directory. [[#13049](https://github.com/OpenRA/OpenRA/pull/13049)]
* Removed `.oramod` and `.orarep` file type handlers from Windows and Linux. [[#12909](https://github.com/OpenRA/OpenRA/pull/12909)]

Notes for downstream Linux packagers:
* The files generated by our `install-linux-*` Makefile targets have changed, including the launch scripts, application icons, and mime metadata.  If you modify or otherwise rely on the specific installed files then you will need to update your scripts.
* All OpenRA-based mods (including our default distribution) are expected to register themselves for in-game mod switching by writing a metadata file to `/var/games/openra/ModMetadata/` during installation.  Please note that this directory should not be writeable by regular users for security reasons (the metadata files define paths that are executed during mod-switches).  See our Debian [postinst](https://github.com/OpenRA/OpenRA/blob/eba930293a476f28273fe2b6ead90f89b8036fd0/packaging/linux/deb/DEBIAN/postinst) and [prerm](https://github.com/OpenRA/OpenRA/blob/eba930293a476f28273fe2b6ead90f89b8036fd0/packaging/linux/deb/DEBIAN/prerm) scripts for example usage.