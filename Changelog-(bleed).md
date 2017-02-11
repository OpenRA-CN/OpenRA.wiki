This is the **changelog for the development branch** not the [changelog for the stable release](https://github.com/OpenRA/OpenRA/wiki/Changelog). Archived changelogs from previous releases can be found on the [historical changelogs](https://github.com/OpenRA/OpenRA/wiki/Historical-Changelogs) page

Next
-------

**General Improvements**

* Fixed a bug that allowed any passenger type to enter any transport. [[#12275](https://github.com/OpenRA/OpenRA/pull/12275)]
* Fixed a bug that could cause a crash when unloading cargo from units with multiple cloaks. [[#12711](https://github.com/OpenRA/OpenRA/pull/12711)]
* Fixed a bug that could cause engineers to repair enemy buildings. [[#12535](https://github.com/OpenRA/OpenRA/pull/12535)]
* Fixed render glitches after starting multiplayer games with explored map enabled. [[#12148](https://github.com/OpenRA/OpenRA/pull/12148)]
* Fixed that a move flash was shown when nudging units via building place order. [[#12712](https://github.com/OpenRA/OpenRA/pull/12712)]
* Fixed passengers of captured/hijacked actors not showing the correct playercolor. [[#12292](https://github.com/OpenRA/OpenRA/pull/12292)]
* Fixed a potential crash related to smudges and terrain. [[#12354](https://github.com/OpenRA/OpenRA/pull/12354), [#12398](https://github.com/OpenRA/OpenRA/pull/12398)]
* Fixed replay browser crashing on invalid replays. They are simply ignored now. [[#12357](https://github.com/OpenRA/OpenRA/pull/12357)]
* Fixed team messages not being displayed in replays. [[#12457](https://github.com/OpenRA/OpenRA/pull/12457)]
* Fixed helicopters not being targetable at the north edge of the map. [[#12458](https://github.com/OpenRA/OpenRA/pull/12458)]
* Fixed air bursts leaving smudges on the ground. [[#12553](https://github.com/OpenRA/OpenRA/pull/12533)]
* Fixed stored resources getting lost when selling refineries. [[#12624](https://github.com/OpenRA/OpenRA/pull/12624)]
* Fixed crashes that could occur when interacting with the UI whilst connected to IRC. [[#12318](https://github.com/OpenRA/OpenRA/pull/12318)]
* Fixed weather particle positions when scrolling while paused. [[#12713](https://github.com/OpenRA/OpenRA/pull/12713)]
* Fixed client drops stalling the game for other players. [[#12677](https://github.com/OpenRA/OpenRA/pull/12677)]
* Added tooltips to map resources. [[#12103](https://github.com/OpenRA/OpenRA/pull/12103)]
* Added support for HiDPI displays. [[#12501](https://github.com/OpenRA/OpenRA/pull/12501)]
* Added check for 64 bit OS to optional system info transmission. [[#12610](https://github.com/OpenRA/OpenRA/pull/12610)]
* Changed replay percentage to show as a tooltip. [[#12096](https://github.com/OpenRA/OpenRA/pull/12096)]
* Changed sounds originating from shellmaps to be muted. [[#12465](https://github.com/OpenRA/OpenRA/pull/12465)]
* Changed in-game sounds to be muted when the menu is opened. [[#12465](https://github.com/OpenRA/OpenRA/pull/12465)]
* Changed "Debug" prefix to "Battlefield Control" for gameplay notifications. [[#12643](https://github.com/OpenRA/OpenRA/pull/12643)]
* Improved out-of-memory logging. [[#12014](https://github.com/OpenRA/OpenRA/pull/12014)]
* Improved in-game performance and memory usage. [[#12499](https://github.com/OpenRA/OpenRA/pull/12499), [#12599](https://github.com/OpenRA/OpenRA/pull/12599)]
* Replaced an exception with a debug log message when the game is unable to place a starting unit on a map. [[#12179](https://github.com/OpenRA/OpenRA/pull/12179)]
* Removed the `Server.Timeout` launch parameter/configuration setting. [[#12460](https://github.com/OpenRA/OpenRA/pull/12460)]
* Removed the "Show shellmap" option. [[#12465](https://github.com/OpenRA/OpenRA/pull/12465)]
* Removed the filename from error messages in the asset browser. [[#12646](https://github.com/OpenRA/OpenRA/pull/12646)]

**Tiberian Dawn**

* Fixed mission issues. [[#12023](https://github.com/OpenRA/OpenRA/pull/12023)]
* Fixed the sounds played during an ion cannon attack. [[#11991](https://github.com/OpenRA/OpenRA/pull/11991)]
* Fixed reveal range of chinook husks. [[#12217](https://github.com/OpenRA/OpenRA/pull/12217)]
* Changed aircraft to reveal shroud from the point on the ground below them. [[#12432](https://github.com/OpenRA/OpenRA/pull/12432)]
* Replaced misplaced temperate trees with desert ones on map Minus Two. [[#12052](https://github.com/OpenRA/OpenRA/pull/12052)]
* Removed the shellmap. [[#12465](https://github.com/OpenRA/OpenRA/pull/12465)]
* Overhauled the obelisk attack behaviour. [[#12697](https://github.com/OpenRA/OpenRA/pull/12697)]
* Changed balance [[#12536](https://github.com/OpenRA/OpenRA/pull/12536), [#12562](https://github.com/OpenRA/OpenRA/pull/12562)]:
 * Added stealth detection to Temple of Nod.
 * Changed artillery minimum range from 2c896 to 3c0.
 * Mammoth tank HP increased from 800 to 870.
 * Ion cannon recharge time increased from 3:00 to 4:30.
 * Nuke recharge timer increased from 5 to 6.
 * Nuke area base damage increased from 100 to 110. (First spread damage 'wave')
 * Nuke area damage falloff curve flattened (more damage to target further away from impact). (First spread damage 'wave')
 * Airstrike timer increased from 3:30 to 4:00.
 * Commando weapon range increased from 6c0 to 8c0.
 * Commando weapon projectile speed increased from 1c682 to 5c682.
 * Commando price increase from 1000 to 2000.
 * Commando build time increased from 24 to 32. (2000 Build duration)
 * Husks degrade interval timer increased from 2 to 6 (take longer to disappear).
 * Mobile SAM HP increased from 120 to 180.
 * Bike damage increased from 30 to 31.
 * Chem damage vs none reduced from 100 to 70.
 * Chem damage vs armor increased from 50 to 75.
 * Grenadier accuracy reduced from 213 to 813.
 * Flamer infantry damage vs armor reduced from 20 to 10.
 * Flamer infantry damage vs none increased from 100 to 110.
 * Harvester build time increased from 24 to 27.
 * Harvester HP increased from 600 to 625.
 * Refinery power reduced from 50 to 40.
 * Refinery sell no longer refunds.
 * Refinery tiberium hold reduced from 2000 to 700.
 * Silo hold increased from 2000 to 3000.
 * AGT HP decreased from 600 to 550.
 * Light Tank price reduced from 700 to 650.
 * Visceroid spawn probability reduced from 10% to 5%.
 * Increased all building HP by 100.
 * Gun turret HP increased from 400 to 410.
 * Starting units adjusted.
 * MCV build time decreased from 1:36 to 1:00.
 * Engineer HP increased from 25 to 30.
 * APC HP increased from 210 to 215.
 * APC Damage vs light decreased from 105 to 100.
 * APC cost decreased from 600 to 550.
 * Samsite range increased from 8c0 to 12c0.
 * Samsite spread damage decreased from 682 to 128.
 * Samsite range limit increased from 9c614 to 15c0.
 * Samsite reveal shroud decreased from 8c0 to 6c0.
 * Samsite now fires two shots at a time.
 * Recon Bike HP decreased from 120 to 110.
 * Airstrip/Weapon Factory power increased from 30 to 50.
 * Communication Center power increased from 40 to 50.
 * APC movement speed increased from 128 to 132.
 * MRLS range reduced from 12c0 to 11c0.
 * MRLS damage vs none reduced from 35 to 25.
 * Obelisk power reduced from 150 to 90.
 * Chinook speed increased from 140 to 150.
 * Apache mobile speed decreased from 186 to 180.
 * Both Orca and Apache turnspeed increased from 4 to 7.

**Red Alert**

* Fixed asset installation on 32 bit windows and with original RA CDs. [[#12484](https://github.com/OpenRA/OpenRA/pull/12484)]
* Fixed potential crash in Monster Tank Madness. [[#12511](https://github.com/OpenRA/OpenRA/pull/12511)]
* Fixed crash related to minelayers. [[#12486](https://github.com/OpenRA/OpenRA/pull/12486)]
* Fixed reveal range of chinook husks. [[#12217](https://github.com/OpenRA/OpenRA/pull/12217)]
* Fixed Mechanic and Medic so they cannot heal enemy units. [[#12339](https://github.com/OpenRA/OpenRA/pull/12339)]
* Fixed Spy detection of other spies. [[#12565](https://github.com/OpenRA/OpenRA/pull/12565)]
* Fixed Rush and Naval AI building redundant structures and made AI build Gap Generators. [[#12216](https://github.com/OpenRA/OpenRA/pull/12216)]
* Fixed mines appearing to enemy players through the fog when first placed. [[#12171](https://github.com/OpenRA/OpenRA/pull/12171)]
* Fixed rocket soldiers to follow enemies less aggressively. [[#12376](https://github.com/OpenRA/OpenRA/pull/12376)]
* Fixed rocket soldiers not hitting targets above them by requiring a minimum horizontal distance. [[#12563](https://github.com/OpenRA/OpenRA/pull/12563)]
* Fixed 120mm bullets not harming infantry. [[#12348](https://github.com/OpenRA/OpenRA/pull/12348)]
* Fixed Naval AI not being able to build MCVs. [[#12552](https://github.com/OpenRA/OpenRA/pull/12552)]
* Fixed tank traps not showing up in the map editor. [[#12675](https://github.com/OpenRA/OpenRA/pull/12675)]
* Fixed the armament offsets of the `Chrono Tank` and the `Phase Transport`. [[#12737](https://github.com/OpenRA/OpenRA/pull/12737)]
* Added technicians which will now spawn instead of civillians when a building is sold. [[#12174](https://github.com/OpenRA/OpenRA/pull/12174)]
* Added allied mission 6a from the original game. [[#12322](https://github.com/OpenRA/OpenRA/pull/12322)]
* Added shadows to all projectiles. [[#12737](https://github.com/OpenRA/OpenRA/pull/12737)]
* Changed Tanya to be uncrushable in missions. [[#12691](https://github.com/OpenRA/OpenRA/pull/12691)]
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
 * Merged the two mine-layer variants. [[#12540](https://github.com/OpenRA/OpenRA/pull/12540)]
* Changed Gap Generator effect on sight ranges: [[#12690](https://github.com/OpenRA/OpenRA/pull/12690)]
 * Infantry: None
 * Aircraft: -2
 * Naval units: Capped at 5
 * Vehicles: Capped at 4, exceptions: Mobile Radar Jammer, Tesla Tank (capped at 6)
 * Structures: Capped at 4, exceptions: Radar Dome, Tech Center (capped at 6)
 * Defensives: Capped at 5, exceptions: Chronosphere, Iron Curtain, Tesla Coil (capped at 6)

**Dune 2000**

* Fixed protected lobby, spawnpoint and colorpicker symbol offsets. [[#12172](https://github.com/OpenRA/OpenRA/pull/12172)]
* Fixed Trike/Raider muzzle flashes not showing. [[#12548](https://github.com/OpenRA/OpenRA/pull/12548)]
* Fixed that turrets were capturable. [[#12561](https://github.com/OpenRA/OpenRA/pull/12561)]
* Fixed passability of several tiles to match original (58, 251, 306, 365, 366, 368, 435, 443 and 618). [[#12593](https://github.com/OpenRA/OpenRA/pull/12593), [#12653](https://github.com/OpenRA/OpenRA/pull/12653), [#12688](https://github.com/OpenRA/OpenRA/pull/12688)]
* Fixed that on older maps, spice blooms would grow on unharvested spice. [[#12593](https://github.com/OpenRA/OpenRA/pull/12593)]
* Fixed carryalls not being able to land on concrete. [[#12607](https://github.com/OpenRA/OpenRA/pull/12607)]
* Fixed the AIs not using the Fremen super weapon. [[#12618](https://github.com/OpenRA/OpenRA/pull/12618)]
* Fixed the AIs not building all intended structures. [[#12622](https://github.com/OpenRA/OpenRA/pull/12622)]
* Fixed wrong offset of the Heavy Factory for the Mercenary faction. [[#12461](https://github.com/OpenRA/OpenRA/pull/12641)]
* Fixed the mercenary faction having no valid flag. [[#12647](https://github.com/OpenRA/OpenRA/pull/12647)]
* Fixed wrong descriptions. [[#12644](https://github.com/OpenRA/OpenRA/pull/12644)]
* Fixed thumpers not using the normal infantry voice. [[#12655](https://github.com/OpenRA/OpenRA/pull/12655)]
* Fixed spice bloom spawners not being visible in the map editor. [[#12350](https://github.com/OpenRA/OpenRA/pull/12350)]
* Fixed the armament offset of `Trike`s. [[#12746](https://github.com/OpenRA/OpenRA/pull/12746)]
* Fixed walls being too high. [[#12746](https://github.com/OpenRA/OpenRA/pull/12746)]
* Added new Shellmap. [[#12001](https://github.com/OpenRA/OpenRA/pull/12001)]
* Added new maps from the original game, Habbanya Ridge, Habbanya Erg, Sietch Tabr and Tsimpo. [[#12588](https://github.com/OpenRA/OpenRA/pull/12588), [#12589](https://github.com/OpenRA/OpenRA/pull/12589), [#12590](https://github.com/OpenRA/OpenRA/pull/12590), [#12591](https://github.com/OpenRA/OpenRA/pull/12591)]
* Added bouncing to debris. [[#12621](https://github.com/OpenRA/OpenRA/pull/12621)]
* Added Ordos mission 1a and 1b. [[#12664](https://github.com/OpenRA/OpenRA/pull/12664)]
* Allowed crates to spawn on more tile types. [[#12608](https://github.com/OpenRA/OpenRA/pull/12608)]
* Improved and extended several tooltips. [[#12547](https://github.com/OpenRA/OpenRA/pull/12547)]
* Improved and extended faction descriptions. [[#12658](https://github.com/OpenRA/OpenRA/pull/12658), [#12660](https://github.com/OpenRA/OpenRA/pull/12660)]
* Improved order of actors in the map editor. [[#12623](https://github.com/OpenRA/OpenRA/pull/12623)]
* Changed unit spawn crates to spawn a wider selection of actors and fixed some prerequisites. [[#12581](https://github.com/OpenRA/OpenRA/pull/12581)]
* Changed building build menu icon order to be more logical. [[#12534](https://github.com/OpenRA/OpenRA/pull/12534)]
* Changed Starport so it doesn't require power and cannot be powered down. [[#12568](https://github.com/OpenRA/OpenRA/pull/12568)]
* Changed spicebloom spurt animation to play on each growth step. [[#12709](https://github.com/OpenRA/OpenRA/pull/12709)]
* Balancing:
 * Changed Saboteurs, Fremen and Stealth Raiders to uncloak when receiving damage. [[#12290](https://github.com/OpenRA/OpenRA/pull/12290)]
 * Changed Sardaukar tech level to medium. [[#12583](https://github.com/OpenRA/OpenRA/pull/12583)]
 * Changed building repair and terrain damage to resemble the original. [[#12598](https://github.com/OpenRA/OpenRA/pull/12598)]
* Removed redundant duplicate chrome yaml files. [[#12175](https://github.com/OpenRA/OpenRA/pull/12175)]
* Removed an unused `TargetTypes: Air` yaml node from `ornithopter`. [[#12619](https://github.com/OpenRA/OpenRA/pull/12619)]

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
* Fixed another bug in the yaml merger. [[#12615](https://github.com/OpenRA/OpenRA/pull/12615)]
* Fixed various issues with the `AmbientSound` trait. [[#12672](https://github.com/OpenRA/OpenRA/pull/12672)]
* Added support for loading .mix files from .oramod archives. [[#12007](https://github.com/OpenRA/OpenRA/pull/12007)]
* Added support for improved gap generator behaviour. [[#12307](https://github.com/OpenRA/OpenRA/pull/12307), [#12411](https://github.com/OpenRA/OpenRA/pull/12411)]
* Added support for stances to `JamsRadar`. [[#11926](https://github.com/OpenRA/OpenRA/pull/11926)]
* Added a flag to all the `WithVoxel*` traits to disable automatically generating shadows. [[#12062](https://github.com/OpenRA/OpenRA/pull/12062)]
* Added `RevealOnFire` trait. [[#12557](https://github.com/OpenRA/OpenRA/pull/12557)]
* Added simple, invisible `InstantHit` projectile. [[#12548](https://github.com/OpenRA/OpenRA/pull/12548)]
* Added a number of features to the `LaserZap` projectile. [[#12068](https://github.com/OpenRA/OpenRA/pull/12068)]
* Added support for multiple fire animations in `WithInfantryBody`. [[#11974](https://github.com/OpenRA/OpenRA/pull/11974)]
* Added support for subtraction of two CPos in Lua. [[#12156](https://github.com/OpenRA/OpenRA/pull/12156)]
* Added support for applying a target flash to actors through lua. [[#12112](https://github.com/OpenRA/OpenRA/pull/12112)]
* Added an `UpgradeOnMovement` trait. [[#11886](https://github.com/OpenRA/OpenRA/pull/11886)]
* Added upgrade support to `Tooltip` and `CashTrickler`. [[#11984](https://github.com/OpenRA/OpenRA/pull/11984), [#12358](https://github.com/OpenRA/OpenRA/pull/12358)]
* Added support for customizing the initial facing of multiplayer starting units. [[12434](https://github.com/OpenRA/OpenRA/pull/12434)]
* Added an `AllowSnapping` property to missile projectiles. [[#12377](https://github.com/OpenRA/OpenRA/pull/12377)]
* Added support for target tracking to the `AreaBeam` projectile. [[#12158](https://github.com/OpenRA/OpenRA/pull/12158)]
* Added experience multipliers. [[#12572](https://github.com/OpenRA/OpenRA/pull/12572)]
* Added support for bouncing to the `Bullet` projectile. [[#12571](https://github.com/OpenRA/OpenRA/pull/12571)]
* Added a `TargetDamageWarhead`. [[#12605](https://github.com/OpenRA/OpenRA/pull/12605)]
* Implemented tunnels, elevated bridges, jumpjet and subterranean units. [[#12577](https://github.com/OpenRA/OpenRA/pull/12577)]
* Implemented new charge attack logic. [[#12697](https://github.com/OpenRA/OpenRA/pull/12697)]
* Moved most UI metrics to common. [[#11975](https://github.com/OpenRA/OpenRA/pull/11975)]
* Moved the production icon and tooltip description from `Tooltip` to `Buildable`. [[#12141](https://github.com/OpenRA/OpenRA/pull/12141), [#12258](https://github.com/OpenRA/OpenRA/pull/12258)]
* Moved several trait interfaces etc. from engine to mod code. [[#12268](https://github.com/OpenRA/OpenRA/pull/12268), [#12284](https://github.com/OpenRA/OpenRA/pull/12284), [#12287](https://github.com/OpenRA/OpenRA/pull/12287)]
* Changed `Bullet.Angle` field to `LaunchAngle`. [[#12004](https://github.com/OpenRA/OpenRA/pull/12004)]
* Renamed the `TracksTarget` field on the `LaserZap` projectile to `TrackTarget`. [[#12158](https://github.com/OpenRA/OpenRA/pull/12158)]
* Replaced or removed problematic `DelayedAction` in several places throughout the code. [[#12309](https://github.com/OpenRA/OpenRA/pull/12309), [#12341](https://github.com/OpenRA/OpenRA/pull/12341), [#12305](https://github.com/OpenRA/OpenRA/pull/12305), [#12355](https://github.com/OpenRA/OpenRA/pull/12355), [#12481](https://github.com/OpenRA/OpenRA/pull/12481)]
* Replaced the use of camera actors for shroud reveal in the `NukePower` trait with an effect. [[#12355](https://github.com/OpenRA/OpenRA/pull/12355)]
* Replaced `WithBuildingExplosion` with footprint support on `Explodes`. Be aware that there is no automatic update rule for this change and it will require manual intervention. [[#12338](https://github.com/OpenRA/OpenRA/pull/12338)]
* Replaced the `CaptureAmount` setting from `CashTrickler` with a new `GivesCashOnCapture` trait. [[#12358](https://github.com/OpenRA/OpenRA/pull/12358)]
* Replaced the `JamsRadar` trait with support for conditions on `ProvidesRadar`. Please be aware that the upgrade rule cannot fully do the migration itself, some manual intervention is required. [[#12503](https://github.com/OpenRA/OpenRA/pull/12503)]
* Refactored activities. [[#12315](https://github.com/OpenRA/OpenRA/pull/12315), [#12461](https://github.com/OpenRA/OpenRA/pull/12461)]
* Refactored upgrades to replace upgrade levels with upgrade conditions. [[#12381](https://github.com/OpenRA/OpenRA/pull/12381), [#12396](https://github.com/OpenRA/OpenRA/pull/12396), [#12406](https://github.com/OpenRA/OpenRA/pull/12406), [#12448](https://github.com/OpenRA/OpenRA/pull/12448), [#12449](https://github.com/OpenRA/OpenRA/pull/12449), [#12451](https://github.com/OpenRA/OpenRA/pull/12451), [#12462](https://github.com/OpenRA/OpenRA/pull/12462), [#12477](https://github.com/OpenRA/OpenRA/pull/12477), [#12497](https://github.com/OpenRA/OpenRA/pull/12497), [#12625](https://github.com/OpenRA/OpenRA/pull/12625), [#12657](https://github.com/OpenRA/OpenRA/pull/12657), [#12671](https://github.com/OpenRA/OpenRA/pull/12671)]
* Removed the `ts` dll and merged its contents into the `cnc` dll. [[#12678](https://github.com/OpenRA/OpenRA/pull/12678)]

**Packaging & Utility**

* Fixed the map importer adding `spicebloom` instead of `spicebloom.spawnpoint` actors in Dune 2000. [[#12584](https://github.com/OpenRA/OpenRA/pull/12584)]
* Fixed various quality issues with the deb packaging [[#12524#](https://github.com/OpenRA/OpenRA/pull/12524)]
* Added Lint check for invalid map rules. [[#12136](https://github.com/OpenRA/OpenRA/pull/12136)]
* Added Lint check for invalid projectile launch angles. [[#12004](https://github.com/OpenRA/OpenRA/pull/12004)]
* Added the `LargeAddressAware` flag to all object files. [[#12138](https://github.com/OpenRA/OpenRA/pull/12138)]
* Added Open Age Ratings Service metadata to Linux packages. [[#12044](https://github.com/OpenRA/OpenRA/pull/12044)]
* Added mipsel architecture support. [[#12441](https://github.com/OpenRA/OpenRA/pull/12441)]
* Added API and auto-complete description generator for ZeroBrane Studio. [[#11686](https://github.com/OpenRA/OpenRA/pull/11686)]
* Added work-around for Open.Nat installation by nuget failing randomly. [[#12505](https://github.com/OpenRA/OpenRA/pull/12505)]
* Added support for `liblua` installations in `/opt/local/`. [[#12631](https://github.com/OpenRA/OpenRA/pull/12631)]
* Added `MaxUnloadQueue` and `UnloadQueueCostModifier` to `Harvester`. [[#12645](https://github.com/OpenRA/OpenRA/pull/12645)]
* Updated the bundled `SharpFont` library to version 4.0.1. [[#11932](https://github.com/OpenRA/OpenRA/pull/11932)]
* Updated the Windows SDL2 to version 2.0.5. [[#12546](https://github.com/OpenRA/OpenRA/pull/12546)]
* Changed installation to abort if .NET 4.5 isn't installed. [[#12491](https://github.com/OpenRA/OpenRA/pull/12491)]
* Replaced the `--actor-yaml` utility command with `--resolved-rules`, `--resolved-sequences`, and `--resolved-weapons` commands. [[#12377](https://github.com/OpenRA/OpenRA/pull/12377)].
* Removed the dependency on `Maxmind.GeoIP` and `Newtonsoft.Json`. [[#12702](https://github.com/OpenRA/OpenRA/pull/12702)]

**Dedicated Server**

* Fixed an exploit that allowed people to lock down a server so that players could not join anymore. [[#12459](https://github.com/OpenRA/OpenRA/pull/12459)]
* Changed server list to sort servers with spectators above empty servers. [[#12710](https://github.com/OpenRA/OpenRA/pull/12710)]
* Removed the unneeded `AllowPortForward` parameter. [[#12323](https://github.com/OpenRA/OpenRA/pull/12323)]