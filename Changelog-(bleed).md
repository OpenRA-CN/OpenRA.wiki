This is the **changelog for the development branch**, not the [changelog for the current stable release](https://github.com/OpenRA/OpenRA/wiki/Changelog). Archived changelogs from previous releases can be found on the [historical changelogs](https://github.com/OpenRA/OpenRA/wiki/Historical-Changelogs) page.

**Development Branch**
-------------------------

### General Improvements

* Fixed horizontal positioning of dropdown arrow glyph. [[#17593](https://github.com/OpenRA/OpenRA/pull/17593), [#17616](https://github.com/OpenRA/OpenRA/pull/17616)]
* Fixed the glyph for the in-game chat close button. [[#17611](https://github.com/OpenRA/OpenRA/pull/17611)]
* Fixed Observer Tooltips not updating when the item changed. [[#17665](https://github.com/OpenRA/OpenRA/pull/17665)]
* Fixed Observer Tooltips not showing when hovered over a new icon. [[#17665](https://github.com/OpenRA/OpenRA/pull/17665)]
* Fixed hue slider not updating after picking a predefined player color. [[#17685](https://github.com/OpenRA/OpenRA/pull/17685)]
* Fixed minimap showing resources being harvested even if not revealed. [[#17076](https://github.com/OpenRA/OpenRA/pull/17076), [#17672](https://github.com/OpenRA/OpenRA/pull/17672)]
* Fixed that sometimes wrong cursor could show with left-click orders enabled. [[#17686](https://github.com/OpenRA/OpenRA/pull/17686)]
* Fixed potential crashes/unit misbehaviours under certain circumstances. [[#17653](https://github.com/OpenRA/OpenRA/pull/17653)]
* Fixed that only one infantry at a time could enter cells with crushable actors. [[#17618](https://github.com/OpenRA/OpenRA/pull/17618)]
* Fixed AttackFollow ignoring allowMove flag when auto-targeting. [[#17619](https://github.com/OpenRA/OpenRA/pull/17619), [#17694](https://github.com/OpenRA/OpenRA/pull/17694)]
* Fixed FlyAttack invalid target crash. [[#17689](https://github.com/OpenRA/OpenRA/pull/17689)]
* Fixed `glDebugMessageCallback` freezing on Linux with AMD cards. [[#17673](https://github.com/OpenRA/OpenRA/pull/17673)]
* Allowed minefields to start and end on occupied cells. [[#17019](https://github.com/OpenRA/OpenRA/pull/17019)]
* Let immovable actors block individual minefield cells. [[#17101](https://github.com/OpenRA/OpenRA/pull/17101)]
* Updated to OpenGL 3.2 / OpenGL ES 3.0 [[#17010](https://github.com/OpenRA/OpenRA/pull/17010)]
* Updated SDL dependencies to 2.0.10. [[#17640](https://github.com/OpenRA/OpenRA/pull/17640)]
* Changed mod content manager to use PNG cursor. [[#17471](https://github.com/OpenRA/OpenRA/pull/17471)]
* Changed rendering logic. [[#16996](https://github.com/OpenRA/OpenRA/pull/16996), [#17026](https://github.com/OpenRA/OpenRA/pull/17026), [#17042](https://github.com/OpenRA/OpenRA/pull/17042), [#16984](https://github.com/OpenRA/OpenRA/pull/16984), [#17095](https://github.com/OpenRA/OpenRA/pull/17095), [#17308](https://github.com/OpenRA/OpenRA/pull/17308), [#17431](https://github.com/OpenRA/OpenRA/pull/17431), [#17435](https://github.com/OpenRA/OpenRA/pull/17435), [#17424](https://github.com/OpenRA/OpenRA/pull/17424), [#17468](https://github.com/OpenRA/OpenRA/pull/17468), [#17467](https://github.com/OpenRA/OpenRA/pull/17467), [#17465](https://github.com/OpenRA/OpenRA/pull/17465), [#17566](https://github.com/OpenRA/OpenRA/pull/17566), [#17509](https://github.com/OpenRA/OpenRA/pull/17509), [#17603](https://github.com/OpenRA/OpenRA/pull/17603), [#17581](https://github.com/OpenRA/OpenRA/pull/17581), [#17511](https://github.com/OpenRA/OpenRA/pull/17511), [#17489](https://github.com/OpenRA/OpenRA/pull/17489)]
* Improved unit pathfinding. [[#16408](https://github.com/OpenRA/OpenRA/pull/16408), [#17131](https://github.com/OpenRA/OpenRA/pull/17131), [#17141](https://github.com/OpenRA/OpenRA/pull/17141), [#17274](https://github.com/OpenRA/OpenRA/pull/17274), [#17531](https://github.com/OpenRA/OpenRA/pull/17531), [#17541](https://github.com/OpenRA/OpenRA/pull/17541)] 
  * Improved behaviour when units are blocked by other units
  * Allow units to move over empty service depots / repair pads
* Improved performance. [[#16752](https://github.com/OpenRA/OpenRA/pull/16752), [#17005](https://github.com/OpenRA/OpenRA/pull/17005), [#17281](https://github.com/OpenRA/OpenRA/pull/17281), [#17383](https://github.com/OpenRA/OpenRA/pull/17383), [#17585](https://github.com/OpenRA/OpenRA/pull/17585)]
* Overhauled settings menu:
  * Simplify and explain classic vs modern control schemes. [[#17586](https://github.com/OpenRA/OpenRA/pull/17586)]
  * Added VSync and overhauled frame limiter options. [[#17439](https://github.com/OpenRA/OpenRA/pull/17439)]
  * Added Display selector for multi-monitor setups. [[#17648](https://github.com/OpenRA/OpenRA/pull/17648)]
  * Added a confirmation prompt for the settings panel reset. [[#17617](https://github.com/OpenRA/OpenRA/pull/17617)]
  * Allow players to adjust the size of the ingame UI. [[#17621](https://github.com/OpenRA/OpenRA/pull/17621)]
  * Added a setting to disable the default background music in menus. [[#17682](https://github.com/OpenRA/OpenRA/pull/17682)]
* Added a hotkey to cycle harvesters. [[#17482](https://github.com/OpenRA/OpenRA/pull/17482)]
* Added a hotkey to select the current production structure (Tab) and moved the hotkey to select the next production structure to Ctrl + Tab. [[#17490](https://github.com/OpenRA/OpenRA/pull/17490)] 
* Added support for fractional UI/DPI scaling (WIP). [[#17494](https://github.com/OpenRA/OpenRA/pull/17494), [#17495](https://github.com/OpenRA/OpenRA/pull/17495), [#17587](https://github.com/OpenRA/OpenRA/pull/17587), [#17504](https://github.com/OpenRA/OpenRA/pull/17504), [#17506](https://github.com/OpenRA/OpenRA/pull/17506), [#17604](https://github.com/OpenRA/OpenRA/pull/17604), [#17674](https://github.com/OpenRA/OpenRA/pull/17674), [#17715](https://github.com/OpenRA/OpenRA/pull/17715)]
* Added priority levels to production exits. [[#17183](https://github.com/OpenRA/OpenRA/pull/17183)]
* Added selection box changing color based on selection mode. [[#17365](https://github.com/OpenRA/OpenRA/pull/17365)]
* Added support for queued structure rallypoints. [[#17021](https://github.com/OpenRA/OpenRA/pull/17021), [#17473](https://github.com/OpenRA/OpenRA/pull/17473), [#17462](https://github.com/OpenRA/OpenRA/pull/17462)]
* Added an introduction dialog on first run. [[#17622](https://github.com/OpenRA/OpenRA/pull/17622)]
* Added a widget showing the army for players in spectator mode. [[#16709](https://github.com/OpenRA/OpenRA/pull/16709), [#17692](https://github.com/OpenRA/OpenRA/pull/17692)]
* Added visual indicator when the game is muted. [[#17696](https://github.com/OpenRA/OpenRA/pull/17696)]
* Automatically enabled HiDPI scaling under Linux. [[#17623](https://github.com/OpenRA/OpenRA/pull/17623)]
* Removed the default rally point from production structures. [[#17625](https://github.com/OpenRA/OpenRA/pull/17625)]
* Improved player color validation checks. [[#17272](https://github.com/OpenRA/OpenRA/pull/17272)]

### Red Alert

* Removed glitchy and unused alternate ant stand animations. [[#17232](https://github.com/OpenRA/OpenRA/pull/17232)]

### Tiberian Dawn

* Cleaned up some notification definitions. [[#16815](https://github.com/OpenRA/OpenRA/pull/16815)]
* Fixed AI build trigger in mission GDI 04b. [[#17569](https://github.com/OpenRA/OpenRA/pull/17569)]
* Fixed that Nod missions 9, 10a and 10b could show GDI sidebar. [[#17693](https://github.com/OpenRA/OpenRA/pull/17693)]
* Migrated missions to a global script and polished some mission scripts. [[#16568](https://github.com/OpenRA/OpenRA/pull/16568), [#17533](https://github.com/OpenRA/OpenRA/pull/17533)]
* Added missing border around the TD lobby music tab. [[#17712](https://github.com/OpenRA/OpenRA/pull/17712)]

### Dune 2000
* Fixed minor UI bugs. [[#17489](https://github.com/OpenRA/OpenRA/pull/17489)]
* Fixed a script error in Ordos 05. [[#17716](https://github.com/OpenRA/OpenRA/pull/17716)]

### Map Editor

* Fixed actors with no footprint not being copied and pasted. [[#16900](https://github.com/OpenRA/OpenRA/pull/16900)]
* Fixed the "lose unsaved changes" dialogue appearing when there are no unsaved changes. [[#17240](https://github.com/OpenRA/OpenRA/pull/17240)]
* Fixed default preview/editor facing to be exactly south-west (96 instead of 92). [[#16754](https://github.com/OpenRA/OpenRA/pull/16754)]
* Added a history tab with undo and redo options. [[#16772](https://github.com/OpenRA/OpenRA/pull/16772), [#17180](https://github.com/OpenRA/OpenRA/pull/17180), [#17496](https://github.com/OpenRA/OpenRA/pull/17496)]
* Added "Spawn Child Actor" and "Deployed" checkboxes. [[#16947](https://github.com/OpenRA/OpenRA/pull/16947)]

### Engine and Modding

* Fixed crash when a mod attempts to use an undefined cursor type. [[#17519](https://github.com/OpenRA/OpenRA/pull/17519)]
* Fixed crash when bot modules are enabled by default. [[#17303](https://github.com/OpenRA/OpenRA/pull/17303)]
* Fixed incorrect sequence validation checks. [[#16767](https://github.com/OpenRA/OpenRA/pull/16767)]
* Fixed mod AUTHORS file overriding the OpenRA engine credits. [[#17460](https://github.com/OpenRA/OpenRA/pull/17460)]
* Added support for placing pluggables at a free spot when clicking anywhere on the target actor. [[#17215](https://github.com/OpenRA/OpenRA/pull/17215)]
* Added support for launch sounds to all support powers that were missing it. [[#17636](https://github.com/OpenRA/OpenRA/pull/17636)]
* Added cursor palette support to GIMP/Jasc palette definitions. [[#17558](https://github.com/OpenRA/OpenRA/pull/17558)]
* Added support for 32-bit RGBA sprite sequences. [[#16885](https://github.com/OpenRA/OpenRA/pull/16885)]
* Added a `ShakeScreenWarhead` to replace hardcoded screen shaking. [[#17283](https://github.com/OpenRA/OpenRA/pull/17283)]
* Added support for defining Asset Browser `SupportedFormats` in `mod.yaml`. [[#17539](https://github.com/OpenRA/OpenRA/pull/17539)]
* Removed support for `yes`/`no` strings for boolean values. Use `true`/`false` instead. [[#17196](https://github.com/OpenRA/OpenRA/pull/17196)]
* Removed update rules of releases older than release-20190314. [[#17609](https://github.com/OpenRA/OpenRA/pull/17609)]
* Removed UPnP specific color definitions from metrics. [[#17633](https://github.com/OpenRA/OpenRA/pull/17633)]
* Trait changes: 
   * `Aircraft`: Trait is now conditional, with a paused state replacing `LandOnCondition`. Fixed non-vtol aircraft ignoring the `InitialFacing` value. [[#17136](https://github.com/OpenRA/OpenRA/pull/17136), [#17231](https://github.com/OpenRA/OpenRA/pull/17231)]
   * `BaseBuilderBotModule`: Added `PlaceDefenseTowardsEnemyChance` field. [[#17236](https://github.com/OpenRA/OpenRA/pull/17236)]
   * `CashTrickler`: Added `UseResourceStorage` field. [[#17239](https://github.com/OpenRA/OpenRA/pull/17239)]
   * `ClonesProducedUnits`: Added `ProductionType` field. [[#17434](https://github.com/OpenRA/OpenRA/pull/17434)]
   * `DisguiseTooltip`: Trait is now properly conditional. [[#17601](https://github.com/OpenRA/OpenRA/pull/17601)]
   * `Explodes`: The damage type of the attack is now used for death handling. [[#17505](https://github.com/OpenRA/OpenRA/pull/17505)]
   * `FallsToEarth`: Added `MaximumSpinSpeed` field. [[#17136](https://github.com/OpenRA/OpenRA/pull/17136)]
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
   * `WithPermanentInjury`: Obsolete trait has been removed. Use conditions with `TakeCover` instead. [[#17264](https://github.com/OpenRA/OpenRA/pull/17264)]
* Lua API Changes:
  * Added Lua exception when setting an owner to null/nil. [[#17163](https://github.com/OpenRA/OpenRA/pull/17163)]
  * Added Lua support for querying actor tooltips. [[#17164](https://github.com/OpenRA/OpenRA/pull/17164)]
  * Changed default message prefix for Lua `Media.DisplaySystemMessage` API to "Battlefield Control". [[#17570](https://github.com/OpenRA/OpenRA/pull/17570)]
* Utility Changes
  * Fixed crash in `--extract-language-strings` command. [[#17224](https://github.com/OpenRA/OpenRA/pull/17224)]
  * Fixed crash in `--check-yaml ` command. [[#17203](https://github.com/OpenRA/OpenRA/pull/17203)]
  * Added new `--debug-chrome-regions` command to help visualize and debug `chrome.yaml` entries. [[#17624](https://github.com/OpenRA/OpenRA/pull/17624)]
* Internal engine changes:
  * Refactored part of the internal order handling code (WIP). [[#17478](https://github.com/OpenRA/OpenRA/pull/17478), [#17479](https://github.com/OpenRA/OpenRA/pull/17479), [#17480](https://github.com/OpenRA/OpenRA/pull/17480)]
  * Implemented IEquatable on structs. [[#17088](https://github.com/OpenRA/OpenRA/pull/17088)]
  * Replaced look-up methods in `AmmoPool` with properties. [[#17255](https://github.com/OpenRA/OpenRA/pull/17255)]
  * Fixed coding style issue. [[#17485](https://github.com/OpenRA/OpenRA/pull/17485)]
  * Changed the server and world order protocol (increased version) to allow to send actor IDs within an order. [[#16999](https://github.com/OpenRA/OpenRA/pull/16999)]
  * Changed default LocalClientId in ReplayConnection to -1. [[#17382](https://github.com/OpenRA/OpenRA/pull/17382)]
  * Refactored internal warhead code (WIP). [[#16994](https://github.com/OpenRA/OpenRA/pull/16994), [#17119](https://github.com/OpenRA/OpenRA/pull/17119), [#17654](https://github.com/OpenRA/OpenRA/pull/17654)]
  * Cleaned up internal usage of CancelActivity. [[#17020](https://github.com/OpenRA/OpenRA/pull/17020)]
  * Moved mod specific code to their own projects. [[#17357](https://github.com/OpenRA/OpenRA/pull/17357), [#17358](https://github.com/OpenRA/OpenRA/pull/17358), [#17440](https://github.com/OpenRA/OpenRA/pull/17440), [#17441](https://github.com/OpenRA/OpenRA/pull/17441), [#17579](https://github.com/OpenRA/OpenRA/pull/17579)]
  * Cleaned up the `Cargo` trait code. [[#17376](https://github.com/OpenRA/OpenRA/pull/17376), [#17561](https://github.com/OpenRA/OpenRA/pull/17561)]
  * Renamed FlyCircle to FlyIdle and made it tick TickIdle. [[#16797](https://github.com/OpenRA/OpenRA/pull/16797)]

### Server

* Added a `SupportDir` argument to launch-dedicated scripts. [[#17642](https://github.com/OpenRA/OpenRA/pull/17642)]
* Anonymised shared IPs and added an option to disable sharing. [[#17575](https://github.com/OpenRA/OpenRA/pull/17575)]
* Moved GeoIP to the server-side. [[#17575](https://github.com/OpenRA/OpenRA/pull/17575)]

### Packaging

* Removed GeoIP from the packaging scripts. [[#17530](https://github.com/OpenRA/OpenRA/pull/17530)]
* Overhauled macOS packaging. [[#17652](https://github.com/OpenRA/OpenRA/pull/17652)]
* Fixed linux AppImage packaging. [[#17709](https://github.com/OpenRA/OpenRA/pull/17709)]
