Next release
-----------------

**General Improvements**

* Fixed a crash when asking for the offset of an invalid subcell. [[#7976](https://github.com/OpenRA/OpenRA/pull/7976)]

**Dune 2000**

* Fixed spice blooms being drawn above harvesters under certain circumstances. [[#7992](https://github.com/openra/openra/pull/7992)]
* Improved layout of the score screen. [[#7990](https://github.com/OpenRA/OpenRA/pull/7990)]
* Fixed the worm sign announcements not playing in the first 20 seconds of the game. [[#7984](https://github.com/OpenRA/OpenRA/pull/7984)]

**Red Alert**

* Fixed a pixel error during harvester unloading from the original game assets. [[#7950](https://github.com/OpenRA/OpenRA/pull/7950)]

Playtest-20150418
-----------------

**General Improvements**

* Fixed render traits not be being cached which improves performance. [[#7952](https://github.com/OpenRA/OpenRA/pull/7952)]
* Fixed a bug in the pathfinder which lead to cells being evaluated over and over, causing freezes of several seconds and longer. [[#7959](https://github.com/openra/openra/pull/7959)]
* Fixed a bug in the game lobby where maps which lock a certain faction to a player would crash the game if that faction is unplayable. [[#7966](https://github.com/OpenRA/OpenRA/pull/7966)]

**Red Alert**

* Fixed player faction being selected at random during missions. [[#7936](https://github.com/OpenRA/OpenRA/pull/7936)]
* Changed the silo to be buildable from the Defense/Support queue. [[#7921](https://github.com/openra/openra/pull/7921)]
* Added a lighthouse and a windmill as civilian map decoration. [[#7923](https://github.com/OpenRA/OpenRA/pull/7923), [#7924](https://github.com/OpenRA/OpenRA/pull/7924)]

**Dune 2000**

* Fixed a race condition in the carryall code. [[#7948](https://github.com/OpenRA/OpenRA/pull/7948)]

**Engine / Modding**

* Fixed maps providing custom previews in formats other than 32 bits per pixel PNG crashing the game for all Unix players looking at the server list. [[#7919](https://github.com/OpenRA/OpenRA/pull/7919), [#7951](https://github.com/OpenRA/OpenRA/pull/7951), [#7961](https://github.com/OpenRA/OpenRA/pull/7961), [#7970](https://github.com/OpenRA/OpenRA/pull/7970)]

**Utility and Packaging**

* Fixed the accidental XQuartz dependency on OS X. [[#7915](https://github.com/OpenRA/OpenRA/pull/7915)]

Playtest-20150408
-----------------

**General Improvements**

* Fixed helicopters just standing still when target is inside the minimum weapon range. [[#7896](https://github.com/OpenRA/OpenRA/pull/7896)]
* Changed the server browser to flag started games that are password-protected as such. [[#7894](https://github.com/OpenRA/OpenRA/pull/7894)]

**Red Alert**

* Fixed see-through pixels in the art for the flak truck. [[#7897](https://github.com/openra/openra/pull/7897)]
* Added minimal weapons range for helicopters. [[#7896](https://github.com/OpenRA/OpenRA/pull/7896)]
* Added build limit of 1 to fake Chronosphere and fake Missile Silo. [[#7881](https://github.com/OpenRA/OpenRA/pull/7881)]
* Changed Russia to be Tesla-themed. [[#7881](https://github.com/OpenRA/OpenRA/pull/7881)]
* Changed paratroopers to be available to all Soviet factions. [[#7881](https://github.com/OpenRA/OpenRA/pull/7881)]
* Changed fake structures to be buildable only by France. [[#7881](https://github.com/OpenRA/OpenRA/pull/7881)]
* Changed parabombs support power bomber squadron size and cooldown. [[#7881](https://github.com/OpenRA/OpenRA/pull/7881)]
* Changed Tesla Coil and Missile Silo power requirements. [[#7881](https://github.com/OpenRA/OpenRA/pull/7881), [#7903](https://github.com/OpenRA/OpenRA/pull/7903)]
* Removed Advanced Gap generator. [[#7881](https://github.com/OpenRA/OpenRA/pull/7881)]
* Removed vanilla Allies and Soviet factions from the country selection dropdown menu. [[#7881](https://github.com/OpenRA/OpenRA/pull/7881)]

**Tiberian Dawn**

* Added minimal weapons range for Orcas and Apaches. [[#7896](https://github.com/OpenRA/OpenRA/pull/7896)]

Playtest-20150405
-----------------

**General Improvements**

* Fixed a number of crashes caused by over-enthusiastic optimizations. [[#7784](https://github.com/openra/openra/pull/7784)]
* Fixed background textures getting garbled when navigating through the menus in a specific way. [[#7822](https://github.com/openra/openra/pull/7822)]
* Fixed visibility being updated even if both shroud and fog are disabled. [[#7686](https://github.com/openra/openra/pull/7686)]
* Fixed revealing faction to enemies when the player chose "Random" in the lobby. [[#7722](https://github.com/OpenRA/OpenRA/pull/7722)]
* Improved polish on the sell refund tooltip. [[#7827](https://github.com/openra/openra/pull/7827)]
* Improved performance regarding rendering of actors frozen under fog. [[#7734](https://github.com/OpenRA/OpenRA/pull/7734), [#7746](https://github.com/OpenRA/OpenRA/pull/7746)]
* Improved performance in general. [[#7834](https://github.com/OpenRA/OpenRA/pull/7834)]
* Removed the map control percentage from the gameplay statistics because it cost too much performance for little gain. [[#7845](https://github.com/openra/openra/pull/7845)]

**Red Alert**
* Fixed a scripting error in Allies mission 3b. [[#7830](https://github.com/OpenRA/OpenRA/pull/7830)]
* Changed the sniper unit to be unbuildable in skirmish/multiplayer games. [[#7794](https://github.com/OpenRA/OpenRA/pull/7794)]
* Changed pillboxes to deal twice the damage against units with armor type `None`. [[#7794](https://github.com/OpenRA/OpenRA/pull/7794)]
* Changed the spy plane to available to all Soviet factions. [[#7794](https://github.com/OpenRA/OpenRA/pull/7794)]
* Changed Shock trooper's weapon and vision ranges. [[#7794](https://github.com/OpenRA/OpenRA/pull/7794)]
* Changed the mod logo with a higher-quality image. [[#7864](https://github.com/OpenRA/OpenRA/pull/7864)]
* Removed "Enemy Units Approaching" notification for now. [[#7841](https://github.com/OpenRA/OpenRA/pull/7841)]

**Tiberian Dawn**
* Fixed a scripting error in GDI mission 5a. [[#7839](https://github.com/OpenRA/OpenRA/pull/7839)]

**Dune 2000**

* Fixed prerequisites for the starport variants of the Trike and Carryall. [[#7770](https://github.com/openra/openra/pull/7770)]
* Fixed airstrike squad size. [[#7796](https://github.com/openra/openra/pull/7796)]
* Improved weapon/muzzle offsets on several units. [[#7771](https://github.com/openra/openra/pull/7771)]
* Improved explosion effects on several units. [[#7811](https://github.com/OpenRA/OpenRA/pull/7811)]
* Removed "Enemy Units Approaching" notification for now. [[#7841](https://github.com/OpenRA/OpenRA/pull/7841)]

**Engine / Modding**

* Fixed hard-coded turn-to-attack delay by turning it into a property of the AttackPlane trait. [[#7815](https://github.com/openra/openra/pull/7815), [#7846](https://github.com/OpenRA/OpenRA/pull/7846)]
* Added support for per-sequence image defaults. [[#7814](https://github.com/OpenRA/OpenRA/pull/7814)]
* Added support for heightmaps when calculating cursor position. [[#7748](https://github.com/openra/openra/pull/7748)]
* Added support for pluggable upgrade modules on buildings. [[#7812](https://github.com/openra/openra/pull/7812)]
* Added support for RA2 audio.bag/.idx packages. [[#7573](https://github.com/OpenRA/OpenRA/pull/7573)]

**Utility and Packaging**

* Fixed a coding error that prevented compilation with mono 2.10. [[#7820](https://github.com/openra/openra/pull/7820)]
* Removed the unmaintained TilesetBuilder. [[#7772](https://github.com/openra/openra/pull/7772), [#7867](https://github.com/openra/openra/pull/7867)]


playtest-20150329
-----------------

**General Improvements**

* Fixed `StartGameNotification` not taking race variants into account. [[#7681](https://github.com/OpenRA/OpenRA/pull/7681)]
* Fixed the diplomacy menu being displayed in mission or campaign maps. [[#7392](https://github.com/OpenRA/OpenRA/pull/7392)]
* Fixed actors not being able to force-fire on transports. [[#7445](https://github.com/openra/openra/pull/7445)]
* Fixed music volume not getting restored after changing it to 0 and pressing reset in the settings. [[#7446](https://github.com/openra/openra/pull/7446)]
* Fixed the "/all" debug command to not disable already enabled debug options. [[#7507](https://github.com/openra/openra/pull/7507), [#7521](https://github.com/openra/openra/pull/7521)] 
* Fixed underscores not being visible on the lowest line in the lobby chat. [[#7527](https://github.com/openra/openra/pull/7527)]
* Fixed resources not growing beneath units. [[#7555](https://github.com/openra/openra/pull/7555)]
* Fixed a bug where selling powered-down defense structures while a target was in range did not properly remove the structure from the world. [[#7544](https://github.com/openra/openra/pull/7544)]
* Fixed defenses firing at friendly units after being captured. [[#7544](https://github.com/openra/openra/pull/7544)]
* Fixed the sell icon not showing up as disabled while the building is being captured. [[#7522](https://github.com/OpenRA/OpenRA/pull/7522)]
* Fixed the AI not building near a new construction yard after deploying MCVs outside of the initial base. [[#7644](https://github.com/OpenRA/OpenRA/pull/7644)]
* Fixed a rendering glitch when structures become hidden by fog. [[#7560](https://github.com/OpenRA/OpenRA/pull/7560)]
* Added a 'levelup' debug command that increases the veterancy levels of selected units. [[#7314](https://github.com/openra/openra/pull/7314)]
* Added support for launching `.orarep` replays directly under Linux. [[#4528](https://github.com/OpenRA/OpenRA/pull/4528), [#7353](https://github.com/OpenRA/OpenRA/pull/7353)]
* Added key bindings to the Asset Browser to control playback of multi-frame .SHPs and videos. [Space] starts and pauses the playback, [Enter] stops it, and the left and right arrow keys can be used to move one frame back or forward, respectively, in .SHPs. [[#7601](https://github.com/openra/openra/pull/7601)]
* Added a building's refund value to the tooltip when sell mode is active. [[#7595](https://github.com/openra/openra/pull/7595)]
* Added the kill/death ratio to the observer stats screen. [[#7529](https://github.com/OpenRA/OpenRA/pull/7529)]
* Added a "givecashall" debug command. [[#7678](https://github.com/openra/openra/pull/7678)]
* Changed chat messages from allied players to be marked as such. [[#7528](https://github.com/openra/openra/pull/7528)]
* Improved memory usage and performance in general. [[#7231](https://github.com/OpenRA/OpenRA/pull/7231), [#7424](https://github.com/openra/openra/pull/7424), [#7488](https://github.com/openra/openra/pull/7488), [#7305](https://github.com/openra/openra/pull/7305), [#7560](https://github.com/OpenRA/OpenRA/pull/7560),
[#7671](https://github.com/openra/openra/pull/7671)]
* Improved trait documentation. [[#7593](https://github.com/openra/openra/pull/7593), [#7634](https://github.com/openra/openra/pull/7634)]
* Improved harvester unloading logic to avoid harvesters blocking each other at the refinery and to avoid multiple harvesters waiting in line to unload when there is another free refinery. [[#7618](https://github.com/openra/openra/pull/7618)]
* Improved shroud visibility update performance especially in cases where multiple players (including AI) share visibility. [[#7577](https://github.com/OpenRA/OpenRA/pull/7577)]
* Improved shroud rendering performance [[#7723](https://github.com/OpenRA/OpenRA/pull/7723)] especially in cases where shroud is disabled and only the map borders are covered in black. [[#7561](https://github.com/OpenRA/OpenRA/pull/7561)]
* Re-implemented and improved the classic left-click mouse controls. [[#7501](https://github.com/openra/openra/pull/7501)]

**Red Alert**

* Fixed mobile gap generator not being limited to the French faction. [[#7367](https://github.com/openra/openra/pull/7367)]
* Fixed a crash in Survival 02 when attacking the soviet harvesters and suffering casualties. [[#7375](https://github.com/OpenRA/OpenRA/pull/7375)]
* Fixed the demo truck explosion not affecting the actor that killed the demo truck. [[#7423](https://github.com/openra/openra/pull/7423)]
* Fixed aircraft pushing helicopters out of the way by increasing the planes' altitude. [[#7487](https://github.com/openra/openra/pull/7487)]
* Fixed a bug exposed in the Allies03a mission which causes a crash when selling a captured building. [[#7562](https://github.com/openra/openra/pull/7562)]
* Added scroll buttons to the production palette when there is not enough space to display all icons. [[#7227](https://github.com/openra/openra/pull/7227)]
* Added some more fake structures to the Allies faction. [[#7372](https://github.com/openra/openra/pull/7372)]
* Added new missions Allies03b and Allies05a. [[#7360](https://github.com/openra/openra/pull/7360), [#7406](https://github.com/openra/openra/pull/7406)]
* Added a new type of gem mine named `GMINE`. The previous gem mine named `RAILMINE` still exists, but no longer spawns gems. Maps that use it will no longer work as expected and will have to be updated manually. [[#6846](https://github.com/openra/openra/pull/6846)]
* Added a cloak sound to the Phase Transport. [[#7641](https://github.com/OpenRA/OpenRA/pull/7641)]
* Added a new 1v1 map: Ore Lord. [[#7623](https://github.com/OpenRA/OpenRA/pull/7623)]
* Added the "Enemy units approaching" notification on discovery. [[#7525](https://github.com/OpenRA/OpenRA/pull/7525)]
* Updated mission Monster Tank Madness. [[#7329](https://github.com/openra/openra/pull/7329)]
* Changed the chat beep sound. [[#7385](https://github.com/OpenRA/OpenRA/pull/7385)]
* Changed the spy plane to be non-targetable by AA weaponry. [[#7404](https://github.com/OpenRA/OpenRA/pull/7404)]
* Changed the icon for the `Debug` button to distinguish it from the `Options` button. [[#7554](https://github.com/openra/openra/pull/7554)]
* Replaced the build palette icon for the flak truck with art from the public domain. [[#7679](https://github.com/openra/openra/pull/7679)]

**Tiberian Dawn**

* Fixed beacon posters desaturation when opening the menu. [[#7480](https://github.com/openra/openra/pull/7480)]
* Fixed mapping errors on the map "Break of Day". [[#7413](https://github.com/openra/openra/pull/7413)]
* Fixed guard towers shooting an extra shot when killed. [[#7483](https://github.com/OpenRA/OpenRA/pull/7483)]
* Added missions GDI05a, Nod02a and Nod02b. [[#7415](https://github.com/OpenRA/OpenRA/pull/7415), [#7393](https://github.com/openra/openra/pull/7393), [#7437](https://github.com/openra/openra/pull/7437)]
* Added buildable, faction-specific construction yards when debug options are enabled. [[#7477](https://github.com/openra/openra/pull/7477)]

**Dune 2000**

* Fixed some minor tileset issues. [[#7259](https://github.com/openra/openra/pull/7259)], [[#7714](https://github.com/openra/openra/pull/7714)]
* Fixed harvesters getting killed when their assigned Carryall is killed during approach. [[#7421](https://github.com/openra/openra/pull/7421)]
* Fixed build palette overflows on tech capturing. [[#7384](https://github.com/OpenRA/OpenRA/pull/7384)]
* Fixed smoke trails and Deviator explosions to use the correct art. [[#7703](https://github.com/openra/openra/pull/7703)]
* Added "Enemy unit approaching" warning. [[#7170](https://github.com/openra/openra/pull/7170)]
* Added a new map: Battle for Dune. [[#7656](https://github.com/OpenRA/OpenRA/pull/7656)]
* Added "harvester insurance", meaning that a player receives a new harvester for free if their last one was eaten by a worm. [[#7664](https://github.com/openra/openra/pull/7664)]
* Changed the worm sign notification to only play when the sandworm comes into view. [[#7170](https://github.com/openra/openra/pull/7170), [#7524](https://github.com/openra/openra/pull/7524)]
* Changed the position of the Carryall in the starport production tab. [[#7388](https://github.com/openra/openra/pull/7388)]
* Changed infantry to only take 80% damage on rough terrain. [[#7331](https://github.com/openra/openra/pull/7331)]
* Changed the build palette design. [[#7384](https://github.com/OpenRA/OpenRA/pull/7384), [#7456](https://github.com/OpenRA/OpenRA/pull/7456), [#7541](https://github.com/OpenRA/OpenRA/pull/7541), [7693](https://github.com/OpenRA/OpenRA/pull/7693)]
* Changed the description in the mod chooser. [[#7540](https://github.com/OpenRA/OpenRA/pull/7540)]
* Changed harvesters spawned with refineries to be delivered by Carryalls instead. [[#7664](https://github.com/openra/openra/pull/7664)]
* Removed duplication from actor definitions. [[#7477](https://github.com/openra/openra/pull/7477)]

**Engine / Modding**

* Fixed sprite fonts leaking through mod switches. [[#7362](https://github.com/OpenRA/OpenRA/pull/7362)]
* Fixed a bug/exploit that allowed the player credits to overflow to a negative number. [[#7374](https://github.com/openra/openra/pull/7374)]
* Fixed wrong usage of the `Stream.Read` method. [[#7531](https://github.com/openra/openra/pull/7531)]
* Fixed scattering and nudging activities not cascading outwards when all paths are blocked. Also fixes exits of production buildings getting blocked. [[#7416](https://github.com/openra/openra/pull/7416)]
* Fixed first animation frame of sprites being omitted. [[#7483](https://github.com/OpenRA/OpenRA/pull/7483)]
* Fixed shadow frames not being checked separately throwing confusing sequence errors. [[#7581](https://github.com/OpenRA/OpenRA/pull/7581)]
* Fixed a crash when a unit is built within range of an upgrade source and does not accept the upgrade. [[#7702](https://github.com/OpenRA/OpenRA/pull/7702)]
* Fixed radar widget centering for non-square dimensions. [[#7710](https://github.com/OpenRA/OpenRA/pull/7710)]
* Added Reverses field to sequences for TS/RA2. [[#7732](https://github.com/OpenRA/OpenRA/pull/7732)]
* Added support for per-sequence animation defaults. [[#7700](https://github.com/OpenRA/OpenRA/pull/7700)]
* Added `OnDiscovered` and `OnPlayerDiscovered` triggers to the Lua API. [[#7492](https://github.com/OpenRA/OpenRA/pull/7492)]
* Added a new field `SpriteSequenceFormat` in mod.yaml for pluggable sequence definitions. [[#7631](https://github.com/OpenRA/OpenRA/pull/7631)]
* Added the ability for mod makers to group countries together for random country selection. [[#7476](https://github.com/OpenRA/OpenRA/pull/7476)]
* Added support for custom mod data definitions in mod.yaml. [[#7606](https://github.com/OpenRA/OpenRA/pull/7606)]
* Added support for indentation using spaces in .yaml files. [[#6984](https://github.com/openra/openra/pull/6984)]
* Added support for notifying the player when enemy units come into view. [[#7170](https://github.com/openra/openra/pull/7170)]
* Added new functions for playing in-game videos in the radar bin and showing floating texts on the map to the Lua API. [[#7156](https://github.com/openra/openra/pull/7156), [#7599](https://github.com/OpenRA/OpenRA/pull/7599)]
* Added support for faction-specific artwork variants. [[#7477](https://github.com/openra/openra/pull/7477)]
* Added support for faction specific actor type lists to the `EmitInfantryOnSell` trait. [[#7648](https://github.com/openra/openra/pull/7648])]
* Changed implicit tile definitions to explicit Clear tiles. [[#7707](https://github.com/OpenRA/OpenRA/pull/7707)]
* Changed the pathfinder as the first step of a larger performance and correctness overhaul. [[#7430](https://github.com/openra/openra/pull/7430)]
* Changed the `GivesBuildableArea` trait to work with non-building actors. [[#7155](https://github.com/openra/openra/pull/7155), [#7462](https://github.com/openra/openra/pull/7462)]
* Changed the `SoundOnDamageTransition` trait to support lists of sounds, from which one will be chosen at random. [[#7640](https://github.com/openra/openra/pull/7640)]
* Improved weapon ammo configuration. [[#7324](https://github.com/OpenRA/OpenRA/pull/7324)]
* Improved projectile definitions. [[#7639](https://github.com/OpenRA/OpenRA/pull/7639)]
* Replaced the `PlayMusicOnMapLoad` trait with a `PlayMusic` Lua API function. [[#6880](https://github.com/openra/openra/pull/6880)]
* Replaced the `TiberiumRefinery` and `OreRefinery` traits with a single `Refinery` trait. [[#7098](https://github.com/openra/openra/pull/7098)]
* Replaced the `RenderInfantry` and `RenderDisguise` traits with `WithInfantryBody` and `WithDisguisingInfantryBody`, respectively. [[#7638](https://github.com/openra/openra/pull/7638)]
* Replaced the legacy tileset extension parsing with a more flexible support for tileset-specific art. [[#7631](https://github.com/OpenRA/OpenRA/pull/7631), [#7733](https://github.com/OpenRA/OpenRA/pull/7733), [#7738](https://github.com/OpenRA/OpenRA/pull/7738), [#7741](https://github.com/OpenRA/OpenRA/pull/7741), [#7749](https://github.com/OpenRA/OpenRA/pull/7749)]
* Moved generic RTS code to the `OpenRA.Mods.Common` project. [[#7354](https://github.com/openra/openra/pull/7354), [#7435](https://github.com/openra/openra/pull/7435), [#7436](https://github.com/openra/openra/pull/7436), [#7564](https://github.com/openra/openra/pull/7564), [#7608](https://github.com/openra/openra/pull/7608)]
* Removed the unused `Movies:` lists. [[#7418](https://github.com/OpenRA/OpenRA/pull/7418)]
* Removed the deprecated `PerCellDamage` warhead type. [[#7318](https://github.com/OpenRA/OpenRA/pull/7318)]
* Removed `DeadBuildingState`. Use `WithDeathAnimation`. [[#7483](https://github.com/OpenRA/OpenRA/pull/7483)]
* Removed the legacy sidebar. Mods using it will have to port their UI to the new sidebar. [[#7461](https://github.com/openra/openra/pull/7461)]

**Utility and Packaging**

* Fixed a compilation error on old Mono 2.10 versions. [[#7357](https://github.com/OpenRA/OpenRA/pull/7357)]
* Fixed the uninstaller not working properly when the game was still running. [[#7510](https://github.com/openra/openra/pull/7510)]
* Fixed asset browser frame index being off by one compared to the sequence definitions. [[#7580](https://github.com/OpenRA/OpenRA/pull/7580)]
* Added a `--replay-metadata` utility command to parse the info block from replay files. [[#7458](https://github.com/OpenRA/OpenRA/pull/7458)]
* Added support for importing Dune 2000 maps with the new `--import-d2k-map` utility command. [[#7135](https://github.com/openra/openra/pull/7135)]
* Added `/lib` and `/lib64` to the search path for the lua library on Linux. [[#7652](https://github.com/openra/openra/pull/7652)]
* Added missing dependencies to Debian package. [[#7674](https://github.com/openra/openra/pull/7674)]

playtest-20150118
------------

**General Improvements**

* Fixed a glitch that caused the crash dialog to display when restarting after a settings change. [[#6888](https://github.com/openra/openra/pull/6888)]
* Fixed repairing unlinked bridges. [[#6789](https://github.com/openra/openra/pull/6789)]
* Fixed a bug that would cause an MCV to get stuck in a limbo state when it was sold at the same time that a building was placed. [[#6766](https://github.com/openra/openra/pull/6766)]
* Fixed a performance regression that was noticeable in laggy games. [[#6900](https://github.com/openra/openra/pull/6900)]
* Fixed some performance issues with the pathfinder logic. [[#6986](https://github.com/openra/openra/pull/6986)]
* Fixed passenger loaded into transports showing up on the radar minimap. [[#7010](https://github.com/openra/openra/pull/7010)]
* Fixed weird rocket physics in close combat infantry fights. [[#7009](https://github.com/openra/openra/pull/7009)]
* Fixed aircraft failing to attack targets that are within their minimum range. [[#7088](https://github.com/openra/openra/pull/7088)]
* Fixed vehicles being unable to move to nearby walled cells. [[#7045](https://github.com/openra/openra/pull/7045)]
* Fixed a division by zero error during plane repulsion calculations. [[#7113](https://github.com/openra/openra/pull/7113)]
* Fixed units hunting cloaked units. [[#7097](https://github.com/openra/openra/pull/7097)]
* Fixed a crash when observers were using development commands. [[#7149](https://github.com/openra/openra/pull/7149), [#7158](https://github.com/openra/openra/pull/7158)]
* Fixed GL_OUT_OF_MEMORY errors by disposing textures deterministically. [[#6830](https://github.com/openra/openra/pull/6830)]
* Fixed not being able to configure the production tab shortcut keys. [[#7215](https://github.com/openra/openra/pull/7215)]
* Fixed spamming messages into the debug.log file when opening the observer shroud selector drop down. [[#7236](https://github.com/openra/openra/pull/7236)]
* Fixed high CPU usage in the server loop on Linux. [[#7238](https://github.com/openra/openra/pull/7238)]
* Fixed a crash while kicking unresponsive players. [[#6946](https://github.com/OpenRA/OpenRA/pull/6946)]
* Fixed a crash when removing (OnEntered) ProximityTriggers. [[#7269](https://github.com/OpenRA/OpenRA/pull/7269)]
* Fixed drawing a selection rectangle when the mouse pointer leaves the minimap while changing the viewport. [[#7267](https://github.com/OpenRA/OpenRA/pull/7267)]
* Fixed a race condition in the map download code. [[#7265](https://github.com/OpenRA/OpenRA/pull/7265)]
* Fixed a crash with airdrop production that happened when the factory is destroyed in the same frame that the cargo actor is spawned. [[#7313](https://github.com/OpenRA/OpenRA/pull/7313)]
* Improved memory usage and performance in general. [[#6756](https://github.com/openra/openra/pull/6756), [#7071](https://github.com/openra/openra/pull/7071), [#7091](https://github.com/openra/openra/pull/7091), [#7093](https://github.com/openra/openra/pull/7093), [#7141](https://github.com/openra/openra/pull/7141), [#7232](https://github.com/openra/openra/pull/7232), [#7230](https://github.com/OpenRA/OpenRA/pull/7230),
[#7262](https://github.com/openra/openra/pull/7262), [#7203](https://github.com/OpenRA/OpenRA/pull/7203), [#7281](https://github.com/openra/openra/pull/7281), [#7288](https://github.com/openra/openra/pull/7288), [#7291](https://github.com/openra/openra/pull/7291), [#7334](https://github.com/openra/openra/pull/7334)]
* Added player name and color configuration to the Display settings. [[#6682](https://github.com/openra/openra/pull/6682)]
* Added info about spectators, playtime and password protection to the server browser. [[#6983](https://github.com/openra/openra/pull/6983)]
* Added a lobby option for disabling the "Short Game" mode. [[#6964](https://github.com/openra/openra/pull/6964)]
* Added an info video button for selected missions. [[#7072](https://github.com/openra/openra/pull/7072), [#7196](https://github.com/openra/openra/pull/7196)]
* Added a notification in the lobby chat window when port forwarding is not working properly. [[#7152](https://github.com/openra/openra/pull/7152)]
* Added support for hardware cursors for better mouse responsiveness. [[#7175](https://github.com/openra/openra/pull/7175)]
* Added the ability to connect to games from different mods from within the server browser. [[#7187](https://github.com/openra/openra/pull/7187)]
* Changed the unit composition for the AIs to include more advanced units. [[#6884](https://github.com/openra/openra/pull/6884)]
* Changed the key that toggles team chat back to Tab. [[#7039](https://github.com/openra/openra/pull/7039)]
* Changed the server browser to group games by mod and version. [[#7187](https://github.com/openra/openra/pull/7187)]
* Changed exiting from the single-player lobby will now take you to the single-player menu instead of the main menu. [[#7269](https://github.com/OpenRA/OpenRA/pull/7269)]
* Changed health bars to be two pixels shorter. [[#7269](https://github.com/OpenRA/OpenRA/pull/7269)]
* Removed the unsupported and buggy left-click mouse orders. [[#6949](https://github.com/openra/openra/pull/6949)]

**Red Alert:**

* Fixed glitches when attempting to chronoshift a deployed MAD tank. [[#6945](https://github.com/openra/openra/pull/6945)]
* Fixed incompatible map errors with Fort Lonestar and the Drop Zone maps. [[#6872](https://github.com/openra/openra/pull/6872)]
* Fixed a crash when playing the mission accomplished video in the first allies mission. [[#6966](https://github.com/openra/openra/pull/6966)]
* Fixed teleported enemy units not showing up at the intended destination under certain circumstances. [[#7042](https://github.com/openra/openra/pull/7042)]
* Fixed not being able to cycle stances for helicopters (defaults to HoldFire to save ammo). [[#7185](https://github.com/openra/openra/pull/7185)]
* Added the first Soviet campaign mission. [[#6796](https://github.com/openra/openra/pull/6796)]
* Added new stand-alone missions Survival 01 and 02. [[#6934](https://github.com/openra/openra/pull/6934), [#7164](https://github.com/OpenRA/OpenRA/pull/7164)]
* Added a flag decoration for KoTH or CTF-style games. [[#6878](https://github.com/openra/openra/pull/6878)]
* Added difficulty levels to the Allies03a mission. [[#7097](https://github.com/openra/openra/pull/7097)]
* Added country sub-factions. [[#7096](https://github.com/openra/openra/pull/7096)]
 * Allies (Deceptions) can build fake structures
    * England (Espionage) can build phase transports and British spies.
    * France (Concealment) can build mobile and advanced gap generators.
    * Germany (Technology) can build chrono tanks and the advanced chronosphere.
 * Soviets (Infantry) can call in paratroopers and use the spy plane.
    * Russia (Tanks) can call in armor air drops and build the MAD tank.
    * Ukraine (Demolitions) can call in parabombs and build demo trucks.
* Added "Enemy units approaching" notification to Fort Lonestar. [[#7180](https://github.com/openra/openra/pull/7180)]
* Added repair voice notifications when using the repair pad. [[#7298](https://github.com/openra/openra/pull/7298)]
* Removed bots on Hopes Anchor since they don't understand KotH rules and have pathfinding problems on this map. [[#7114](https://github.com/openra/openra/pull/7114)]

**Tiberian Dawn:**

* Fixed incompatible map errors with the Drop Zone maps. [[#6872](https://github.com/openra/openra/pull/6872)]
* Added new mission gdi03. [[#6795](https://github.com/openra/openra/pull/6795)]
* Added categories to the tilesets in the map editor. [[#7043](https://github.com/openra/openra/pull/7043)]
* Added some polish to mission gdi01. [[#7052](https://github.com/openra/openra/pull/7052)]
* Removed map Year 501. [[#6843](https://github.com/openra/openra/pull/6843)]

**Dune 2000:**

* Fixed prerequisites for Stealth Raider. [[#6892](https://github.com/openra/openra/pull/6892)]
* Fixed infantry showing a muzzle flash when ordered to stop shooting. [[#7090](https://github.com/openra/openra/pull/7090)]
* Fixed build palette icon glitches. [[#7085](https://github.com/openra/openra/pull/7085)]
* Fixed offset for fire animation on husks. [[#7284](https://github.com/OpenRA/OpenRA/pull/7284)]
* Fixed a passable cliff tile [[#7333](https://github.com/OpenRA/OpenRA/pull/7333)]
* Added more crate power-ups. [[#6856](https://github.com/openra/openra/pull/6856)]
* Added the Carryall unit. [[#6780](https://github.com/openra/openra/pull/6780), [#7033](https://github.com/openra/openra/pull/7033), [#7167](https://github.com/openra/openra/pull/7167)]
* Added the Sandworm. [[#6821](https://github.com/openra/openra/pull/6821), [#7126](https://github.com/openra/openra/pull/7126), [#7177](https://github.com/openra/openra/pull/7177), [#7220](https://github.com/openra/openra/pull/7220), [#7278](https://github.com/openra/openra/pull/7278)]
* Added more rifle infantry to the starting units. [[#7146](https://github.com/openra/openra/pull/7146)]
* Added two new maps: Kanly and Eyes of the Desert. [[#7220](https://github.com/openra/openra/pull/7220)]
* Added Lua scripted harvester delivery by Carryalls to the shellmap. [[#7178](https://github.com/OpenRA/OpenRA/pull/7178)]
* Added repair voice notifications when using the repair pad. [[#7298](https://github.com/openra/openra/pull/7298)]
* Added guarding voice notification. [[#7257](https://github.com/openra/openra/pull/7257)]
* Changed the Deviator unit to only change its target's allegiance temporarily. [[#6679](https://github.com/openra/openra/pull/6679)]
* Removed map Brimstone. [[#6843](https://github.com/openra/openra/pull/6843)]
* Removed factory dependency from starport orders. [[#7296](https://github.com/OpenRA/OpenRA/pull/7296)]
* Removed the healing ability from the barracks. [[#7336](https://github.com/OpenRA/OpenRA/pull/7336)]

**Engine / Modding:**

* Fixed incorrect ordering of trait dependency resolution. [[#6710](https://github.com/openra/openra/pull/6710)]
* Fixed hard-coded move cursor definitions for mobile actors. [[#7079](https://github.com/openra/openra/pull/7079)]
* Fixed one failed primary objective being not enough to fail the mission properly. [[#7081](https://github.com/openra/openra/pull/7081)]
* Fixed the `Parachutable` trait to work properly for vehicle drops. [[#7102](https://github.com/openra/openra/pull/7102)]
* Fixed the game dropping developers in single-player games when halting the executable on purpose. [[#7066](https://github.com/openra/openra/pull/7066)]
* Fixed bad behavior when using AnyUnitsAt in a frame end task [[#6905](https://github.com/openra/openra/pull/6905)]
* Added support for terrain height maps. [[#6855](https://github.com/openra/openra/pull/6855), [#6901](https://github.com/openra/openra/pull/6901)]
* Added a 'Launch.Connect' command-line parameter to directly connect to a server. [[#7121](https://github.com/openra/openra/pull/7121)]
* Added a cache of the initial path layer for faster path search startups. [[#7108](https://github.com/openra/openra/pull/7108)]
* Added `SpriteFont` measurements to perf.log. [[#6877](https://github.com/openra/openra/pull/6877)]
* Added support for unit testing. [[#6797](https://github.com/openra/openra/pull/6797)]
* Added measuring the `BuildDomains` method and long `TickRender` calls in perf.log. [[#6875](https://github.com/openra/openra/pull/6875), [#6876](https://github.com/openra/openra/pull/6876)]
* Added support for passengers to provide upgrades to their transport. [[#6770](https://github.com/openra/openra/pull/6770)]
* Added an option to set the facing of passengers relative to their transport when unloading. [[#6957](https://github.com/openra/openra/pull/6957)]
* Added Power, Proximity and KilledOrCaptured triggers to the Lua API. [[#6934](https://github.com/openra/openra/pull/6934)]
* Added a difficulty selector for single-player missions. [[#6934](https://github.com/openra/openra/pull/6934)]
* Added support for disabling traits with upgrades and upgrade levels. [[#6745](https://github.com/openra/openra/pull/6745), [#6750](https://github.com/openra/openra/pull/6750), [#6760](https://github.com/openra/openra/pull/6760), [#6768](https://github.com/openra/openra/pull/6768), [7018](https://github.com/openra/openra/pull/7018)]
* Added support for Tiberian Sun (hqvqa) FMVs. [[#6638](https://github.com/openra/openra/pull/6638)]
* Added and updated trait documentation. [[#6890](https://github.com/openra/openra/pull/6890), [#6995](https://github.com/openra/openra/pull/6995)]
* Added decloak interactions to Infiltrate and Demolition actions. [[#7138](https://github.com/openra/openra/pull/7138)]
* Added a configurable move delay to `AttackWanders`. [[#7222](https://github.com/openra/openra/pull/7222)]
* Changed the `AnnounceOnBuild` trait to only announce actors when they get built, not when they get created. [[#6851](https://github.com/openra/openra/pull/6851)]
* Changed the map importer to omit Health and Facing values from actors when they are at their default values. [[#7269](https://github.com/OpenRA/OpenRA/pull/7269)]
* Moved generic RTS code to the `OpenRA.Mods.Common` project. [[#6732](https://github.com/openra/openra/pull/6732), [#6733](https://github.com/openra/openra/pull/6733), [#6894](https://github.com/openra/openra/pull/6894), [#6897](https://github.com/openra/openra/pull/6897), [#6898](https://github.com/openra/openra/pull/6898), [#6906](https://github.com/openra/openra/pull/6906), [#6917](https://github.com/openra/openra/pull/6917), [#6921](https://github.com/openra/openra/pull/6921), [#6963](https://github.com/openra/openra/pull/6963), [#7013](https://github.com/openra/openra/pull/7013), [#7036](https://github.com/openra/openra/pull/7036), [#7106](https://github.com/openra/openra/pull/7106), [#7107](https://github.com/openra/openra/pull/7107), [#7122](https://github.com/openra/openra/pull/7122), [#7129](https://github.com/openra/openra/pull/7129), [#6964](https://github.com/openra/openra/pull/6964), [#7153](https://github.com/openra/openra/pull/7153), [#7157](https://github.com/openra/openra/pull/7157), [#7162](https://github.com/openra/openra/pull/7162), [#7194](https://github.com/openra/openra/pull/7194), [#7254](https://github.com/openra/openra/pull/7254), [#7263](https://github.com/openra/openra/pull/7263), [#7271](https://github.com/openra/openra/pull/7271), [#7282](https://github.com/openra/openra/pull/7282), [#7295](https://github.com/openra/openra/pull/7295), [#7316](https://github.com/openra/openra/pull/7316), [#7337](https://github.com/openra/openra/pull/7337), [#7307](https://github.com/openra/openra/pull/7307)]
* Removed the `BelowUnits` trait, which has been replaced by per-sequence ZOffsets. [[#6456](https://github.com/openra/openra/pull/6456)]
* Merged Selectable and UseAsShellmap into one MapVisibility bit field. Map format incremented to revision 7. [[#7134](https://github.com/openra/openra/pull/7134)]

**Utility and Packaging**

* Fixed a crash in the Utility when creating minimaps for some maps. [[#6861](https://github.com/openra/openra/pull/6861)]
* Fixed build failures due to a bug in mono 3.10. [[#6931](https://github.com/openra/openra/pull/6931)]
* Updated the bundled MaxMind GeoIP2 library to version 2.1.0. [[#6902](https://github.com/openra/openra/pull/6902)]

release-20141029
----------------

**General Improvements (all mods):**

* Fixed actors remaining in control groups after they have been captured. [#5991]
* Fixed issues that occur when aircraft are outside the map borders. [#5993]
* Fixed map-placed structures being unsellable. [#6014]
* Fixed buildings being selected when drag-selecting an MCV. [#6052]
* Fixed a glitch that prevented the AI from repairing buildings damaged by support powers. [#6085]
* Fixed Obelisks and Tesla Coils not looking for new targets when the current one goes out of range. [#6127]
* Fixed a glitch that caused idle overlays to display during actor transformations. [#6151]
* Fixed a server glitch that could kick all players when starting a game. [#6271]
* Fixed units killed when surrendering counting towards end game statistics. [#6274]
* Fixed laser zaps being visible under the fog. [#6304]
* Fixed a shroud glitch when the clear and reset shroud cheats were used repeatedly. [#6310]
* Fixed cloaked APCs remaining hidden when they unload passengers. [#6358]
* Fixed several glitches with unit selection for observers. [#6426]
* Fixed issues with paradropped crates landing on units that cannot collect them. [#6437]
* Fixed the beacon placement mode not canceling when right-clicking. [#6506]
* Fixed beacons not being removed when support aircraft have been shot down. [#6505]
* Fixed craters and scorch marks being rendered above resources. [#6323]
* Fixed background color of FMV player. [#6220]
* Fixed the AI using support powers on cloaked units that it cannot see. [#6488]
* Fixed crashes that occurred on maps with a very small cordon. [#6334, #6548, #6550]
* Fixed mine and explosion crate damage. [#6606]
* Fixed units teleporting into transports. [#6528, #6662]
* Fixed transport helicopters ignoring an unload order while they are flying. [#6690]
* Fixed tanks not crushing sandbags, fences etc. when driving over them at certain angles. [#6767]
* Fixed the loss of CTRL+NUMBER control groups when transforming units such as MCVs. [#6765]
* Fixed a crash when double-clicking a replay with an unknown map. [#6800]
* Fixed missing slider thumb button. [#6814]
* Fixed being able to start missions with invalid rules. [#6832]
* Fixed passengers revealing shroud at their original position when exiting from a transport. [#6838]
* Added a flashing effect to actors before they are demolished by C4. [#5904]
* Added notifications when the lobby options are changed. [#6108, #6217, #6446]
* Added configuration settings for the build palette hotkeys. [#6129]
* Added tab completion for player names and console commands to chat widgets. [#6281, #6347]
* Added weapon reload times decreasing and weapon accuracy increasing with rising experience/veterancy. [#6079, #6344, #6510]
* Added checks to prevent players from selecting colors that are too similar to other players or the terrain. [#6239, #6512]
* Added a debug option to show the amount of damage received by actors during attacks. [#6388]
* Added support for pasting text into input fields. [#6441]
* Added a setting to also zoom the mouse cursor when pixel doubling is enabled. [#6266]
* Added a dynamic search field to the map chooser. [#6504, #6676]
* Added a button click sound when operating scrollbars and dismissing drop-down panels. [#6621, #6623]
* Added a simpler tooltip display for single-player missions. [#6613]
* Added a new force-move order for entering transports that will cause units to enter nearby transports if the selected one is already full. [#6528]
* Improved in-game menus. [#6059, #6335, #6360]
* Improved the handling of unresponsive clients, who will now be dropped after 90 seconds without network traffic. [#6546]
* Improved the observer sidebar. [#6737]
* Improved error messages when asset-download connections fail. [#6489]
* Changed replay maximum playback speed. [#5850]
* Changed the download dialog to scale units of measurement. [#6399]
* Changed the default lobby text focus to the chat text field. [#6053]
* Changed turreted units to move their turret to face forward after they have finished attacking. [#6503]
* Changed harvesters to start harvesting when they are built from a factory. [#6634]
* Removed ability to install music while a game is in progress to prevent players getting kicked during installation. [#6150, #6522]
* Removed the ability to record games started from the single-player mission menu to avoid spoilers and crashes due to desyncs. [#6210]

**Red Alert**

* Fixed boats being built at the submarine pen instead of the shipyard and vice versa. [#6035]
* Fixed cloaked units getting detected by chronosphere or iron curtain cursors [#6074]
* Fixed MAD tanks misbehaving with multiple deploy orders [#6094]
* Fixed aircraft flight separation. [#6087]
* Fixed planes taking off on their own when ordered to return to base using hotkeys. [#6160]
* Fixed an exploit where minelayer preview overlays would reveal enemy units under fog. [#6309]
* Fixed the unread news button blinking in a too subtle color. [#6279]
* Fixed a shore line tile having a bogus river terrain definition thus breaking landing crafts. [#6351]
* Fixed only turrets of tanks being drawn on top of the landing craft during unload. [#6428]
* Added a new sidebar [#5972, #6543]
* Added Soviet kennel for training dogs. [#6070]
* Added infantry crushing to the Light Tank, APC, and both Minelayers. [#6123]
* Added tech level prerequisites to certain crates. [#6189]
* Added spy ability: infiltrate power plant to disable power for 30 seconds. [#6202]
* Added chinooks to the desert shellmap. Watch out for something special on Halloween! [#6378]
* Added cloak detection to all defensive buildings. [#6414]
* Added an invulnerability crate. [#6556]
* Added briefing videos to the campaign mission selector. [#6706]
* Added additional sound effects. [#6799]
* Added new and updated multi-player maps. [#6477, #6841]
* Improved single-player mission selection. [#6377, #6379, #6552, #6699, #6722, #6762, #6748]
* Changed planes/helicopters to build from the same production queue. [#6035]
* Changed conquest victory conditions so that support buildings will not need to be destroyed to win. [#6414]
* Changed price (and build time) of Yak and Hind from $1000 to $1350. [#6414]
* Changed Longbow hit points from 150 to 120. [#6414]
* Changed Hind hit points from 150 to 100. [#6414]
* Changed projectile speed of AA gun so it misses less often. [#6414]
* Changed defense queue production bar from sky blue to grey. [#6557]
* Changed demolition trucks to explode when targeted with an Iron Curtain. [#6556]
* Removed Tanya's ability to plant C4 on vehicles. [#6414, #6607]
* Removed the ability to add bots to the Poland Raid and Burlesca maps, where they can have serious performance issues. [#6215]
* Removed a number of maps that had various issues. [#6842]

**Tiberian Dawn:**

* Fixed a map glitch in Sea & Cake. [#6088]
* Fixed Apache's guns being blocked by walls. [#6194]
* Fixed duplicated click sounds when selecting production tabs. [#6321]
* Fixed graphics glitches with the gunboat. [#6772]
* Added statistics dialog for replays and observers. [#6397]
* Added a "Civilian building captured" EVA notification. [#6451]
* Added briefing videos to the campaign mission selector. [#6706]
* Improved single-player mission selection. [#6284, #6306, #6324, #6325, #6326, #6327, #6328, #6699, #6762, #6769, #6835]
* Changed balancing for Flame and Stealth Tanks. [#6009, #6010]
* Changed hitpoints for the Commando unit from 200 to 150. [#6649]
* Changed price for the Recon Bike from $500 to $600. [#6825]
* Changed damage within the hit area for Ion Cannon. [#5941]
* Changed the advanced power plant's footprint to match the original game. [#6230]
* Changed conquest victory conditions so that support buildings will not need to be destroyed to win. [#6414]
* Reduced volume of cash tick sounds. [#6627]

**Dune 2000:**

* Fixed some broken tiles. [#6026]
* Fixed Atreides barracks build animation. [#6042]
* Fixed errors in infantry animations. [#6331, #6371, #6418]
* Added a new Arrakis logo for load screen and mod chooser. [#6091]
* Added tech level prerequisites to certain crates. [#6189]
* Added support for capturable technology. [#5891]
* Added new maps. [#6026, #6844]
* Changed AI unit composition. [#6007]
* Changed ornithopter airstrike. [#6315]
* Changed building footprints for the Palace and Starport. [#6244]

**Engine / Modding:**

* Fixed breaking the select actor hotkeys when the shroud was disabled. [#6098]
* Fixed reporting of wav audio track length. [#6089]
* Fixed compilation errors when using Mono 3.6. [#6313]
* Fixed infantry not unloading into proper subcells. [#6208]
* Fixed missing debug symbols when compiling with an IDE under Unix. [#6392]
* Fixed an OpenAL related crash on Windows 8.1 64-bit edition. [#6513]
* Fixed a crash when using curly braces in player names [#6526]
* Fixed maps with invalid rules not being recognized as such and crashing the game. They will be flagged in the lobby as incompatible instead. [#6788]
* Added more flexibility to Missile logic. [#6471]
* Added much more flexibility to crate rewards. [#5921]
* Added support for an actor upgrade system to allow purchasing unit and building upgrades. [#6110, #6474]
* Added support for selling non-building actors. [#6065]
* Added support for IMA ADPCM audio. [#6173]
* Added support for the C&C Generals .big package format. [#6255]
* Added `BuildAtProductionType` parameter to restrict production to a specific factory. [#6035]
* Added `MaxSpread` parameter to warheads for more control over maximum area of damage. [#5941]
* Added `ClonesProducedUnits` trait that implements the RA2 cloning vat logic. [#5910]
* Added a `MovesToShroud` property to Mobile, Helicopter, and Plane to prevent move orders into the shroud. [#6022]
* Added a dedicated `Power` trait for specifying power usage / generation. [#6133]
* Added support for custom warhead types. [#6030]
* Added support for configurable infantry sub-cells in `mod.yaml`. [#6100]
* Added smarter and more configurable decisions on where the AI should place support powers. [#5867]
* Added diplomatic stance checks to weapons and warheads to control friendly fire. [#6162]
* Added support for FMV (full-motion video) playback to the asset browser. [#6643]
* Added support for mods to add their own sprite format parsers in their mod dll. [#6673]
* Added additional trait documentation. [#5999, #6675, #6681]
* Improved compression of all loose SHPs. [#5997]
* Improved configurability of infantry sequences and explosion effects. [#5973, #6396, #5937]
* Improved support for units dropping crates on death [#6152]
* Improved performance and memory usage. [#5851, #5853, #5985, #6698, #6758]
* Improved the new Lua API. [#6059, #6188, #6201, #6556, #6574, #6598, #6650, #6736, #6762, #6776]
* Changed weapon versus definitions to use integer percentages (50 instead of 50%). [#6265]
* Renamed `InfDeath` attributes to `DeathTypes`. [#6372]
* Moved `SellSounds` from `Building` to `Sellable`. [#6362]
* Moved generic RTS code to the `OpenRA.Mods.Common` project. [#6511, #6493, #6521, #6536, #6632, #6640, #6663,
#6667, #6705, #6714, #6723, #6727, #6852]
* Removed special case `RenderInfantryProne` and `RenderInfantryPanic`.  `RenderInfantry` now provides the required functionality. [#6224]
* Removed `RemoveImmediately` trait and replaced it with `KillsSelf`. [#6556]
* Removed the legacy Lua API. [#6786]

**Map editor:**

* Fixed crashes when encountering unknown tile templates. [#6824]

**Utility and Packaging**

* Fixed a crash when importing legacy maps. [#6143]
* Fixed breakage in the --png command. [#6847]
* Added a new `--generate-dps-table` command that will calculate damage per second data for each type of actor and export it to a .csv file. [#6534]
* Added a `utility.cmd` script for better usability of the command line tool on Windows. [#6764]
* Changed the crash-detection handling by moving it into external launchers. [#6791] 
* Improved the OSX application package. [#6300, #6307, #6438, #6452]
* Removed the obsolete `--transpose` command from the utility program. [#6673]

Changes from earlier releases can be found on the [Historical Changelogs](https://github.com/OpenRA/OpenRA/wiki/Historical-Changelogs) page.