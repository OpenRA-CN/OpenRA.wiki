This is the changelog for the development branch. The changelog for the stable release is [here](Changelog). Archived changelogs from previous releases can be found on the [historical changelogs](Historical-Changelogs) page

Next
--------

**General Improvements**

* Fixed shellmap UI disappearing prematurely when starting a mission or replay. [[#11370](https://github.com/OpenRA/OpenRA/pull/11370)]
* Fixed showing a lobby notification when re-selecting the currently chosen value of a dropdown dialog box. [[#11152](https://github.com/OpenRA/OpenRA/pull/11152)]
* Fixed attempting to play non-existant notifications in the mod chooser. [[#11182](https://github.com/OpenRA/OpenRA/pull/11182)]
* Fixed building demolishing being avoidable by redeploying. [[#11257](https://github.com/OpenRA/OpenRA/pull/11257)]
* Fixed a crash in `FrozenUnderFog` in conjunction with buildings only consisting of pathable `_` tiles. [[#11270](https://github.com/OpenRA/OpenRA/pull/11270)]
* Fixed a crash when loading an invalid map file, which hid the real error message. [[#11354](https://github.com/OpenRA/OpenRA/pull/11354)]
* Fixed a crash when querying sound cards. [[#11183](https://github.com/OpenRA/OpenRA/pull/11183)]
* Fixed a crash in the replay browser when it encounters a replay from another mod due to user error. [[#11241](https://github.com/OpenRA/OpenRA/pull/11241)]
* Fixed a crash in `Beacon` when it runs during instead of between ticks. [[#11316](https://github.com/OpenRA/OpenRA/pull/11316)]
* Fixed winstate logic for cooperative games. [[#11316](https://github.com/OpenRA/OpenRA/pull/11316)]
* Fixed a crash when opening the in-game menu (hitting `ESC` very often). [[#11404](https://github.com/OpenRA/OpenRA/pull/11404)]
* Fixed a crash when hovering over a players name in the score screen after a replay had ended. [[#11447](https://github.com/OpenRA/OpenRA/pull/11447)]
* Improved in-game performance and memory usage. [[#11179](https://github.com/OpenRA/OpenRA/pull/11179), [#11376](https://github.com/OpenRA/OpenRA/pull/11376), [#11396](https://github.com/OpenRA/OpenRA/pull/11396)]
* Added configurable hotkeys for the music player. [[#11136](https://github.com/OpenRA/OpenRA/pull/11136)]
* Added hotkeys for bookmarking up to four map positions. Ctrl + Q/W/E/R for saving, Alt + Q/W/E/R for jumping. [[#11130](https://github.com/OpenRA/OpenRA/pull/11130)]
* Added configurable hotkeys for moving viewport to map edge. [[#11118](https://github.com/OpenRA/OpenRA/pull/11118)]
* Added ability to queue production of five units at once using Shift+\<slot hotkey\>. [[#11298](https://github.com/OpenRA/OpenRA/pull/11298)]
* Added more configuration options for middle- and right-button mouse scrolling. [[#11148](https://github.com/OpenRA/OpenRA/pull/11148)]
* Added a prompt informing players how to install FMVs when trying to watch missing ones. [[#11461](https://github.com/OpenRA/OpenRA/pull/11461)]
* Replaced the old game content installer with a new more sophisticated one. [[#11375](https://github.com/OpenRA/OpenRA/pull/11375), [#11458](https://github.com/OpenRA/OpenRA/pull/11458), [#11467](https://github.com/OpenRA/OpenRA/pull/11467), [#11462](https://github.com/OpenRA/OpenRA/pull/11462), [#11475](https://github.com/OpenRA/OpenRA/pull/11475)]
* Removed ability to install game content from TFD discs. [[#11375](https://github.com/OpenRA/OpenRA/pull/11375)]

**Tiberian Dawn**

* Fixed Tiberian Dawn AI not building repair pads and therefore not being able to replace lost construction yards with new MCVs. [[#11059](https://github.com/OpenRA/OpenRA/pull/11059)]
* Fixed guard towers buildup animation not adhering to player colors in two frames. [[#11245](https://github.com/OpenRA/OpenRA/pull/11245)]
* Fixed mission issues. [[#11329](https://github.com/OpenRA/OpenRA/pull/11329)]
* Fixed male/female civilian voices. [[#11397](https://github.com/OpenRA/OpenRA/pull/11397)]
* Fixed minigunners being unable to damage veteran heavy armor. [[#11460](https://github.com/OpenRA/OpenRA/pull/11460)]
* Added missions GDI 7 and Nod 7a, 7b, 7c, 8a, 8b and 9 [[#11090](https://github.com/OpenRA/OpenRA/pull/11090), [#11094](https://github.com/OpenRA/OpenRA/pull/11094), [#11235](https://github.com/OpenRA/OpenRA/pull/11235), [#11368](https://github.com/OpenRA/OpenRA/pull/11368) [#11281](https://github.com/OpenRA/OpenRA/pull/11281), [#11280](https://github.com/OpenRA/OpenRA/pull/11280), [#11283](https://github.com/OpenRA/OpenRA/pull/11283), [#11306](https://github.com/OpenRA/OpenRA/pull/11306), [#11347](https://github.com/OpenRA/OpenRA/pull/11347), [#11471](https://github.com/OpenRA/OpenRA/pull/11471)]
* Added explosions on destruction to Gunboat and Landing Craft. [[#11302](https://github.com/OpenRA/OpenRA/pull/11302)]
* Added generic 'Ship' tooltip for Gunboat and Landing Craft. [[#11303](https://github.com/OpenRA/OpenRA/pull/11303)]
* Added burning trees. [[#11180](https://github.com/OpenRA/OpenRA/pull/11180)]
* Added Moebius, Chan and Delphi. [[#11397](https://github.com/OpenRA/OpenRA/pull/11397)]
* Improved gunboat behaviour in GDI01 mission. [[#11328](https://github.com/OpenRA/OpenRA/pull/11328)]
* Changed infantry death animations to match the original game. [[#11328](https://github.com/OpenRA/OpenRA/pull/11328)]
* Changed size of mission browser to avoid cut-off mission names. [[#11399](https://github.com/OpenRA/OpenRA/pull/11399)]

**Red Alert**

* Fixed erroneous sporadic ore cell placement and a tiling error on Cold Front. [[#11272](https://github.com/OpenRA/OpenRA/pull/11272/)]
* Fixed the prerequisite of the supply truck being displayed. [[#11231](https://github.com/OpenRA/OpenRA/pull/11231/)]
* Fixed GPS power not taking tech center disablement into account. [[#11018](https://github.com/OpenRA/OpenRA/pull/11018/)]
* Fixed minelayer reloading sound being heard by everyone. [[#11236](https://github.com/OpenRA/OpenRA/issues/11236)]
* Fixed sound of exploding V2 rocket launchers. [[#11292](https://github.com/OpenRA/OpenRA/pull/11292)]
* Fixed minigunners and jeeps being unable to damage veteran heavy armor. [[#11460](https://github.com/OpenRA/OpenRA/pull/11460)]
* Added burning trees. [[#11377](https://github.com/OpenRA/OpenRA/pull/11377), [#11408](https://github.com/OpenRA/OpenRA/pull/11408)]
* Added a "Lonestar AI" to Fort Lonestar. [[#10946](https://github.com/OpenRA/OpenRA/pull/10946/)]
* Added gate actors for mappers. [[#10613](https://github.com/OpenRA/OpenRA/pull/10613), [#11369](https://github.com/OpenRA/OpenRA/pull/11369)]
* Added co-op mission "Evacuation" (ported to Lua). [[#11316](https://github.com/OpenRA/OpenRA/pull/11316)]
* Added 4 player map [Operation: Goldmine](http://resource.openra.net/maps/14344/) by Madness. [[#11372](https://github.com/OpenRA/OpenRA/pull/11372)]
* Added a fake service depot to France. [[#11379](https://github.com/OpenRA/OpenRA/pull/11379)]
* Changed the order of fake buildings in the build palette to match their real counterparts. [[#11379](https://github.com/OpenRA/OpenRA/pull/11379)]
* Changed RA grenadier UI ordering. [[#11330](https://github.com/OpenRA/OpenRA/pull/11330/)]
* Changed balancing:
  * Reduced the range of the Artillery from 14 to 12 cells. [[#11249](https://github.com/OpenRA/OpenRA/pull/11249)]
  * Added slow self-healing to the harvester. [[#11254](https://github.com/OpenRA/OpenRA/pull/11254)]
  * Reduced effectiveness of demo truck against air targets. [[#11253](https://github.com/OpenRA/OpenRA/pull/11253)]
  * Increased range limit and effectiveness of MiG missiles. [[#11337](https://github.com/OpenRA/OpenRA/pull/11337)]
  * Increased range, range limit, effectiveness and salvo size of Longbow ground missiles. [[#11337](https://github.com/OpenRA/OpenRA/pull/11337)]
  * Increased range and range limit of Longbow air missiles. [[#11337](https://github.com/OpenRA/OpenRA/pull/11337)]
* Changed the flak truck's weapon to use the flak explosion animation against ground targets. [[#11411](https://github.com/OpenRA/OpenRA/pull/11411)]

**Dune 2000**

* Fixed the creeps base on the Dune 2000 shellmap being in low power mode. [[#11342](https://github.com/OpenRA/OpenRA/pull/11342/)]
* Fixed grenadier facings while standing. [[#11293](https://github.com/OpenRA/OpenRA/pull/11293/)]
* Fixed a crash when loading the shellmap in the map editor. [[#11290](https://github.com/OpenRA/OpenRA/pull/11290)]
* Added "Lynch Pass" map. [[#11390](https://github.com/OpenRA/OpenRA/pull/11390)]
* Changed the trajectory of large missiles to be more ballistic. [[#11293](https://github.com/OpenRA/OpenRA/pull/11293/)]

**Engine / Modding**

* Fixed coding issues discovered by Coverity. [[#11137](https://github.com/OpenRA/OpenRA/pull/11137), [#11138](https://github.com/OpenRA/OpenRA/pull/11138), [#11139](https://github.com/OpenRA/OpenRA/pull/11139), [#11140](https://github.com/OpenRA/OpenRA/pull/11140), [#11141](https://github.com/OpenRA/OpenRA/pull/11141), [#11223](https://github.com/OpenRA/OpenRA/pull/11223)]
* Fixed barrel recoil being set immediately, not when actually firing. [[#11120](https://github.com/OpenRA/OpenRA/pull/11120)]
* Fixed circle and arrow sequences being mandatory in `Beacon`. [[#11216](https://github.com/OpenRA/OpenRA/pull/11216)]
* Fixed incorrect direct hit checks in `CreateEffectWarhead`. [[#11192](https://github.com/OpenRA/OpenRA/pull/11192)]
* Fixed `WithParachute` not being heightmap-aware. [[#11291](https://github.com/OpenRA/OpenRA/pull/11291), [#11356](https://github.com/OpenRA/OpenRA/pull/11356)]
* Fixed `ProvidesPrerequisite` not refreshing the tech tree on owner change. [[#11194](https://github.com/OpenRA/OpenRA/pull/11194), [#11374](https://github.com/OpenRA/OpenRA/pull/11374)]
* Fixed not reporting the offending yaml file name in exceptions caused by some yaml errors. [[#11395](https://github.com/OpenRA/OpenRA/pull/11395)]
* Fixed not counting empty lines in yaml files, thus reporting wrong line numbers in error messages. [[#11464](https://github.com/OpenRA/OpenRA/pull/11464)]
* Added a CustomTerrainDebugOverlay. [[#11211](https://github.com/OpenRA/OpenRA/pull/11211)]
* Added UpgradeOnDamage trait granting upgrades at specified DamageStates. [[#11299](https://github.com/OpenRA/OpenRA/pull/11299)]
* Added a maximum limit to `InfiltrateForCash`. [[#11423](https://github.com/OpenRA/OpenRA/pull/11423)]
* Added support for customizing TeslaZap effect duration. [[#11422](https://github.com/OpenRA/OpenRA/pull/11422)]
* Added support for proper Z sorting. [[#11058](https://github.com/OpenRA/OpenRA/pull/11058), [#11091](https://github.com/OpenRA/OpenRA/pull/11091), [#11124](https://github.com/OpenRA/OpenRA/pull/11124)]
* Added `CanUndeploy` property to `DeployToUpgrade`. [[#11014](https://github.com/OpenRA/OpenRA/pull/11014)]
* Added `Map.ActorsInWorld` to the Lua API. Use it instead of `Map.ActorsInBox(Map.TopLeft, Map.BottomRight)`. [[#11065](https://github.com/OpenRA/OpenRA/pull/11065)]
* Added `Utils.Where` for filtering collections to the Lua API. [[#11065](https://github.com/OpenRA/OpenRA/pull/11065)]
* Added a Lint error message when setting up upgrades without UpgradeManager. [[#11406](https://github.com/OpenRA/OpenRA/pull/11406)]
* Added `Player.GetActors` to query all actors of a specific player to the Lua API. [[#11095](https://github.com/OpenRA/OpenRA/pull/11095)]
* Added a `DummyAI` for Lua scripted skirmish bots. [[#10946](https://github.com/OpenRA/OpenRA/pull/10946/)]
* Added documentation and lint checks to `PlaceBeacon`. [[#10918](https://github.com/OpenRA/OpenRA/pull/10918)]
* Added support for custom vertical HitShape offsets. [[#11168](https://github.com/OpenRA/OpenRA/pull/11168)]
* Added support for sprites with negative height/width. [[#11206](https://github.com/OpenRA/OpenRA/pull/11206)]
* Added basic RA2/TS mod rules importer. [[#10714](https://github.com/OpenRA/OpenRA/pull/10714)]
* Added facing support to `LeavesTrails`. [[#11112](https://github.com/OpenRA/OpenRA/pull/11112)]
* Added support for multiple/upgradeable Attack* traits using `AutoTarget`. [[#11276](https://github.com/OpenRA/OpenRA/pull/11276)]
* Added `AttackOrderPower` support power. [[#11445](https://github.com/OpenRA/OpenRA/pull/11445)]
* Added support for playing a `LoseNotification` to old or new owner through `CaptureNotification` [[#11142](https://github.com/OpenRA/OpenRA/pull/11142)]
* Added support for customizable vertical range in `UpgradeActorsNear`. [[#10630](https://github.com/OpenRA/OpenRA/pull/10630)]
* Added a lint check for invalid building footprint definitions. [[#11180](https://github.com/OpenRA/OpenRA/pull/11180)]
* Added a Lua API method to randomize a collection. [[#11316](https://github.com/OpenRA/OpenRA/pull/11316)]
* Added methods to retrieve player stats to Lua API. [[#11316](https://github.com/OpenRA/OpenRA/pull/11316)]
* Added support for random sequences to the `Missile` and `GravityBomb` projectiles. [[#11382](https://github.com/OpenRA/OpenRA/pull/11382)]
* Added an `UpgradeOnTerrain` trait. [[#11380](https://github.com/OpenRA/OpenRA/pull/11380)]
* Added `INotifyBurstComplete` interface for future use. [[#11398](https://github.com/OpenRA/OpenRA/pull/11398)]
* Renamed `C4Demolition` to `Demolition` and made the cursor configurable. [[#11294](https://github.com/OpenRA/OpenRA/pull/11294)]
* Renamed `WithSmoke` to `WithDamageOverlay` and made the sequence not play in reverse. [[#11180](https://github.com/OpenRA/OpenRA/pull/11180)]
* Unhardcode the lobby options code. [[#11176](https://github.com/OpenRA/OpenRA/pull/11176), [#11364](https://github.com/OpenRA/OpenRA/pull/11364)]
* Changed `Missile.RangeLimit` from duration (ticks) to distance (`WDist`). Use the [--upgrade-mod](https://github.com/OpenRA/OpenRA/wiki/Upgrading-mods-to-a-new-release) command for automatic conversion. [[#11205](https://github.com/OpenRA/OpenRA/pull/11205)]
* Removed some redundant effects and moved some mod-level elements from `Game` to `Mods.Common`. [[#11348](https://github.com/OpenRA/OpenRA/pull/11348)]
* Removed update rules for versions older than `release-20160508`. [[#11381](https://github.com/OpenRA/OpenRA/pull/11381)]
* Removed the `WithSpriteRotorOverlay` trait. `WithSpriteIdleOverlay` in conjunction with upgrades can be used to do the same thing.  There is no full upgrade rule, please have a look at the PR to see the necessary changes. [[#11435](https://github.com/OpenRA/OpenRA/pull/11435)]

**Packaging & Utility**

* Fixed issues with the legacy map importer. [[#11186](https://github.com/OpenRA/OpenRA/pull/11186)]
* Added libmono-i18n4.0-all to the list of Debian package dependencies. [[#11275](https://github.com/OpenRA/OpenRA/pull/11275)]
* Added a check for `mpspawn` ownership. [[#11336](https://github.com/OpenRA/OpenRA/pull/11336)]
* Updated OpenRA to require .NET version 4.5. [[#11284](https://github.com/OpenRA/OpenRA/pull/11284)]
* Updated the MaxMind GeoIP2 library to 2.6.0 and its DB component to 2.0.0. [[#11285](https://github.com/OpenRA/OpenRA/pull/11285)]

**Dedicated Server**

* Fixed the Windows example launch script pointing to the wrong executable. [[#11450](https://github.com/OpenRA/OpenRA/pull/11450)]
* Fixed initial server map randomization. [[#11469](https://github.com/OpenRA/OpenRA/pull/11469)]