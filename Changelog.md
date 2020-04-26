This is the changelog for the **next stable release**. The [[changelog for the development branch|Changelog (bleed)]] can be found separately.  Additionally, changes from earlier releases can be found on the [historical changelogs](https://github.com/OpenRA/OpenRA/wiki/Historical-Changelogs) page.


**Playtest 20200426**
------------------------------

### General Improvements

* Add a "OpenGL Profile" setting and restored support for GL2.1. [[#17969](https://github.com/OpenRA/OpenRA/pull/17969)]

### Red Alert

* Fixed scripting issues in both allies06 missions. [[#17967](https://github.com/OpenRA/OpenRA/pull/17967)]

**Playtest 20200418**
------------------------------

### General Improvements

* Fixed several cases where units could stop on top of service depots. [[#17927](https://github.com/OpenRA/OpenRA/pull/17927)]
* Fixed issues with the lobby player color validation logic. [[#17925](https://github.com/OpenRA/OpenRA/pull/17925), [#17934](https://github.com/OpenRA/OpenRA/pull/17934)]
* Fixed map-specific factions remaining selected when changing the map. [[#17946](https://github.com/OpenRA/OpenRA/pull/17946)]

### Red Alert

* Fixed tile errors on the map "Pie of Animosity". [[#17890](https://github.com/OpenRA/OpenRA/pull/17890)]
* Fixed a desync crash caused by mine layers. [[#17921](https://github.com/OpenRA/OpenRA/pull/17921)]
* Fixed a graphical glitch with mine layers. [[#17955](https://github.com/OpenRA/OpenRA/pull/17955)]

### Tiberian Dawn

* Fixed issues with GDI08a, Nod07a and Nod07b. [[#17872](https://github.com/OpenRA/OpenRA/pull/17872), [#17880](https://github.com/OpenRA/OpenRA/pull/17880)]
* Added missing money crates to GDI05b, GDI08a, GDI09, Nod07a and Nod09. [[#17881](https://github.com/OpenRA/OpenRA/pull/17881)]

### Packaging & Dedicated Server

* Replaced the MaxMind GeoIP library with IP2Location. [[#17930](https://github.com/OpenRA/OpenRA/pull/17930)]
* Fixed unauthenticated users being able to glitch into auth-only servers. [[#17944](https://github.com/OpenRA/OpenRA/pull/17944)]

**Playtest 20200329**
-------------------------

### General Improvements

* Restored ability to configure RMB orders + RMB panning. [[#17805](https://github.com/OpenRA/OpenRA/pull/17805)]
* Fixed Move cursor not always showing with Classic control scheme. [[#17852](https://github.com/OpenRA/OpenRA/pull/17852)]
* Fixed aircraft not taking off properly without rallypoint path. [[#17776](https://github.com/OpenRA/OpenRA/pull/17776)]
* Fixed issues with infantry movement. [[#17773](https://github.com/OpenRA/OpenRA/pull/17773)]
* Fixed crash dialog "View Logs" button on macOS. [[#17775](https://github.com/OpenRA/OpenRA/pull/17775)]
* Fixed several UI related issues. [[#17798](https://github.com/OpenRA/OpenRA/pull/17798), [#17848](https://github.com/OpenRA/OpenRA/pull/17848), [#17806](https://github.com/OpenRA/OpenRA/pull/17806)]
* Fixed muting not working on macOS. [[#17807](https://github.com/OpenRA/OpenRA/pull/17807)]
* Fixed issues with the "Battlefield Viewport" option. [[#17845](https://github.com/OpenRA/OpenRA/pull/17845)]
* Fixed zoom related issues with the weather overlay. [[#17839](https://github.com/OpenRA/OpenRA/pull/17839)]
* Improved unit pathfinding. [[#17777](https://github.com/OpenRA/OpenRA/pull/17777)]

### Map Editor

* Fixed visual issues with visibility and actor filter dropdowns. [[#17854](https://github.com/OpenRA/OpenRA/pull/17854)]
* Fixed actors with no footprint leaving stale data when deleted. [[#17868](https://github.com/OpenRA/OpenRA/pull/17868)]

### Tiberian Dawn

* Added GDI 08a. [[#17085](https://github.com/OpenRA/OpenRA/pull/17085)]
* Added GDI 09. [[#17514](https://github.com/OpenRA/OpenRA/pull/17514)]
* Fixed misplaced version/"Loading" text on TD load screen after UI Scale change. [[#17841](https://github.com/OpenRA/OpenRA/pull/17841)]
* Fixed offsets of some player tab lobby bits. [[#17790](https://github.com/OpenRA/OpenRA/pull/17790)]
* Fixed traffic jam issues with the TD Airstrip landing area. [[#17849](https://github.com/OpenRA/OpenRA/pull/17849)]

### Dune 2000

* Added Ordos 6a. [[#17580](https://github.com/OpenRA/OpenRA/pull/17580)]
* Fixed spiceblooms not spawning when the overlaying spice was removed. [[#17813](https://github.com/OpenRA/OpenRA/pull/17813)]

### Red Alert

* Fixed minelayers leaking enemy mine positions through the fog. [[#17861](https://github.com/OpenRA/OpenRA/pull/17861)]
* Balance changes [[#17814](https://github.com/OpenRA/OpenRA/pull/17814)]:
  * Removed opportunity fire from aircraft.
  * Changed small-caliber weapons to instant hit.
  * Changed minelayers to not receive damage from exploding mines.
  * Increased MiG health from 7500 to 10000.
  * Increased Chinook health from 14000 to 20000.
  * Decreased Chrono Tank health from 45000 to 40000 and speed from 113 to 96.
  * Increased Phase Transport passenger count from 4 to 5.
  * Made Chrono Tank and Phase Transport weapons deal the same damage as Rocket Soldier weapons.
  * Increased Phase Transport reload time to 100.
  * Longbow anti-air changes:
    * Increased speed from 384 to 492.
    * Increased horizontal rate of turn from 10 to 25.
    * Increased the radius required to be entered before detonation from 0c298 to 0c596.
    * Decreased range from 5 to 4 cells.
  * Longbow anti-ground changes:
    * Decreased the burst amount from 4 to 2.
    * Decreased the burst delay from 14 to 7.

### Engine and Modding

* Fixed a bug and potential crash in sprite effect logic. [[#17851](https://github.com/OpenRA/OpenRA/pull/17851)]

**Playtest 20200303**
-------------------------

### General Improvements

* Added a "Battlefield Viewport" option to adjust the size of the gameplay viewport. [[#16996](https://github.com/OpenRA/OpenRA/pull/16996), [#17026](https://github.com/OpenRA/OpenRA/pull/17026), [#17095](https://github.com/OpenRA/OpenRA/pull/17095), [#17308](https://github.com/OpenRA/OpenRA/pull/17308), [#17431](https://github.com/OpenRA/OpenRA/pull/17431), [#17424](https://github.com/OpenRA/OpenRA/pull/17424), [#17467](https://github.com/OpenRA/OpenRA/pull/17467), [#17468](https://github.com/OpenRA/OpenRA/pull/17468), [#17465](https://github.com/OpenRA/OpenRA/pull/17465)]
* Added a "UI Scale option" to adjust the size of the sidebar and menu UI. [[#17509](https://github.com/OpenRA/OpenRA/pull/17509), [#17581](https://github.com/OpenRA/OpenRA/pull/17581), [#17511](https://github.com/OpenRA/OpenRA/pull/17511), [#17489](https://github.com/OpenRA/OpenRA/pull/17489), [#17732](https://github.com/OpenRA/OpenRA/pull/17732), [#17749](https://github.com/OpenRA/OpenRA/pull/17749)]
* Added/Fixed/Changed many parts of the settings menu:
  * Simplify and explain classic vs modern control schemes. [[#17586](https://github.com/OpenRA/OpenRA/pull/17586)]
  * Fixed cursor size option with hardware accelerated cursors. [[#17435](https://github.com/OpenRA/OpenRA/pull/17435)]
  * Added VSync and overhauled frame limiter options. [[#17439](https://github.com/OpenRA/OpenRA/pull/17439)]
  * Added Display selector for multi-monitor setups. [[#17648](https://github.com/OpenRA/OpenRA/pull/17648)]
  * Added a confirmation prompt for the settings panel reset. [[#17617](https://github.com/OpenRA/OpenRA/pull/17617)]
  * Added a setting to disable the default background music in menus. [[#17682](https://github.com/OpenRA/OpenRA/pull/17682)]
* Added an introduction dialog with the basic control and visual options. [[#17622](https://github.com/OpenRA/OpenRA/pull/17622)]
* Added high resolution UI artwork for players with HiDPI displays or larger UI scales. [[#17494](https://github.com/OpenRA/OpenRA/pull/17494), [#17495](https://github.com/OpenRA/OpenRA/pull/17495), [#17587](https://github.com/OpenRA/OpenRA/pull/17587), [#17504](https://github.com/OpenRA/OpenRA/pull/17504), [#17506](https://github.com/OpenRA/OpenRA/pull/17506), [#17604](https://github.com/OpenRA/OpenRA/pull/17604), [#17674](https://github.com/OpenRA/OpenRA/pull/17674), [#17715](https://github.com/OpenRA/OpenRA/pull/17715), [#17712](https://github.com/OpenRA/OpenRA/pull/17712), [#17669](https://github.com/OpenRA/OpenRA/pull/17669), [#17741](https://github.com/OpenRA/OpenRA/pull/17741)]
* Added automatic HiDPI detection for Linux. [[#17623](https://github.com/OpenRA/OpenRA/pull/17623)]
* Added a hotkey to cycle harvesters. [[#17482](https://github.com/OpenRA/OpenRA/pull/17482)]
* Added a hotkey to select the current production structure (Tab) and moved the hotkey to select the next production structure to Ctrl + Tab. [[#17490](https://github.com/OpenRA/OpenRA/pull/17490)] 
* Added support for queuing paths on production rallypoints (hold Shift when clicking), and hide the default rallypoint. [[#17021](https://github.com/OpenRA/OpenRA/pull/17021), [#17473](https://github.com/OpenRA/OpenRA/pull/17473), [#17462](https://github.com/OpenRA/OpenRA/pull/17462), [#17625](https://github.com/OpenRA/OpenRA/pull/17625)]
* Added support for queued MCV redeploy. [[#17615](https://github.com/OpenRA/OpenRA/pull/17615)]
* Added selection box colors to indicate when the "all" or "support" selection modes are active. [[#17365](https://github.com/OpenRA/OpenRA/pull/17365)]
* Added an "Army" tab in the spectator UI. [[#16709](https://github.com/OpenRA/OpenRA/pull/16709), [#17692](https://github.com/OpenRA/OpenRA/pull/17692)]
* Added an "Audio Muted" indicator to the player/spectator UI. [[#17696](https://github.com/OpenRA/OpenRA/pull/17696)]
* Added the option to kick spectators after the game has started. [[#17662](https://github.com/OpenRA/OpenRA/pull/17662)]
* Fixed Gatekeeper warnings on recent macOS versions. [[#17652](https://github.com/OpenRA/OpenRA/pull/17652)]
* Fixed minimap revealing resource harvesting underneath the fog of war. [[#17076](https://github.com/OpenRA/OpenRA/pull/17076), [#17672](https://github.com/OpenRA/OpenRA/pull/17672)]
* Fixed "select" cursor overriding attack in some unwanted case with left-click controls. [[#17686](https://github.com/OpenRA/OpenRA/pull/17686)]
* Fixed a crash with Attack Move. [[#17653](https://github.com/OpenRA/OpenRA/pull/17653)]
* Fixed a crash and incorrect behaviour with aircraft targeting. [[#17619](https://github.com/OpenRA/OpenRA/pull/17619), [#17689](https://github.com/OpenRA/OpenRA/pull/17689), [#17694](https://github.com/OpenRA/OpenRA/pull/17694), [#17754](https://github.com/OpenRA/OpenRA/pull/17754)]
* Fixed several issues with the lobby player color validation logic. [[#17272](https://github.com/OpenRA/OpenRA/pull/17272)]
* Fixed a collection of minor UI bugs. [[#17593](https://github.com/OpenRA/OpenRA/pull/17593), [#17616](https://github.com/OpenRA/OpenRA/pull/17616), [#17611](https://github.com/OpenRA/OpenRA/pull/17611), [#17665](https://github.com/OpenRA/OpenRA/pull/17665), [#17685](https://github.com/OpenRA/OpenRA/pull/17685)]
* Changed rendering API from OpenGL 2.1 to OpenGL 3.2 / OpenGL ES 3.0 [[#16984](https://github.com/OpenRA/OpenRA/pull/16984), [#17042](https://github.com/OpenRA/OpenRA/pull/17042), [#17010](https://github.com/OpenRA/OpenRA/pull/17010), [#17566](https://github.com/OpenRA/OpenRA/pull/17566), [#17603](https://github.com/OpenRA/OpenRA/pull/17603), [#17673](https://github.com/OpenRA/OpenRA/pull/17673)]
* Changed networking logic to anonymise the player IP addresses reported to other players and saved in replays. [[#17575](https://github.com/OpenRA/OpenRA/pull/17575)]
* Improved unit pathfinding. [[#16408](https://github.com/OpenRA/OpenRA/pull/16408), [#17131](https://github.com/OpenRA/OpenRA/pull/17131), [#17141](https://github.com/OpenRA/OpenRA/pull/17141), [#17274](https://github.com/OpenRA/OpenRA/pull/17274), [#17531](https://github.com/OpenRA/OpenRA/pull/17531), [#17541](https://github.com/OpenRA/OpenRA/pull/17541), [#17618](https://github.com/OpenRA/OpenRA/pull/17618), [#17756](https://github.com/OpenRA/OpenRA/pull/17756)]
  * Improved behaviour when units are blocked by other units.
  * Allow units to move over empty service depots / repair pads.
  * Fixed only one infantry at a time being able to enter cells with crates or mines.
* Improved performance. [[#16752](https://github.com/OpenRA/OpenRA/pull/16752), [#17005](https://github.com/OpenRA/OpenRA/pull/17005), [#17281](https://github.com/OpenRA/OpenRA/pull/17281), [#17383](https://github.com/OpenRA/OpenRA/pull/17383), [#17585](https://github.com/OpenRA/OpenRA/pull/17585)]

### Red Alert

* Fixed a crash when using the production cycling hotkey on Bomber John. [[#17216](https://github.com/OpenRA/OpenRA/pull/17216)]
* Fixed infantry not being produced on the shellmap. [[#17729](https://github.com/OpenRA/OpenRA/pull/17729)]* Improved minefields targeting logic. [[#17019](https://github.com/OpenRA/OpenRA/pull/17019), [#17101](https://github.com/OpenRA/OpenRA/pull/17101)]
* Fixed transparent pixels in the Mobile Flack icon. [[#17724](https://github.com/OpenRA/OpenRA/pull/17724)]
* Improved infantry 'zapped' death animation. [[#17627](https://github.com/OpenRA/OpenRA/pull/17627)]

### Tiberian Dawn

* Fixed AI build trigger in mission GDI 04b. [[#17569](https://github.com/OpenRA/OpenRA/pull/17569)]
* Fixed that Nod missions 9, 10a and 10b could show GDI sidebar. [[#17693](https://github.com/OpenRA/OpenRA/pull/17693)]
* Fixed a collection of scripting issues and changed all missions to use a common template. [[#16568](https://github.com/OpenRA/OpenRA/pull/16568), [#17533](https://github.com/OpenRA/OpenRA/pull/17533)]

### Dune 2000

* Fixed a script error in Ordos 05. [[#17716](https://github.com/OpenRA/OpenRA/pull/17716)]

### Map Editor

* Added a history tab with undo and redo options. [[#16772](https://github.com/OpenRA/OpenRA/pull/16772), [#17180](https://github.com/OpenRA/OpenRA/pull/17180), [#17496](https://github.com/OpenRA/OpenRA/pull/17496)]
* Added "Spawn Child Actor" and "Deployed" checkboxes for actors with these abilities. [[#16947](https://github.com/OpenRA/OpenRA/pull/16947)]
* Fixed copy/paste ignoring several types of actor (e.g. flares, waypoints, cameras). [[#16900](https://github.com/OpenRA/OpenRA/pull/16900)]
* Fixed the "lose unsaved changes" dialogue appearing when there are no unsaved changes. [[#17240](https://github.com/OpenRA/OpenRA/pull/17240)]
* Changed default actor facing to be exactly south-west (96 instead of 92). [[#16754](https://github.com/OpenRA/OpenRA/pull/16754)]

### Engine and Modding

* Fixed crash when a mod attempts to use an undefined cursor type. [[#17519](https://github.com/OpenRA/OpenRA/pull/17519)]
* Fixed some crashes/limitations related to `Frames` and `Reverses` sequence fields. [[#17627](https://github.com/OpenRA/OpenRA/pull/17627)]
* Fixed crash when bot modules are enabled by default. [[#17303](https://github.com/OpenRA/OpenRA/pull/17303)]
* Fixed crash when all `ProductionParadrop` exits are blocked. [[#17738](https://github.com/OpenRA/OpenRA/pull/17738)]
* Fixed incorrect sequence validation checks. [[#16767](https://github.com/OpenRA/OpenRA/pull/16767)]
* Fixed mod AUTHORS file overriding the OpenRA engine credits. [[#17460](https://github.com/OpenRA/OpenRA/pull/17460)]
* Fixed empty production types from preventing produced units to exit. [[#17729](https://github.com/OpenRA/OpenRA/pull/17729)]
* Added support for placing pluggables at a free spot when clicking anywhere on the target actor. [[#17215](https://github.com/OpenRA/OpenRA/pull/17215)]
* Added support for launch sounds to all support powers that were missing it. [[#17636](https://github.com/OpenRA/OpenRA/pull/17636)]
* Added cursor palette support to GIMP/Jasc palette definitions. [[#17558](https://github.com/OpenRA/OpenRA/pull/17558)]
* Added support for 32-bit RGBA cursors and sprite sequences. [[#16885](https://github.com/OpenRA/OpenRA/pull/16885), [#17471](https://github.com/OpenRA/OpenRA/pull/17471)]
* Added a `ShakeScreenWarhead` to replace hardcoded screen shaking. [[#17283](https://github.com/OpenRA/OpenRA/pull/17283)]
* Added support for defining Asset Browser `SupportedFormats` in `mod.yaml`. [[#17539](https://github.com/OpenRA/OpenRA/pull/17539)]
* Added single `Frames` definition support to sprite sequence `Combine`. [[#17723](https://github.com/OpenRA/OpenRA/pull/17723)]
* Removed support for `yes`/`no` strings for boolean values. Use `true`/`false` instead. [[#17196](https://github.com/OpenRA/OpenRA/pull/17196)]
* Removed update rules of releases older than release-20190314. [[#17609](https://github.com/OpenRA/OpenRA/pull/17609)]
* Removed UPnP specific color definitions from metrics. [[#17633](https://github.com/OpenRA/OpenRA/pull/17633)]
* Trait changes: 
   * `Aircraft`: Trait is now conditional, with a paused state replacing `LandOnCondition`. Fixed non-vtol aircraft ignoring the `InitialFacing` value. [[#17136](https://github.com/OpenRA/OpenRA/pull/17136), [#17231](https://github.com/OpenRA/OpenRA/pull/17231)]
   * `BaseBuilderBotModule`: Added `PlaceDefenseTowardsEnemyChance` field. [[#17236](https://github.com/OpenRA/OpenRA/pull/17236)]
   * `CashTrickler`: Added `UseResourceStorage` field. [[#17239](https://github.com/OpenRA/OpenRA/pull/17239)]
   * `ClonesProducedUnits`: Added `ProductionType` field. [[#17434](https://github.com/OpenRA/OpenRA/pull/17434)]
   * `DisguiseTooltip`: Trait is now properly conditional. [[#17601](https://github.com/OpenRA/OpenRA/pull/17601)]
   * `Exit`: Added `priority` field to allow fallback exits to be defined for use when the primary exits are blocked. [[#17183](https://github.com/OpenRA/OpenRA/pull/17183)]
   * `Explodes`: The damage type of the attack is now used for death handling. [[#17505](https://github.com/OpenRA/OpenRA/pull/17505)]
   * `FallsToEarth`: Added `MaximumSpinSpeed` field. [[#17136](https://github.com/OpenRA/OpenRA/pull/17136)]
   * `FreeActorWithDelivery`: Trait is now conditional. [[#17643](https://github.com/OpenRA/OpenRA/pull/17643)]
   * `GrantCondition`: Added `GrantPermanently` field. [[#17305](https://github.com/OpenRA/OpenRA/pull/17305)]
   * `GrantConditionOnAttack`: Trait is now pausable-conditional. [[#16793](https://github.com/OpenRA/OpenRA/pull/16793)]
   * `GrantConditionOnProduction`: Fixed `ShowSelectionBar` field. [[#17703](https://github.com/OpenRA/OpenRA/pull/17703)]
   * `GrantPrerequisiteChargeDrainPower`: New trait that implements "firestorm wall"-like charge/drain logic. [[#16347](https://github.com/OpenRA/OpenRA/pull/16347)]
   * `HitShape`: Added `Turret` field to allow the shape to rotate with an assigned turret. [[#17280](https://github.com/OpenRA/OpenRA/pull/17280)]
   * `NukePower`: Can now be defined on actors that don't exist in the world (e.g. crate proxies). [[#17457](https://github.com/OpenRA/OpenRA/pull/17457)]
   * `PaletteFromGimpOrJascFile`: Added `TransparentIndex` field to support artwork that uses a different transparent palette index. [[#17538](https://github.com/OpenRA/OpenRA/pull/17538)]
   * `PaletteFromRGBA`: Added `TransparentIndex` field to support artwork that uses a different transparent palette index. [[#17538](https://github.com/OpenRA/OpenRA/pull/17538)]
   * `Parachutable`: Now supports subclassing by mods. [[#17426](https://github.com/OpenRA/OpenRA/pull/17426)]
   * `ProductionAirdrop`: Added `BaselineSpawn` and `Facing` fields. `ActorType` is now a required field. [[#16595](https://github.com/OpenRA/OpenRA/pull/16595), [#17406](https://github.com/OpenRA/OpenRA/pull/17406)]
   * `RallyPoint`: Added Notification field. [[#17697](https://github.com/OpenRA/OpenRA/pull/17697)]
   * `Rearmable`: Units can no longer move through unpassable (`x` or `X`) footprint cells on resupply actors. Use `=` or the new `+` footprint types instead. [[#17141](https://github.com/OpenRA/OpenRA/pull/17141)]
   * `RejectsOrders`: Improved support for simultaneously active traits. [[#16737](https://github.com/OpenRA/OpenRA/pull/16737)]
   * `ReloadAmmoPool`: Fixed reload time modifiers being ignored when `ResetFire: true`. [[#17454](https://github.com/OpenRA/OpenRA/pull/17454)]
   * `ResourceRenderer`: New trait that renders the resource fields on the map. [[#16710](https://github.com/OpenRA/OpenRA/pull/16710)]
   * `TakeCover` works now together with conditions and `ProneTime` was renamed to `Duration`. [[#17522](https://github.com/OpenRA/OpenRA/pull/17522)]
   * `WithResourceLevelOverlay`: Added `Palette` and `IsPlayerPalette` fields. [[#17338](https://github.com/OpenRA/OpenRA/pull/17338)]
   * `WithDeathAnimation`: Added `Delay` field. [[#16977](https://github.com/OpenRA/OpenRA/pull/16977)]
   * `WithDisguisingInfantryBody`: Fixed incorrect behaviour when the target defines different idle animations. [[#17742](https://github.com/OpenRA/OpenRA/pull/17742)]
   * `WithPermanentInjury`: Obsolete trait has been removed. Use conditions with `TakeCover` instead. [[#17264](https://github.com/OpenRA/OpenRA/pull/17264)]
* Lua API Changes:
  * Added Lua exception when setting an owner to null/nil. [[#17163](https://github.com/OpenRA/OpenRA/pull/17163)]
  * Added Lua support for querying actor tooltips. [[#17164](https://github.com/OpenRA/OpenRA/pull/17164)]
  * Changed default message prefix for Lua `Media.DisplaySystemMessage` API to "Battlefield Control". [[#17570](https://github.com/OpenRA/OpenRA/pull/17570)]
  * Removed `GrantUpgrade`, `RevokeUpgrade`, `GrantTimedUpgrade` and `AcceptsUpgrade`. [[#16971](https://github.com/OpenRA/OpenRA/pull/16971)]
  * Added `ActivateParatroopers`. Deprecates `SendParatroopers`, `SendParatroopersFrom`. [[#16971](https://github.com/OpenRA/OpenRA/pull/16971)]
* Utility Changes
  * Fixed crash in `--extract-language-strings` command. [[#17224](https://github.com/OpenRA/OpenRA/pull/17224)]
  * Fixed crash in `--check-yaml ` command. [[#17203](https://github.com/OpenRA/OpenRA/pull/17203)]
  * Added new `--debug-chrome-regions` command to help visualize and debug `chrome.yaml` entries. [[#17624](https://github.com/OpenRA/OpenRA/pull/17624)]
* Internal engine changes:
  * Refactored part of the internal order handling code. [[#17478](https://github.com/OpenRA/OpenRA/pull/17478), [#17479](https://github.com/OpenRA/OpenRA/pull/17479), [#17480](https://github.com/OpenRA/OpenRA/pull/17480)]
  * Implemented IEquatable on structs. [[#17088](https://github.com/OpenRA/OpenRA/pull/17088)]
  * Replaced look-up methods in `AmmoPool` with properties. [[#17255](https://github.com/OpenRA/OpenRA/pull/17255)]
  * Fixed coding style issue. [[#17485](https://github.com/OpenRA/OpenRA/pull/17485)]
  * Changed the server and world order protocol (increased version) to allow to send actor IDs within an order. [[#16999](https://github.com/OpenRA/OpenRA/pull/16999)]
  * Changed default LocalClientId in ReplayConnection to -1. [[#17382](https://github.com/OpenRA/OpenRA/pull/17382)]
  * Refactored internal warhead code. [[#16994](https://github.com/OpenRA/OpenRA/pull/16994), [#17119](https://github.com/OpenRA/OpenRA/pull/17119), [#17654](https://github.com/OpenRA/OpenRA/pull/17654)]
  * Cleaned up internal usage of CancelActivity. [[#17020](https://github.com/OpenRA/OpenRA/pull/17020)]
  * Moved mod specific code to their own projects. [[#17357](https://github.com/OpenRA/OpenRA/pull/17357), [#17358](https://github.com/OpenRA/OpenRA/pull/17358), [#17440](https://github.com/OpenRA/OpenRA/pull/17440), [#17441](https://github.com/OpenRA/OpenRA/pull/17441), [#17579](https://github.com/OpenRA/OpenRA/pull/17579)]
  * Cleaned up the `Cargo` trait code. [[#17376](https://github.com/OpenRA/OpenRA/pull/17376), [#17561](https://github.com/OpenRA/OpenRA/pull/17561)]
  * Renamed FlyCircle to FlyIdle and made it tick TickIdle. [[#16797](https://github.com/OpenRA/OpenRA/pull/16797)]

### Server

* Added a `SupportDir` argument to launch-dedicated scripts to support per-instance logging. [[#17642](https://github.com/OpenRA/OpenRA/pull/17642)]
* Added a `ShareAnonymizedIPs` argument to launch-dedicated scripts to allow disabling the reporting of anonymised IPs to other players. [[#17575](https://github.com/OpenRA/OpenRA/pull/17575)]
* Added a `GeoIPDatabase` argument to launch-dedicated scripts to specify the path to a [MaxMind GeoIP database](https://dev.maxmind.com/geoip/geoipupdate/). [Upstream license changes](https://blog.maxmind.com/2019/12/18/significant-changes-to-accessing-and-using-geolite2-databases/) mean that we can no longer ship this data with OpenRA. [[#17575](https://github.com/OpenRA/OpenRA/pull/17575), [#17750](https://github.com/OpenRA/OpenRA/pull/17750)]
