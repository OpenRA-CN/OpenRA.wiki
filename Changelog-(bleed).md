This is the changelog for the development branch. The changelog for the stable release is [here](Changelog). Archived changelogs from previous releases can be found on the [historical changelogs](Historical-Changelogs) page

Next
-------

**General Improvements**

* Fixed a bug that allowed any passenger type to enter any transport. [[#12275](https://github.com/OpenRA/OpenRA/pull/12275)]
* Fixed a bug that could cause engineers to repair enemy buildings. [[#12535](https://github.com/OpenRA/OpenRA/pull/12535)]
* Fixed render glitches after starting multiplayer games with explored map enabled. [[#12148](https://github.com/OpenRA/OpenRA/pull/12148)]
* Fixed passengers of captured/hijacked actors not showing the correct playercolor. [[#12292](https://github.com/OpenRA/OpenRA/pull/12292)]
* Fixed a potential crash related to smudges and terrain. [[#12354](https://github.com/OpenRA/OpenRA/pull/12354), [#12398](https://github.com/OpenRA/OpenRA/pull/12398)]
* Fixed replay browser crashing on invalid replays. They are simply ignored now. [[#12357](https://github.com/OpenRA/OpenRA/pull/12357)]
* Fixed team messages not being displayed in replays. [[#12457](https://github.com/OpenRA/OpenRA/pull/12457)]
* Fixed helicopters not being targetable at the north edge of the map. [[#12458](https://github.com/OpenRA/OpenRA/pull/12458)]
* Fixed air bursts leaving smudges on the ground. [[#12553](https://github.com/OpenRA/OpenRA/pull/12533)]
* Added tooltips to map resources. [[#12103](https://github.com/OpenRA/OpenRA/pull/12103)]
* Changed replay percentage to show as a tooltip. [[#12096](https://github.com/OpenRA/OpenRA/pull/12096)]
* Changed sounds originating from shellmaps to be muted. [[#12465](https://github.com/OpenRA/OpenRA/pull/12465)]
* Changed in-game sounds to be muted when the menu is opened. [[#12465](https://github.com/OpenRA/OpenRA/pull/12465)]
* Improved out-of-memory logging. [[#12014](https://github.com/OpenRA/OpenRA/pull/12014)]
* Improved in-game performance and memory usage. [[#12499](https://github.com/OpenRA/OpenRA/pull/12499)]
* Replaced an exception with a debug log message when the game is unable to place a starting unit on a map. [[#12179](https://github.com/OpenRA/OpenRA/pull/12179)]
* Removed the `Server.Timeout` launch parameter/configuration setting. [[#12460](https://github.com/OpenRA/OpenRA/pull/12460)]
* Removed the "Show shellmap" option. [[#12465](https://github.com/OpenRA/OpenRA/pull/12465)]

**Tiberian Dawn**

* Fixed mission issues. [[#12023](https://github.com/OpenRA/OpenRA/pull/12023)]
* Fixed the sounds played during an ion cannon attack. [[#11991](https://github.com/OpenRA/OpenRA/pull/11991)]
* Fixed reveal range of chinook husks. [[#12217](https://github.com/OpenRA/OpenRA/pull/12217)]
* Changed aircraft to reveal shroud from the point on the ground below them. [[#12432](https://github.com/OpenRA/OpenRA/pull/12432)]
* Replaced misplaced temperate trees with desert ones on map Minus Two. [[#12052](https://github.com/OpenRA/OpenRA/pull/12052)]
* Removed the shellmap. [[#12465](https://github.com/OpenRA/OpenRA/pull/12465)]

**Red Alert**

* Fixed asset installation on 32 bit windows and with original RA CDs. [[#12484](https://github.com/OpenRA/OpenRA/pull/12484)]
* Fixed potential crash in Monster Tank Madness. [[#12511](https://github.com/OpenRA/OpenRA/pull/12511)]
* Fixed crash related to minelayers. [[#12486](https://github.com/OpenRA/OpenRA/pull/12486)]
* Fixed reveal range of chinook husks. [[#12217](https://github.com/OpenRA/OpenRA/pull/12217)]
* Fixed Mechanic and Medic so they cannot heal enemy units. [[#12339](https://github.com/OpenRA/OpenRA/pull/12339)]
* Fixed Rush and Naval AI building redundant structures and made AI build Gap Generators. [[#12216](https://github.com/OpenRA/OpenRA/pull/12216)]
* Fixed mines appearing to enemy players through the fog when first placed. [[#12171](https://github.com/OpenRA/OpenRA/pull/12171)]
* Fixed rocket soldiers to follow enemies less aggressively. [[#12376](https://github.com/OpenRA/OpenRA/pull/12376)]
* Fixed 120mm bullets not harming infantry. [[#12348](https://github.com/OpenRA/OpenRA/pull/12348)]
* Added technicians which will now spawn instead of civillians when a building is sold. [[#12174](https://github.com/OpenRA/OpenRA/pull/12174)]
* Changed aircraft to reveal shroud from the point on the ground below them. [[#12432](https://github.com/OpenRA/OpenRA/pull/12432)]
* Changed names of Shipyard to Naval Yard and Transport Helicopter to Chinook. [[#12469](https://github.com/OpenRA/OpenRA/pull/12469)]
* Changed the Lonestar AI to really sell the walls instead of pretending to. [[#12234](https://github.com/OpenRA/OpenRA/pull/12234)]
* Changed civilian buildings to spawn civilians when destroyed. [[#12352](https://github.com/OpenRA/OpenRA/pull/12352)]
* Changed units to be aware of and avoid friendly mines. [[#12337](https://github.com/OpenRA/OpenRA/pull/12337)]
* Changed nuke to damage trees in a larger radius. [[#12467](https://github.com/OpenRA/OpenRA/pull/12467)]
* Changed map pool:
 * Fixed map author name and removed ore below the ore mines on `Pie Of Animosity`. [[#12249](https://github.com/OpenRA/OpenRA/pull/12249)]
 * Fixed map author name on `Nine Lives`. [[#12332](https://github.com/OpenRA/OpenRA/pull/12332)]
 * Fixed tiling errors on `Doubles` and `Winter Storm`. [[#12191](https://github.com/OpenRA/OpenRA/pull/12191), [#12291](https://github.com/OpenRA/OpenRA/pull/12291)]
 * Fixed tiling error on the map 'Behind the Veil`. [[#12331](https://github.com/OpenRA/OpenRA/pull/12331)]
 * Removed misplaced ore on `Dual Cold Front`. [[#12218](https://github.com/OpenRA/OpenRA/pull/12218)]
 * Removed the `Bloody Delta` map. [[#12285](https://github.com/OpenRA/OpenRA/pull/12285)]
* Changed balancing:
 * Increased cost for allied static defenses (except the AA gun) by $200 each. [[#12470](https://github.com/OpenRA/OpenRA/pull/12470)]

**Dune 2000**

* Fixed protected lobby, spawnpoint and colorpicker symbol offsets. [[#12172](https://github.com/OpenRA/OpenRA/pull/12172)]
* Added new Shellmap. [[#12001](https://github.com/OpenRA/OpenRA/pull/12001)]
* Changed building build menu icon order to be more logical. [[#12534](https://github.com/OpenRA/OpenRA/pull/12534)]
* Balancing:
 * Changed Saboteurs, Fremen and Stealth Raiders to uncloak when receiving damage. [[#12290](https://github.com/OpenRA/OpenRA/pull/12290)]
* Removed redundant duplicate chrome yaml files. [[#12175](https://github.com/OpenRA/OpenRA/pull/12175)]

**Engine / Modding**

* Fixed AI being unable to activate AllowMultiple support powers. [[#12452](https://github.com/OpenRA/OpenRA/pull/12452)]
* Fixed AI support power targeting on `RectangularIsometric` maps. [[#12452](https://github.com/OpenRA/OpenRA/pull/12452)]
* Fixed `HeliReturnToBase` not exposing a host actor parameter. [[#12162](https://github.com/OpenRA/OpenRA/pull/12162)]
* Fixed cloaked units uncloaking on damage instead of only on `DamageState` change. [[#12161](https://github.com/OpenRA/OpenRA/pull/12161)]
* Fixed transparency of `LaserZap` beams being hard-coded. [[#11912](https://github.com/OpenRA/OpenRA/pull/11912)]
* Fixed crashing on bogus projectile angles (modders are still advised to use values between -255 and 255). [[#11821](https://github.com/OpenRA/OpenRA/pull/11821)]
* Fix the asset browser crashing instead of displaying an error. [[#12098](https://github.com/OpenRA/OpenRA/pull/12098)]
* Fixed sprite barrels ignoring turret/actor orientation in previews. [[#12155](https://github.com/OpenRA/OpenRA/pull/12155)]
* Fixed some aspects of the carryall logic. [[#12396](https://github.com/OpenRA/OpenRA/pull/12396)]
* Added support for loading .mix files from .oramod archives. [[#12007](https://github.com/OpenRA/OpenRA/pull/12007)]
* Added support for improved gap generator behaviour. [[#12307](https://github.com/OpenRA/OpenRA/pull/12307), [#12411](https://github.com/OpenRA/OpenRA/pull/12411)]
* Added support for stances to `JamsRadar`. [[#11926](https://github.com/OpenRA/OpenRA/pull/11926)]
* Added a flag to all the `WithVoxel*` traits to disable automatically generating shadows. [[#12062](https://github.com/OpenRA/OpenRA/pull/12062)]
* Added a number of features to the `LaserZap` projectile. [[#12068](https://github.com/OpenRA/OpenRA/pull/12068)]
* Added support for multiple fire animations in `WithInfantryBody`. [[#11974](https://github.com/OpenRA/OpenRA/pull/11974)]
* Added support for subtraction of two CPos in Lua. [[#12156](https://github.com/OpenRA/OpenRA/pull/12156)]
* Added support for applying a target flash to actors through lua. [[#12112](https://github.com/OpenRA/OpenRA/pull/12112)]
* Added an `UpgradeOnMovement` trait. [[#11886](https://github.com/OpenRA/OpenRA/pull/11886)]
* Added upgrade support to `Tooltip`. [[#11984](https://github.com/OpenRA/OpenRA/pull/11984)]
* Added support for customizing the initial facing of multiplayer starting units. [[12434](https://github.com/OpenRA/OpenRA/pull/12434)]
* Added an `AllowSnapping` property to missile projectiles. [[#12377](https://github.com/OpenRA/OpenRA/pull/12377)]
* Added support for target tracking to the `AreaBeam` projectile. [[#12158](https://github.com/OpenRA/OpenRA/pull/12158)]
* Moved most UI metrics to common. [[#11975](https://github.com/OpenRA/OpenRA/pull/11975)]
* Moved the production icon and tooltip description from `Tooltip` to `Buildable`. [[#12141](https://github.com/OpenRA/OpenRA/pull/12141), [#12258](https://github.com/OpenRA/OpenRA/pull/12258)]
* Moved several trait interfaces etc. from engine to mod code. [[#12268](https://github.com/OpenRA/OpenRA/pull/12268), [#12284](https://github.com/OpenRA/OpenRA/pull/12284), [#12287](https://github.com/OpenRA/OpenRA/pull/12287)]
* Changed `Bullet.Angle` field to `LaunchAngle`. [[#12004](https://github.com/OpenRA/OpenRA/pull/12004)]
* Renamed the `TracksTarget` field on the `LaserZap` projectile to `TrackTarget`. [[#12158](https://github.com/OpenRA/OpenRA/pull/12158)]
* Replaced or removed problematic `DelayedAction` in several places throughout the code. [[#12309](https://github.com/OpenRA/OpenRA/pull/12309), [#12341](https://github.com/OpenRA/OpenRA/pull/12341), [#12305](https://github.com/OpenRA/OpenRA/pull/12305), [#12355](https://github.com/OpenRA/OpenRA/pull/12355)]
* Replaced the use of camera actors for shroud reveal in the `NukePower` trait with an effect. [[#12355](https://github.com/OpenRA/OpenRA/pull/12355)]
* Replaced `WithBuildingExplosion` with footprint support on `Explodes`. Be aware that there is no automatic update rule for this change and it will require manual intervention. [[#12338](https://github.com/OpenRA/OpenRA/pull/12338)]
* Refactored some aspects of activities. [[#12315](https://github.com/OpenRA/OpenRA/pull/12315)]
* Refactored upgrades to replace upgrade levels with upgrade conditions. [[#12381](https://github.com/OpenRA/OpenRA/pull/12381), [#12396](https://github.com/OpenRA/OpenRA/pull/12396), [#12406](https://github.com/OpenRA/OpenRA/pull/12406), [#12448](https://github.com/OpenRA/OpenRA/pull/12448), [#12449](https://github.com/OpenRA/OpenRA/pull/12449), [#12451](https://github.com/OpenRA/OpenRA/pull/12451), [#12462](https://github.com/OpenRA/OpenRA/pull/12462), [#12477](https://github.com/OpenRA/OpenRA/pull/12477), [#12497](https://github.com/OpenRA/OpenRA/pull/12497)]

**Packaging & Utility**

* Added Lint check for invalid map rules. [[#12136](https://github.com/OpenRA/OpenRA/pull/12136)]
* Added Lint check for invalid projectile launch angles. [[#12004](https://github.com/OpenRA/OpenRA/pull/12004)]
* Added the `LargeAddressAware` flag to all object files. [[#12138](https://github.com/OpenRA/OpenRA/pull/12138)]
* Added Open Age Ratings Service metadata to Linux packages. [[#12044](https://github.com/OpenRA/OpenRA/pull/12044)]
* Added mipsel architecture support. [[#12441](https://github.com/OpenRA/OpenRA/pull/12441)]
* Added API and auto-complete description generator for ZeroBrane Studio.  [[#11686](https://github.com/OpenRA/OpenRA/pull/11686)]
* Added work-around for Open.Nat installation by nuget failing randomly. [[#12505](https://github.com/OpenRA/OpenRA/pull/12505)]
* Updated the bundled `SharpFont` library to version 4.0.1. [[#11932](https://github.com/OpenRA/OpenRA/pull/11932)]
* Changed installation to abort if .NET 4.5 isn't installed. [[#12491](https://github.com/OpenRA/OpenRA/pull/12491)]
* Replaced the `--actor-yaml` utility command with `--resolved-rules`, `--resolved-sequences`, and `--resolved-weapons` commands [[#12377](https://github.com/OpenRA/OpenRA/pull/12377)].

**Dedicated Server**

* Fixed an exploit that allowed people to lock down a server so that players could not join anymore. [[#12459](https://github.com/OpenRA/OpenRA/pull/12459)]
* Removed the unneeded `AllowPortForward` parameter. [[#12323](https://github.com/OpenRA/OpenRA/pull/12323)]