This is the changelog for the _upcoming stable release_. The [changelog for the development branch](Changelog (bleed)) can be found separately.  Additionally, changes from earlier releases can be found on the [historical changelogs](https://github.com/OpenRA/OpenRA/wiki/Historical-Changelogs) page.

Playtest-20151213
------------

**General Improvements**

* Fixed a crash when placing custom terrain outside the map. [[#10214](https://github.com/OpenRA/OpenRA/pull/10214)]
* Fixed AttackMove not working properly under certain conditions. [[#10213](https://github.com/OpenRA/OpenRA/pull/10213)]
* Fixed initial crate spawning delay on the "Drop Zone" maps. [[#10229](https://github.com/OpenRA/OpenRA/pull/10229)]

**Red Alert**

* Changed the initial behavior for Soviet reinforcements in the mission Survival 02 to Attack-move. [[#10206](https://github.com/OpenRA/OpenRA/pull/10206)]

**Engine / Modding / Scripting**

* Fixed a crash when producing an actor without any `IOccupySpace` traits in conjunction with `UpgradeActorsNear`. [[#10170](https://github.com/OpenRA/OpenRA/pull/10170)]
* Fixed a crash and other silliness caused by the GPS in conjunction with frozen actors. [[#10120](https://github.com/OpenRA/OpenRA/pull/10120)]
* Improved logging and fallback behavior when hardware cursors fail. [[#10196](https://github.com/OpenRA/OpenRA/pull/10196)]

Playtest-20151129
--------------------

**General Improvements**

* Fixed a crash when refreshing the multiplayer server list. [[#10008](https://github.com/OpenRA/OpenRA/pull/10008)]
* Fixed units shooting at targets within their range, but hidden beneath the shroud. [[#10007](https://github.com/OpenRA/OpenRA/pull/10007)]
* Fixed the "Filter Games" dropdown so clicking the scrollbar doesn't toggle a filter option. [[#10063](https://github.com/OpenRA/OpenRA/pull/10063)]
* Fixed a crash when spawning resources outside the map borders. [[#10062](https://github.com/OpenRA/OpenRA/pull/10062)]
* Fixed cursors not working correctly on bridges. [[#10130](https://github.com/OpenRA/OpenRA/pull/10130)]
* Fixed an unintended buff to missiles. [[#10114](https://github.com/OpenRA/OpenRA/pull/10144)]
* Improved the Windows installer options. [[#10106](https://github.com/OpenRA/OpenRA/pull/10106)]
* Added logging of players joining servers to the server.log file. [[#10131](https://github.com/OpenRA/OpenRA/pull/10131)]

**Tiberian Dawn**

* Fixed the harvester in the GDI05 missions stopping under certain circumstances when you discover the base. [[#10058](https://github.com/OpenRA/OpenRA/pull/10058)]
* Fixed a crash in the GDI06 mission when you kill units in a certain order. [[#10060](https://github.com/OpenRA/OpenRA/pull/10060)]
* Fixed being able to make reinforcements re-enter the landing craft they came in. [[#10059](https://github.com/OpenRA/OpenRA/pull/10059)]

**Red Alert**

* Fixed crash when trying to load "Bomber John" minigame. [[#10009](https://github.com/OpenRA/OpenRA/pull/10009), [#10013](https://github.com/OpenRA/OpenRA/pull/10013)]
* Fixed units shooting at shrouded targets when the Spy satellite was active. [[#10023](https://github.com/OpenRA/OpenRA/pull/10023)]
* Fixed not showing the targeting cursor over disguised enemy spies. [[#10018](https://github.com/OpenRA/OpenRA/pull/10018)]
* Fixed the "RushAI" building naval structures despite never producing naval units. [[#10056](https://github.com/OpenRA/OpenRA/pull/10056)]
* Added two new skirmish maps: ["Tabula Rasa"](http://resource.openra.net/maps/5470/) and ["Sidestep"](http://resource.openra.net/maps/6421/). [[#10019](https://github.com/OpenRA/OpenRA/pull/10019)]
* Added a secondary exit to the Kennel to reduce chances of unintentionally blocking production. [[#10095](https://github.com/OpenRA/OpenRA/pull/10095)]
* Changed Supply & Demo Truck vision from 3 to 4 cells. [[#10020](https://github.com/OpenRA/OpenRA/pull/10020)]
* Changed ammo box map prop to not be selectable. [[#10038](https://github.com/OpenRA/OpenRA/pull/10038)]

**Dune 2000**

* Fixed semi-transparent shroud overlay. [[#10001](https://github.com/OpenRA/OpenRA/pull/10001)]
* Fixed a crash while using the thumper. [[#10014](https://github.com/OpenRA/OpenRA/pull/10014)]
* Fixed spice growing on unsuitable terrain. [[#10037](https://github.com/OpenRA/OpenRA/pull/10037), [#10074](https://github.com/OpenRA/OpenRA/pull/10074)]
* Fixed Outpost artwork offsets. [[#10105](https://github.com/OpenRA/OpenRA/pull/10105)]
* Fixed some missiles flying indefinitely. [[#10085](https://github.com/OpenRA/OpenRA/pull/10085)]
* Added production speedup from multiple factories. [[#9997](https://github.com/OpenRA/OpenRA/pull/9997)]
* Added upgrade indicator to production structures. [[#10104](https://github.com/OpenRA/OpenRA/pull/10104)]
* Added suicide bombing behaviour to the Saboteur. [[#10092](https://github.com/OpenRA/OpenRA/pull/10092)]
* Improved spice blooms to better match the original game's behaviour. [[#9926](https://github.com/OpenRA/OpenRA/pull/9926)]
* Changed Deviator tank damage and inaccuracy. [[#10082](https://github.com/OpenRA/OpenRA/pull/10082)]

**Engine / Modding / Scripting**

* Fixed a potential crash due to a race condition in `UpgradeActorsNear`. [[#10010](https://github.com/OpenRA/OpenRA/pull/10010)]
* Improved missile minimum and maximum launch angles. [[#10035](https://github.com/OpenRA/OpenRA/pull/10035)]
* Improved behaviour of the DeployToUpgrade trait. [[#10014](https://github.com/OpenRA/OpenRA/pull/10014)]

**Map Editor**

* Fixed spawn point, camera, waypoint and wormspawner symbols not being shown in the player's colour. [[#10022](https://github.com/OpenRA/OpenRA/pull/10022)]
* Fixed player Creeps having no enemies defined. [[#10145](https://github.com/OpenRA/OpenRA/pull/10145)]

Playtest-20151114
--------------------

**General Improvements**

* Fixed rallypoints not being reset after capture. [[#9828](https://github.com/openra/openra/pull/9828)]
* Fixed a hang when exiting the game on Windows. [[#9855](https://github.com/openra/openra/pull/9855)]
* Fixed a memory leak. [[#9852](https://github.com/openra/openra/pull/9852)]
* Fixed global chat line margins. [[#9915](https://github.com/openra/openra/pull/9915)]
* Fixed long strings overlapping other elements in the UI. [[#9920](https://github.com/OpenRA/OpenRA/pull/9920), [#9949](https://github.com/openra/openra/pull/9949)]
* Fixed observer statistics window showing disabled support powers. [[#9950](https://github.com/openra/openra/pull/9950)]
* Fixed a crash related to capturing enemy production structures in missions. [[#9919](https://github.com/OpenRA/OpenRA/pull/9919)]
* Fixed an exploit that allowed the color validator to be bypassed. [[#9922](https://github.com/OpenRA/OpenRA/pull/9922)]
* Fixed queued deployment cheat. [[#9987](https://github.com/OpenRA/OpenRA/pull/9987)]
* Added unread messages count to the lobby chat tabs. [[#9877](https://github.com/openra/openra/pull/9877)]
* Improved battlefield news updating. [[#9916](https://github.com/OpenRA/OpenRA/pull/9916)]

**Red Alert**

* Fixed MAD tanks destroying trees. [[#9842](https://github.com/openra/openra/pull/9842)]
* Fixed high tier buildings being available in Soviet 06 after capture. [[#9846](https://github.com/OpenRA/OpenRA/pull/9846)]
* Fixed AI producing buildings without a construction yard in some missions. [[#9972](https://github.com/OpenRA/OpenRA/pull/9972)]
* Fixed reinforcements appearing in Soviet 04a/b even after killing the radar dome. [[#9969](https://github.com/OpenRA/OpenRA/pull/9969)]
* Fixed actors hidden under the shroud but being revealed by the spy satellite not being auto-targeted. [[#9958](https://github.com/openra/openra/pull/9958)]
* Changed balance:
   * Changed Spy power plant infiltration power down to 20 seconds, down from 30. [[#9984](https://github.com/OpenRA/OpenRA/pull/9984)]
   * Reverted Mobile Flak's attack range back to 8 cells for air units, but reduced to 6 for land targets. [[#9992](https://github.com/OpenRA/OpenRA/pull/9992)]
   * Chrono Tank teleport charge delay reduced from 20 seconds to 12. [[#9992](https://github.com/OpenRA/OpenRA/pull/9992)]
   * Tesla Tank no longer needs to turn towards the enemy to shoot at targets. [[#9992](https://github.com/OpenRA/OpenRA/pull/9992)]
   * Phase Transport passenger count increased from 3 to 4. [[#9992](https://github.com/OpenRA/OpenRA/pull/9992)]
   * Phase Transport movement speed increased to match APC. [[#9992](https://github.com/OpenRA/OpenRA/pull/9992)]
   * Phase Transport line of sight increased from 6 cells to 7 cells. [[#9992](https://github.com/OpenRA/OpenRA/pull/9992)]

**Tiberian Dawn**

* Fixed viceroids being spawned when infantry are crushed. [[#9870](https://github.com/OpenRA/OpenRA/pull/9870)]
* Fixed tiberium blossom tree positions in C&C64 - GDI01 mission. [[#9887](https://github.com/OpenRA/OpenRA/pull/9887)]
* Fixed a crash in nod05 and polished the mission. [[#9928](https://github.com/OpenRA/OpenRA/pull/9928)]
* Improved the C17 delivery plane landing path. [[#9886](https://github.com/OpenRA/OpenRA/pull/9886)]

**Dune 2000**

* Fixed width of filter dropdown in the server browser. [[#9884](https://github.com/openra/openra/pull/9884)]
* Fixed crate prerequisites. [[#9898](https://github.com/openra/openra/pull/9898)]
* Fixed the repair pad and increased repair speed. [[#9917](https://github.com/OpenRA/OpenRA/pull/9917)]
* Fixed spice crushing actors not being damaged properly. [[#9888](https://github.com/OpenRA/OpenRA/pull/9888)]
* Fixed some typos in the YAML rules. [[#9947](https://github.com/openra/openra/pull/9947)]
* Fixed spice blooms not appearing in the map editor. [[#9974](https://github.com/openra/openra/pull/9974)]
* Fixed support powers charging too quickly. [[#9934](https://github.com/OpenRA/OpenRA/pull/9934)]
* Added a slower and more random spice bloom growth rate. [[#9888](https://github.com/OpenRA/OpenRA/pull/9888)]
* Added more infantry crates. [[#9898](https://github.com/openra/openra/pull/9898)]
* Changed Ornithopter bombs to do more damage. [[#9941](https://github.com/openra/openra/pull/9941)]
* Improved spice blooms. [[#9888](https://github.com/OpenRA/OpenRA/pull/9888)]
* Improved the way thumpers interact with worms. [[#9948](https://github.com/OpenRA/OpenRA/pull/9948)]

**Engine / Modding / Scripting**

* Fixed an issue with some upgrade rules not being run when upgrading a mod or a map from an older engine version. [[#9909](https://github.com/OpenRA/OpenRA/pull/9909)]
* Added the Lua player API properties `InternalName`, `IsNonCombantant` and `IsLocalPlayer`. [[#9924](https://github.com/OpenRA/OpenRA/pull/9924)]

**Map Editor**

* Fixed joystick scrolling in the map editor. [[#9873](https://github.com/OpenRA/OpenRA/pull/9873)]
* Added more information to actor tooltips. [[#9925](https://github.com/openra/openra/pull/9925), [#9971](https://github.com/OpenRA/OpenRA/pull/9971)]
* Added a copy & paste function. [[#9885](https://github.com/OpenRA/OpenRA/pull/9885)]
* Changed the default save directory from the game directory to the support one. [[#9929](https://github.com/OpenRA/OpenRA/pull/9929)]

Playtest-20151031
--------------------

**General Improvements**

* Fixed a crash when checking the player IP in the lobby. [[#9215](https://github.com/OpenRA/OpenRA/pull/9215)]
* Fixed a crash in the map browser caused by maps with missing Author. [[#9425](https://github.com/OpenRA/OpenRA/pull/9425)]
* Fixed a long-standing memory-corruption issue that caused sporadic crashes on Windows systems. [[#9437](https://github.com/openra/openra/pull/9437)]
* Fixed bridge rendering glitches. [[#9327](https://github.com/OpenRA/OpenRA/pull/9327)]
* Fixed a crash when using the "Select units by type" hotkey just when a selected unit died. [[#9545](https://github.com/openra/openra/pull/9545)]
* Fixed missing turret recoil. [[#9588](https://github.com/OpenRA/OpenRA/pull/9588)]
* Fixed attack move not working properly in certain situations. [[#9581](https://github.com/OpenRA/OpenRA/pull/9581)]
* Fixed replay playback freezing after a player disconnects. [[#9389](https://github.com/openra/openra/pull/9389), [#9769](https://github.com/OpenRA/OpenRA/pull/9769)]
* Fixed a collection of targeting and visibility issues. [[#9090](https://github.com/openra/openra/pull/9090), [#9672](https://github.com/openra/openra/pull/9672)]
* Fixed a collection of AI bugs and limitations. [[#9222](https://github.com/OpenRA/OpenRA/pull/9222), [#9256](https://github.com/OpenRA/OpenRA/pull/9256), [#9442](https://github.com/OpenRA/OpenRA/pull/9442)]
* Fixed a collection of issues with aircraft behaviour. [[#8886](https://github.com/OpenRA/OpenRA/pull/8886), [#8938](https://github.com/OpenRA/OpenRA/pull/8938), [#9036](https://github.com/OpenRA/OpenRA/pull/9036), [#9054](https://github.com/OpenRA/OpenRA/pull/9054), [#9777](https://github.com/openra/openra/pull/9777), [#9782](https://github.com/openra/openra/pull/9782)]
* Fixed issues with decorations on production buildings after capture. [[#9812](https://github.com/openra/openra/pull/9812), [#9813](https://github.com/openra/openra/pull/9813)]
* Added a new server browser and lobby designed around a new global chat channel. [[#8636](https://github.com/OpenRA/OpenRA/pull/8636), [#8792](https://github.com/OpenRA/OpenRA/pull/8792), [#9355](https://github.com/OpenRA/OpenRA/pull/9355), [#9491](https://github.com/OpenRA/OpenRA/pull/9491), [#9546](https://github.com/openra/openra/pull/9546), [#9586](https://github.com/openra/openra/pull/9586), [#9682](https://github.com/openra/openra/pull/9682), [#9692](https://github.com/openra/openra/pull/9692), [#9744](https://github.com/OpenRA/OpenRA/pull/9744), [#9772](https://github.com/openra/openra/pull/9772)]
* Added a game speed selector for both single-player (skirmish/missions) and multi-player games. [[#9255](https://github.com/OpenRA/OpenRA/pull/9255), [#9387](https://github.com/openra/openra/pull/9387), [#9486](https://github.com/OpenRA/OpenRA/pull/9486), [#9628](https://github.com/OpenRA/OpenRA/pull/9628), [#9818](https://github.com/OpenRA/OpenRA/pull/9818)]
* Added filtering by number of players to the map chooser. [[#9361](https://github.com/OpenRA/OpenRA/pull/9361)]
* Added building placement awareness to units.  They will move out of the way if they occupy the location at which a player wants to place a building. [[#9239](https://github.com/OpenRA/OpenRA/pull/9239)]
* Added support for more hotkeys for spectators, and for scrolling the map. [[#9307](https://github.com/OpenRA/OpenRA/pull/9307), [#9520](https://github.com/OpenRA/OpenRA/pull/9520), [#9540](https://github.com/OpenRA/OpenRA/pull/9540)]
* Added support for "joystick" scrolling using the right mouse button as in Tiberian Sun and Red Alert 2. [[#9518](https://github.com/OpenRA/OpenRA/pull/9518), [#9638](https://github.com/OpenRA/OpenRA/pull/9638)]
* Added support for weather particle effects for maps and missions. [[#8766](https://github.com/OpenRA/OpenRA/pull/8766), [#9921](https://github.com/OpenRA/OpenRA/pull/9921)]
* Changed mod asset installation to use the shared mod chooser. [[#8773](https://github.com/OpenRA/OpenRA/pull/8773), [#9263](https://github.com/OpenRA/OpenRA/pull/9263), [#9537](https://github.com/OpenRA/OpenRA/pull/9537)]
* Changed radar notifications to be visible to allies and spectators. [[#9307](https://github.com/OpenRA/OpenRA/pull/9307)]
* Changed the default unit stance to `Defend` for human players. [[#9611](https://github.com/OpenRA/OpenRA/pull/9611)]

**Tiberian Dawn**

* Fixed SAM sites not closing after killing their target or being ordered to stop. [[#9762](https://github.com/OpenRA/OpenRA/pull/9762)]
* Fixed issues in several mission scripts. [[#9280](https://github.com/OpenRA/OpenRA/pull/9280), [#9417](https://github.com/OpenRA/OpenRA/pull/9417)]
* Added several new multi-player maps. [[#9018](https://github.com/OpenRA/OpenRA/pull/9018), [#9534](https://github.com/OpenRA/OpenRA/pull/9534), [#9564](https://github.com/OpenRA/OpenRA/pull/9564)]
* Added more tiles to the DESERT tileset, and fixed some cliff tiles that were incorrectly marked as buildable. [[#9273](https://github.com/OpenRA/OpenRA/pull/9273), [#9284](https://github.com/OpenRA/OpenRA/pull/9284)]
* Added two new single-player missions: Special Ops GDI01 from the Nintendo 64 version of C&C TD, and GDI06 featuring the Commando. [[#9118](https://github.com/openra/openra/pull/9118), [#9485](https://github.com/openra/openra/pull/9485), [#9550](https://github.com/OpenRA/OpenRA/pull/9550)]
* Changed "Defence" building queue name to "Support". [[#9062](https://github.com/OpenRA/OpenRA/pull/9062)]
* Changed balance: [[#9506](https://github.com/openra/openra/pull/9506)]
  * Reduced price of SAM sites from 750 to 700.
  * Reduced price for the MLRS from 1200 to 1000.
  * Reduced value of blue Tiberium.
  * Increased repair speed of the repair pad.
  * Increased chance of infantry evading being crushed.
  * Increased delay between air strikes to 3:30min from 3:00min.
  * Reduced veterancy bonuses. [[#9017](https://github.com/OpenRA/OpenRA/pull/9017)]
  * Sandbags and chain link barriers no longer block projectiles. [[#9339](https://github.com/OpenRA/OpenRA/pull/9339)]
  * Crates are now hidden under the fog, and spawn only after one minute. [[#9096](https://github.com/OpenRA/OpenRA/pull/9096), [#9060](https://github.com/openra/openra/pull/9060), [#9637](https://github.com/OpenRA/OpenRA/pull/9637)]
* Changed airplane's cruise altitude to twice its former value. [[#9618](https://github.com/OpenRA/OpenRA/pull/9618)]

**Red Alert**

* Fixed smudges being displayed on interior clear tiles. [[#9133](https://github.com/OpenRA/OpenRA/pull/9133)]
* Fixed buildings remaining visible under fog after being destroyed if the player has a GPS. [[#8797](https://github.com/OpenRA/OpenRA/pull/8797)]
* Fixed harvesters teleporting through War Factory doors. [[#9760](https://github.com/OpenRA/OpenRA/pull/9760)]
* Fixed spies not showing their real owner to allies when disguised. [[#8699](https://github.com/OpenRA/OpenRA/pull/8699)]
* Fixed water palette rotation effects in the DESERT tileset. [[#9103](https://github.com/OpenRA/OpenRA/pull/9103)]
* Fixed units automatically attacking oil derricks in `Arctic Triangle Affair`. [[#9563](https://github.com/OpenRA/OpenRA/pull/9563)]
* Fixed the chinook selection box size. [[#9568](https://github.com/OpenRA/OpenRA/pull/9568)]
* Fixed a collection of mission issues. [[#8727](https://github.com/OpenRA/OpenRA/pull/8727), [#9314](https://github.com/OpenRA/OpenRA/pull/9314), [#9412](https://github.com/OpenRA/OpenRA/pull/9412), [#9417](https://github.com/OpenRA/OpenRA/pull/9417), [#9448](https://github.com/OpenRA/OpenRA/pull/9448), [#9462](https://github.com/openra/openra/pull/9462), [#9563](https://github.com/OpenRA/OpenRA/pull/9563), [#9567](https://github.com/OpenRA/OpenRA/pull/9567), [#9600](https://github.com/OpenRA/OpenRA/pull/9600)]
* Fixed the health bars of explosive barrels being visible. [[#9758](https://github.com/OpenRA/OpenRA/pull/9758)]
* Added new single-player missions: Soviet 02b, Soviet 03, Soviet06a, Soviet06b and Soviet 07. [[#9515](https://github.com/OpenRA/OpenRA/pull/9515), [#9034](https://github.com/OpenRA/OpenRA/pull/9034), [#9562](https://github.com/openra/openra/pull/9562), [#9655](https://github.com/openra/openra/pull/9655), [#9656](https://github.com/OpenRA/OpenRA/pull/9656), [#9657](https://github.com/OpenRA/OpenRA/pull/9657)]
* Added GPS icons to badger planes. [[#9218](https://github.com/OpenRA/OpenRA/pull/9218)]
* Added weather effects to Fort Lonestar & Snow Town. [[#8766](https://github.com/OpenRA/OpenRA/pull/8766)]
* Changed balance:
   * Gap generators remain active when shroud is disabled in the lobby. [[#8792](https://github.com/OpenRA/OpenRA/pull/8792)]
   * Shock trooper health reduced from `100` to `60`. [[#9248](https://github.com/OpenRA/OpenRA/pull/9248)]
   * Sonar pulse no longer reveals shroud. [[#9084](https://github.com/OpenRA/OpenRA/pull/9084)]
   * Sandbags and chain link barriers no longer block projectiles. [[#9339](https://github.com/OpenRA/OpenRA/pull/9339)]
   * Destroyed planes crash at a steeper angle. [[#9469](https://github.com/OpenRA/OpenRA/pull/9469)]
   * MCVs can only be found in crates if the player has lost their last one. [[#9649](https://github.com/OpenRA/OpenRA/pull/9649)]
   * Hijackers now cloak when stationary, are faster and less likely to be crushed. [[#9668](https://github.com/openra/openra/pull/9668), [#9821](https://github.com/openra/openra/pull/9821)]
   * Reduced chinook sight range from 12 to 10 cells. [[#9668](https://github.com/openra/openra/pull/9668)]
   * Reduced flak truck weapon range from 8 to 6 cells. [[#9668](https://github.com/openra/openra/pull/9668)]
   * Reduced veterancy bonuses. [[#9017](https://github.com/OpenRA/OpenRA/pull/9017)]
   * Fake structures are no longer revealed by their health bar. [[#9730](https://github.com/OpenRA/OpenRA/pull/9730)]
   * Crates are now hidden under the fog, and spawn only after one minute. [[#9096](https://github.com/OpenRA/OpenRA/pull/9096), [#9060](https://github.com/openra/openra/pull/9060), [#9637](https://github.com/OpenRA/OpenRA/pull/9637)]
* Changed chrono tanks to use a support-power-like charge bar instead of pips. [[#9700](https://github.com/OpenRA/OpenRA/pull/9700), [#9708](https://github.com/OpenRA/OpenRA/pull/9708)]
* Changed the cloak effect to use tranlucency instead of shadow. [[#8996](https://github.com/OpenRA/OpenRA/pull/8996)]

**Dune 2000**

* Fixed some cliffs and rocks in the `ARAKIS` tileset not blocking paths. [[#9185](https://github.com/OpenRA/OpenRA/pull/9185), [#9323](https://github.com/OpenRA/OpenRA/pull/9323)]
* Fixed Fremen sietches being damaged without concrete foundations. [[#9527](https://github.com/OpenRA/OpenRA/pull/9527)]
* Fixed missing Fremen selection voice. [[#9674](https://github.com/OpenRA/OpenRA/pull/9674)]
* Fixed missing observer clock. [[#9719](https://github.com/OpenRA/OpenRA/pull/9719)]
* Added spice blooms. [[#8987](https://github.com/OpenRA/OpenRA/pull/8987)]
* Added the Thumper infantry. [[#9771](https://github.com/OpenRA/OpenRA/pull/9771)]
* Added new missions Atreides02a and Atreides02b. [[#9402](https://github.com/openra/openra/pull/9402), [#9512](https://github.com/openra/openra/pull/9512)]
* Changed internal actor and weapon names to match the original game. Use the utility to upgrade your maps automatically. [[#9278](https://github.com/OpenRA/OpenRA/pull/9278), [#9283](https://github.com/OpenRA/OpenRA/pull/9283)]
* Changed game balance to match the original game. [[#9282](https://github.com/OpenRA/OpenRA/pull/9282), [#9338](https://github.com/OpenRA/OpenRA/pull/9338), [#9340](https://github.com/OpenRA/OpenRA/pull/9340),[#9341](https://github.com/OpenRA/OpenRA/pull/9341), [#9407](https://github.com/OpenRA/OpenRA/pull/9407), [#9406](https://github.com/OpenRA/OpenRA/pull/9406), [#9408](https://github.com/OpenRA/OpenRA/pull/9408), [#9418](https://github.com/OpenRA/OpenRA/pull/9418), [#9453](https://github.com/OpenRA/OpenRA/pull/9453), [#9521](https://github.com/openra/openra/pull/9521), [#9458](https://github.com/openra/openra/pull/9458), [#9459](https://github.com/OpenRA/OpenRA/pull/9459), [#9615](https://github.com/openra/openra/pull/9615), [#9676](https://github.com/openra/openra/pull/9676), [#9702](https://github.com/OpenRA/OpenRA/pull/9702), [#9785](https://github.com/openra/openra/pull/9785), [#9825](https://github.com/OpenRA/OpenRA/pull/9825)]

**Engine / Modding / Scripting**

* Fixed move animations freezing after an actor attacks. [[#8988](https://github.com/OpenRA/OpenRA/pull/8988)]
* Fixed some minor Lua API and trait documentation errors. [[#9134](https://github.com/OpenRA/OpenRA/pull/9134)]
* Fixed a potential crash in `Attack*` if no armaments are enabled. [[#9304](https://github.com/OpenRA/OpenRA/pull/9304)]
* Fixed overlay traits being visible when they are not active. [[#9377](https://github.com/OpenRA/OpenRA/pull/9377), [#9681](https://github.com/OpenRA/OpenRA/pull/9681)]
* Fixed queued actions running in a different order to which they were queued. [[#9288](https://github.com/OpenRA/OpenRA/pull/9288), [#9749](https://github.com/openra/openra/pull/9749)]
* Fixed actors with large health radii not receiving damage from some warhead impacts. [[#9174](https://github.com/OpenRA/OpenRA/pull/9174)]
* Fixed map `StartingMusic` overriding `BackgroundMusic`. [[#9666](https://github.com/OpenRA/OpenRA/pull/9666)]
* Fixed a crash when spawning resources near the edges on maps with bogus cordons. [[#9528](https://github.com/OpenRA/OpenRA/pull/9528)]
* Added support for sequences that combine art from multiple sprites. [[#9547](https://github.com/OpenRA/OpenRA/pull/9547)]
* Added new lint checks for validating mod and map rules. [[#8749](https://github.com/OpenRA/OpenRA/pull/8749), [#9701](https://github.com/OpenRA/OpenRA/pull/9701), [#9384](https://github.com/OpenRA/OpenRA/pull/9384), [#9748](https://github.com/openra/openra/pull/9748), [#9720](https://github.com/OpenRA/OpenRA/pull/9720)]
* Added support for random sprite sequences in the `Bullet` projectile. [[#8952](https://github.com/OpenRA/OpenRA/pull/8952), [#9186](https://github.com/OpenRA/OpenRA/pull/9186)]
* Added support for map-placed actors with plug upgrades. [#9159](https://github.com/OpenRA/OpenRA/pull/9159)]
* Added upgrade support to several traits. [[#8727](https://github.com/OpenRA/OpenRA/pull/8727), [#8838](https://github.com/OpenRA/OpenRA/pull/8838), [#9200](https://github.com/OpenRA/OpenRA/pull/9200), [#9270](https://github.com/OpenRA/OpenRA/pull/9270)]
* Added `RangeMultiplier` trait to apply a range modifier via an upgrade. [[#8760](https://github.com/OpenRA/OpenRA/pull/8760)]
* Added a `DisableMovementOnUpgrade` trait to disable an actors movement via an upgrade. [[#9435](https://github.com/OpenRA/OpenRA/pull/9435)]
* Added `IRulesetLoaded` interface for TraitInfos that need to query information during initialization. [[#8760](https://github.com/OpenRA/OpenRA/pull/8760), [#9447](https://github.com/openra/openra/pull/9447), [#9450](https://github.com/openra/openra/pull/9450), [#9532](https://github.com/OpenRA/OpenRA/pull/9532)]
* Added a new `SpawnActorOnDeath` trait that replaces `SpawnViceroid` and `LeavesHusk`. [[#8744](https://github.com/OpenRA/OpenRA/pull/8744), [#9051](https://github.com/OpenRA/OpenRA/pull/9051)]
* Added support for custom icon overlay palettes. [[#9129](https://github.com/OpenRA/OpenRA/pull/9129), [#9220](https://github.com/OpenRA/OpenRA/pull/9220)]
* Added the ability to include allies to the `HideMapCrateAction` trait. [[#9219](https://github.com/OpenRA/OpenRA/pull/9219)]
* Added a visualisation for warhead spreads to the combat debug overlay. [[#9465](https://github.com/OpenRA/OpenRA/pull/9465)]
* Added support for defining music tracks in `map.yaml`. [[#9488](https://github.com/OpenRA/OpenRA/pull/9488)]
* Added a function to check for prerequisites to the Lua API. [[#9471](https://github.com/openra/openra/pull/9471)]
* Added a function for changing background audio to the Lua API. [[#9494](https://github.com/OpenRA/OpenRA/pull/9494)]
* Added `Height` property to `BlocksProjectiles` for limiting blockage. [[#9706](https://github.com/OpenRA/OpenRA/pull/9706)]
* Added support for actor-producing support powers. [[#9521](https://github.com/openra/openra/pull/9521)]
* Added cursor and stances definitions to the `Armament` trait. [[#8768](https://github.com/openra/openra/pull/8768)]
* Added support for configuring the cruise altitude, delayed homing activation, and airbursts to missiles. [[#8717](https://github.com/openra/openra/pull/8717), [#9646](https://github.com/openra/openra/pull/9646), [#9746](https://github.com/openra/openra/pull/9746)]
* Added initial support for tileset depth sprites. [[#9476](https://github.com/OpenRA/OpenRA/pull/9476)]
* Added information about movement classes to the debug output of the domain calculation. [[#9633](https://github.com/openra/openra/pull/9633)]
* Added checks for invalid HVA files. [[#9718](https://github.com/OpenRA/OpenRA/pull/9718)]
* Added an ActorInit for unit stances. [[#9611](https://github.com/OpenRA/OpenRA/pull/9611)]
* Improved logging for OpenGL errors that occur at game start. [[#9474](https://github.com/openra/openra/pull/9474)]
* Improved in-game performance and memory usage. [[#9022](https://github.com/OpenRA/OpenRA/pull/9022), [#9023](https://github.com/OpenRA/OpenRA/pull/9023), [#9058](https://github.com/OpenRA/OpenRA/pull/9058), [#9105](https://github.com/OpenRA/OpenRA/pull/9105), [#9140](https://github.com/OpenRA/OpenRA/pull/9140), [#9141](https://github.com/OpenRA/OpenRA/pull/9141), [#9144](https://github.com/OpenRA/OpenRA/pull/9144), [#9246](https://github.com/OpenRA/OpenRA/pull/9246), [#9250](https://github.com/OpenRA/OpenRA/pull/9250), [#9264](https://github.com/OpenRA/OpenRA/pull/9264), [#9279](https://github.com/OpenRA/OpenRA/pull/9279), [#9293](https://github.com/OpenRA/OpenRA/pull/9293), [#9295](https://github.com/OpenRA/OpenRA/pull/9295), [#9296](https://github.com/OpenRA/OpenRA/pull/9296), [#9302](https://github.com/OpenRA/OpenRA/pull/9302), [#9356](https://github.com/OpenRA/OpenRA/pull/9356), [#9359](https://github.com/OpenRA/OpenRA/pull/9359), [#9332](https://github.com/OpenRA/OpenRA/pull/9332), [#9313](https://github.com/OpenRA/OpenRA/pull/9313), [#9262](https://github.com/OpenRA/OpenRA/pull/9262), [#9400](https://github.com/OpenRA/OpenRA/pull/9400), [#9445](https://github.com/OpenRA/OpenRA/pull/9445), [#9635](https://github.com/OpenRA/OpenRA/pull/9635), [#9636](https://github.com/OpenRA/OpenRA/pull/9636), [#9753](https://github.com/OpenRA/OpenRA/pull/9753)]
* Improved support for custom player palettes remap ranges. [[#9654](https://github.com/OpenRA/OpenRA/pull/9654)]
* Improved `DeployToUpgrade` trait with various new options. [[#9124](https://github.com/OpenRA/OpenRA/pull/9124), [#9578](https://github.com/OpenRA/OpenRA/pull/9578)]
* Changed several trait properties from cell ranges to world ranges. [[#9301](https://github.com/OpenRA/OpenRA/pull/9301)]
* Changed the way that the map grid type is defined in mod.yaml. Modders will have to manually adjust their mods for this change. [[#9342](https://github.com/OpenRA/OpenRA/pull/9342), [#9526](https://github.com/OpenRA/OpenRA/pull/9526)]
* Changed the names of several other render traits to follow existing conventions. [[#9390](https://github.com/OpenRA/OpenRA/pull/9390), [#9542](https://github.com/OpenRA/OpenRA/pull/9542)]
* Changed the output logging format for dedicated servers. [[#9026](https://github.com/OpenRA/OpenRA/pull/9026)]
* Replaced the type-specific `Targetable*` traits with a new, unified `Targetable` trait. [[#8727](https://github.com/OpenRA/OpenRA/pull/8727)]
* Replaced the `Plane` and `Helicopter` traits with a new, unified `Aircraft` trait. [[#9054](https://github.com/OpenRA/OpenRA/pull/9054)]
* Removed engine assumption that 0% versus an armor type means actors with that armor are not targetable. Use `ValidTargets`/`InvalidTargets` instead. [[#9006](https://github.com/OpenRA/OpenRA/pull/9006)]
* Removed the specific `Render*` traits. Use `RenderSprites` + `WithSpriteBody` and its derivatives instead. [[#9004](https://github.com/OpenRA/OpenRA/pull/9004), [#9189](https://github.com/OpenRA/OpenRA/pull/9189), [#9231](https://github.com/OpenRA/OpenRA/pull/9231)]
* Removed `WaterPaletteRotation`. Use `RotationPaletteEffect` instead. [[#9103](https://github.com/OpenRA/OpenRA/pull/9103)]
* Removed the `Heal` and `AutoHeal` traits. Use the regular `Attack*` traits instead. [[#8768](https://github.com/openra/openra/pull/8768)]

**Map Editor**

* Fixed maps appearing multiple times in the map chooser after saving. [[#9661](https://github.com/OpenRA/OpenRA/pull/9661)]
* Added a cell coordinate display. [[#9089](https://github.com/OpenRA/OpenRA/pull/9089)]
* Added a map cash counter. [[#9139](https://github.com/OpenRA/OpenRA/pull/9139), [#9711](https://github.com/openra/openra/pull/9711)]
* Added owner and faction information to tooltips. [[#9715](https://github.com/OpenRA/OpenRA/pull/9715)]
* Changed actor rotation to use the mouse scrollwheel instead of left-clicking on them. [[#9258](https://github.com/OpenRA/OpenRA/pull/9258)]
* Changed the tile/overlay/actor list to use the full screen height. [[#9551](https://github.com/OpenRA/OpenRA/pull/9551)]

**Packaging & Utility**

* Added checks for syntax errors in Lua scripts. [[#8939](https://github.com/OpenRA/OpenRA/pull/8939)]
* Added a check for missing `luac` installations. [[#9330](https://github.com/OpenRA/OpenRA/pull/9330)]
* Added simple argument verification. [[#9397](https://github.com/openra/openra/pull/9397), [#9714](https://github.com/openra/openra/pull/9714)]
* Updated the bundled MaxMind GeoIP library to version 2.3.1. [[#9175](https://github.com/OpenRA/OpenRA/pull/9175)]
* Removed the actor stats export command. [[#9272](https://github.com/OpenRA/OpenRA/pull/9272)]
* Removed redundant palette and cursor files. [[#9483](https://github.com/openra/openra/pull/9483)]