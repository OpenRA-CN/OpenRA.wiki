This is the changelog for the development branch. The changelog for the latest stable release is [here](Changelog). Archived changelogs from previous releases can be found on the [historical changelogs](Historical-Changelogs) page

Next release cycle
--------------------

**General Improvements**
* Fixed several issues with aircraft behaviour. [[#8886](https://github.com/OpenRA/OpenRA/pull/8886), [#8938](https://github.com/OpenRA/OpenRA/pull/8938), [#9036](https://github.com/OpenRA/OpenRA/pull/9036), [#9054](https://github.com/OpenRA/OpenRA/pull/9054)]
* Fixed a crash when the client has problems to get the IP-Address from the NAT Devices. [[#9215](https://github.com/OpenRA/OpenRA/pull/9215)]
* Fixed a crash in the map browser caused by maps with missing Author. [[#9425](https://github.com/OpenRA/OpenRA/pull/9425)]
* Fixed a long-standing issue that caused sporadic crashes on Windows systems. [[#9437](https://github.com/openra/openra/pull/9437)]
* Fixed cloaked buildings getting revealed by tooltips. [[#9090](https://github.com/openra/openra/pull/9090)]
* Fixed bridge rendering glitches [[#9327](https://github.com/OpenRA/OpenRA/pull/9327)]
* Fixed a crash when spawning resources near the edges on maps with bogus cordons. [[#9528](https://github.com/OpenRA/OpenRA/pull/9528)]
* Fixed a crash when using the 'Select units by type' hotkey just when a selected unit died. [[#9545](https://github.com/openra/openra/pull/9545)]
* Fixed missing turret recoil. [[#9588](https://github.com/OpenRA/OpenRA/pull/9588)]
* Fixed attack move for units adhering to the defend stance with armaments containing different ranges. [[#9581](https://github.com/OpenRA/OpenRA/pull/9581)]
* Fixed map `StartingMusic` overriding `BackgroundMusic`. [[#9666](https://github.com/OpenRA/OpenRA/pull/9666)]
* Fixed a number of targeting and visibility issues. [[#9672](https://github.com/openra/openra/pull/9672)]
* Fixed replays freezing when another player disconnects. [[#9389](https://github.com/openra/openra/pull/9389), [#9769](https://github.com/OpenRA/OpenRA/pull/9769)]
* Added a new server browser and lobby designed around a new global chat channel. [[#8636](https://github.com/OpenRA/OpenRA/pull/8636), [#8792](https://github.com/OpenRA/OpenRA/pull/8792), [#9491](https://github.com/OpenRA/OpenRA/pull/9491), [#9546](https://github.com/openra/openra/pull/9546), [#9586](https://github.com/openra/openra/pull/9586), [#9682](https://github.com/openra/openra/pull/9682), [#9692](https://github.com/openra/openra/pull/9692), [#9744](https://github.com/OpenRA/OpenRA/pull/9744)]
* Added a game speed selector for single- and multiplayer- games. [[#9255](https://github.com/OpenRA/OpenRA/pull/9255), [#9387](https://github.com/openra/openra/pull/9387), [#9486](https://github.com/OpenRA/OpenRA/pull/9486), [#9628](https://github.com/OpenRA/OpenRA/pull/9628)]
* Added number of players to choose map filter. [[#9361](https://github.com/OpenRA/OpenRA/pull/9361)]
* Added building placement awareness to units. They will move out of the way if they occupy the location at which a player wants to place a building. [[#9239](https://github.com/OpenRA/OpenRA/pull/9239)]
* Added an initial spawn delay of one minutes to crates. [[#9060](https://github.com/openra/openra/pull/9060), [#9637](https://github.com/OpenRA/OpenRA/pull/9637)]
* Added support for more hotkeys for spectators. [[#9307](https://github.com/OpenRA/OpenRA/pull/9307), [#9540](https://github.com/OpenRA/OpenRA/pull/9540)]
* Added support for "Joystick" scrolling, which works like in Tiberian Sun and Red Alert 2. [[#9518](https://github.com/OpenRA/OpenRA/pull/9518), [#9638](https://github.com/OpenRA/OpenRA/pull/9638)]
* Added hotkey configuration for map scrolling. [[#9520](https://github.com/OpenRA/OpenRA/pull/9520)]
* Added support for defining music tracks in `map.yaml`. [[#9488](https://github.com/OpenRA/OpenRA/pull/9488)]
* Added support for weather effects [[#8766](https://github.com/OpenRA/OpenRA/pull/8766)]
* Changed crates to be hidden under fog. [[#9096](https://github.com/OpenRA/OpenRA/pull/9096)]
* Changed mod asset installation to use the shared mod chooser. [[#9263](https://github.com/OpenRA/OpenRA/pull/9263)]
* Changed radar notifications to be visible to allies and spectators. [[#9307](https://github.com/OpenRA/OpenRA/pull/9307)]
* Changed the AI to limit the number of harvesters it builds. [[#9222](https://github.com/OpenRA/OpenRA/pull/9222)]

**Tiberian Dawn**

* Fixed GDI production in Nod mission 5 (Warthog Hunt). [[#9280](https://github.com/OpenRA/OpenRA/pull/9280)]
* Fixed some cliff tiles that were marked as buildable on. [[#9273](https://github.com/OpenRA/OpenRA/pull/9273)]
* Fixed issues in the mission scripts of gdi01, nod02 (a & b), nod05. [[#9417](https://github.com/OpenRA/OpenRA/pull/9417)]
* Fixed SAM sites not closing after killing their target or being ordered to stop. [[#9762](https://github.com/OpenRA/OpenRA/pull/9762)]
* Added several new multiplayer maps. [[#9018](https://github.com/OpenRA/OpenRA/pull/9018), [#9534](https://github.com/OpenRA/OpenRA/pull/9534), [#9564](https://github.com/OpenRA/OpenRA/pull/9564)]
* Added more tiles to the DESERT tileset. [[#9284](https://github.com/OpenRA/OpenRA/pull/9284)]
* Added a new single-player mission, Special Ops GDI01 from the Nintendo 64 version of C&C TD. [[#9118](https://github.com/openra/openra/pull/9118), [#9485](https://github.com/openra/openra/pull/9485)]
* Added GDI mission 6 including weather effects. [[#9550](https://github.com/OpenRA/OpenRA/pull/9550)]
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
* Changed airplanes cruise altitude from 1280 to 2560. [[#9618](https://github.com/OpenRA/OpenRA/pull/9618)]

**Red Alert**

* Fixed smudges being displayed on interior clear tiles. [[#9133](https://github.com/OpenRA/OpenRA/pull/9133)]
* Fixed buildings remaining visible under fog after being destroyed if the player has a GPS. [[#8797](https://github.com/OpenRA/OpenRA/pull/8797)]
* Fixed spies not showing their real owner to allies when disguised. [[#8699](https://github.com/OpenRA/OpenRA/pull/8699)]
* Fixed water palette rotation effects in the DESERT tileset. [[#9103](https://github.com/OpenRA/OpenRA/pull/9103)]
* Fixed units automatically attacking oil derricks in `Arctic Triangle Affair`. [[#9563](https://github.com/OpenRA/OpenRA/pull/9563)]
* Fixed the chinook selection box size. [[#9568](https://github.com/OpenRA/OpenRA/pull/9568)]
* Fixed a collection of mission issues. [[#8727](https://github.com/OpenRA/OpenRA/pull/8727), [#9314](https://github.com/OpenRA/OpenRA/pull/9314), [#9412](https://github.com/OpenRA/OpenRA/pull/9412), [#9417](https://github.com/OpenRA/OpenRA/pull/9417), [#9448](https://github.com/OpenRA/OpenRA/pull/9448), [#9462](https://github.com/openra/openra/pull/9462), [#9563](https://github.com/OpenRA/OpenRA/pull/9563), [#9567](https://github.com/OpenRA/OpenRA/pull/9567), [#9600](https://github.com/OpenRA/OpenRA/pull/9600)]
* Fixed the health bars from explosive barrels being visible. [[#9758](https://github.com/OpenRA/OpenRA/pull/9758)]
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
   * Hijackers now cloak when stationary, and are less likely to be crushed. [[#9668](https://github.com/openra/openra/pull/9668)]
   * Reduced chinook sight range from 12 to 10 cells. [[#9668](https://github.com/openra/openra/pull/9668)]
   * Reduced flak truck weapon range from 8 to 6 cells. [[#9668](https://github.com/openra/openra/pull/9668)]
   * Reduced veterancy bonuses. [[#9017](https://github.com/OpenRA/OpenRA/pull/9017)]
   * Fake structures are no longer revealed by their health bar. [[#9730](https://github.com/OpenRA/OpenRA/pull/9730)]
* Changed AI to limit the amount of dogs trained. [[#9222](https://github.com/OpenRA/OpenRA/pull/9222)]
* Changed chrono tanks to use a support-power-like charge bar instead of pips.[[#9700](https://github.com/OpenRA/OpenRA/pull/9700), [#9708](https://github.com/OpenRA/OpenRA/pull/9708)]

**Dune 2000**

* Fixed some cliffs and rocks in the `ARAKIS` tileset not blocking paths. [[#9185](https://github.com/OpenRA/OpenRA/pull/9185), [#9323](https://github.com/OpenRA/OpenRA/pull/9323)]
* Fixed Fremen sietches being damaged without concrete foundations. [[#9527](https://github.com/OpenRA/OpenRA/pull/9527)]
* Fixed missing Fremen selection voice. [[#9674](https://github.com/OpenRA/OpenRA/pull/9674)]
* Fixed missing observer clock. [[#9719](https://github.com/OpenRA/OpenRA/pull/9719)]
* Added spice blooms. [[#8987](https://github.com/OpenRA/OpenRA/pull/8987)]* Added new missions Atreides02a and Atreides02b. [[#9402](https://github.com/openra/openra/pull/9402), [#9512](https://github.com/openra/openra/pull/9512)]
* Changed internal actor and weapon names to match the original game. Use the utility to upgrade your maps automatically. [[#9278](https://github.com/OpenRA/OpenRA/pull/9278), [#9283](https://github.com/OpenRA/OpenRA/pull/9283)]
* Changed game balance to match the original game. [[#9282](https://github.com/OpenRA/OpenRA/pull/9282), [#9338](https://github.com/OpenRA/OpenRA/pull/9338), [#9340](https://github.com/OpenRA/OpenRA/pull/9340),[#9341](https://github.com/OpenRA/OpenRA/pull/9341), [#9407](https://github.com/OpenRA/OpenRA/pull/9407), [#9406](https://github.com/OpenRA/OpenRA/pull/9406), [#9408](https://github.com/OpenRA/OpenRA/pull/9408), [#9418](https://github.com/OpenRA/OpenRA/pull/9418), [#9453](https://github.com/OpenRA/OpenRA/pull/9453), [#9521](https://github.com/openra/openra/pull/9521), [#9459](https://github.com/OpenRA/OpenRA/pull/9459), [#9702](https://github.com/OpenRA/OpenRA/pull/9702)]

**Engine / Modding**

* Fixed a crash when using the `WithBarrel` trait. [[#8838](https://github.com/OpenRA/OpenRA/pull/8838)]
* Fixed `WithAttackAnimation` breaking `WithMoveAnimation`. [[#8988](https://github.com/OpenRA/OpenRA/pull/8988)]
* Fixed some minor Lua and documentation errors. [[#9134](https://github.com/OpenRA/OpenRA/pull/9134)]
* Fixed potential crash in Attack* if no armaments are enabled. [[#9304](https://github.com/OpenRA/OpenRA/pull/9304)]
* Fixed `WithBuildingPlacedOverlay` and `WithRepairOverlay` not disappearing after the animation completes. [[#9377](https://github.com/OpenRA/OpenRA/pull/9377)]
* Fixed error message when OpenGL context creation fails. [[#9474](https://github.com/openra/openra/pull/9474)]
* Fixed a crash when trying to host a server on a busy port. [[#9355](https://github.com/OpenRA/OpenRA/pull/9355)]
* Fixed bots attempting to issue orders to units outside the world. [[#9442](https://github.com/OpenRA/OpenRA/pull/9442)]
* Fixed UI actions being queued in disordered sequence. [[#9288](https://github.com/OpenRA/OpenRA/pull/9288), [#9749](https://github.com/openra/openra/pull/9749)]
* Added support for aggregate sequences. [[#9547](https://github.com/OpenRA/OpenRA/pull/9547)]
* Added pre-multiplied alpha palettes for cloak effects. [[#8996](https://github.com/OpenRA/OpenRA/pull/8996)]
* Added a fallback resource search for AI bots that scans the whole map and avoids threats. [[#9256](https://github.com/OpenRA/OpenRA/pull/9256)]
* Added new lint checks for validating mod and map rules. [[#8749](https://github.com/OpenRA/OpenRA/pull/8749), [#9701](https://github.com/OpenRA/OpenRA/pull/9701), [#9384](https://github.com/OpenRA/OpenRA/pull/9384), [#9748](https://github.com/openra/openra/pull/9748), [#9720](https://github.com/OpenRA/OpenRA/pull/9720)]
* Added support for random sprite sequences in the `Bullet` projectile. [[#8952](https://github.com/OpenRA/OpenRA/pull/8952), [#9186](https://github.com/OpenRA/OpenRA/pull/9186)]
* Added support for initial plugs in map placed actors. [#9159](https://github.com/OpenRA/OpenRA/pull/9159)]
* Added `QuantizeFacingsFromSequence` to derive facings from sprites. This trait or `BodyOrientation` is a mandatory requirement now. [[#9004](https://github.com/OpenRA/OpenRA/pull/9004)]
* Added upgrade support to `SeedsResources` [[#9200](https://github.com/OpenRA/OpenRA/pull/9200)]
* Added `UnitLimits` to the AI configuration. [[#9222](https://github.com/OpenRA/OpenRA/pull/9222)]
* Added `TargetTypes` by upgrade. [[#8727](https://github.com/OpenRA/OpenRA/pull/8727)]
* Added `IRulesetLoaded` which traits can implement to query information from the rules or other traits. [[#8760](https://github.com/OpenRA/OpenRA/pull/8760), [#9447](https://github.com/openra/openra/pull/9447), [#9450](https://github.com/openra/openra/pull/9450), [#9532](https://github.com/OpenRA/OpenRA/pull/9532)]
* Added `RangeMultiplier`. [[#8760](https://github.com/OpenRA/OpenRA/pull/8760)]
* Added the ability to include allies to the `HideMapCrateAction` trait. [[#9219](https://github.com/OpenRA/OpenRA/pull/9219)]
* Added `TargetExtraSearchRadius` to `SpreadDamageWarhead` to ensure actors with a large health radius take damage. [[#9174](https://github.com/OpenRA/OpenRA/pull/9174)]
* Added support for toggling the `BlocksProjectiles` trait using upgradables. [[#9270](https://github.com/OpenRA/OpenRA/pull/9270)]
* Added a `DisableMovementOnUpgrade` trait. [[#9435](https://github.com/OpenRA/OpenRA/pull/9435)]
* Added warhead visualization to combat debug overlay. [[#9465](https://github.com/OpenRA/OpenRA/pull/9465)]
* Added a function to check for prerequisites to the Lua API. [[#9471](https://github.com/openra/openra/pull/9471)]
* Added a function for changing background audio to the Lua API. [[#9494](https://github.com/OpenRA/OpenRA/pull/9494)]
* Added support for actor-producing support powers. [[#9521](https://github.com/openra/openra/pull/9521)]
* Added cursor and stances definitions to the Armament trait. [[#8768](https://github.com/openra/openra/pull/8768)]
* Added support for cruise altitude, delayed homing activation and airbursts to missiles. [[#8717](https://github.com/openra/openra/pull/8717), [#9646](https://github.com/openra/openra/pull/9646), [#9746](https://github.com/openra/openra/pull/9746)]
* Added initial support for tileset depth sprites. [[#9476](https://github.com/OpenRA/OpenRA/pull/9476)]
* Added information about movement classes to the debug output of the domain calculation. [[#9633](https://github.com/openra/openra/pull/9633)]
* Added checks for invalid HVA files. [[#9718](https://github.com/OpenRA/OpenRA/pull/9718)]
* Improved in-game performance and memory usage. [[#9022](https://github.com/OpenRA/OpenRA/pull/9022), [#9023](https://github.com/OpenRA/OpenRA/pull/9023), [#9058](https://github.com/OpenRA/OpenRA/pull/9058), [#9105](https://github.com/OpenRA/OpenRA/pull/9105), [#9140](https://github.com/OpenRA/OpenRA/pull/9140), [#9141](https://github.com/OpenRA/OpenRA/pull/9141), [#9144](https://github.com/OpenRA/OpenRA/pull/9144), [#9246](https://github.com/OpenRA/OpenRA/pull/9246), [#9250](https://github.com/OpenRA/OpenRA/pull/9250), [#9264](https://github.com/OpenRA/OpenRA/pull/9264), [#9279](https://github.com/OpenRA/OpenRA/pull/9279), [#9293](https://github.com/OpenRA/OpenRA/pull/9293), [#9295](https://github.com/OpenRA/OpenRA/pull/9295), [#9296](https://github.com/OpenRA/OpenRA/pull/9296), [#9302](https://github.com/openra/openra/pull/9302),[#9356](https://github.com/OpenRA/OpenRA/pull/9356), [#9359](https://github.com/OpenRA/OpenRA/pull/9359), [#9332](https://github.com/OpenRA/OpenRA/pull/9332), [#9313](https://github.com/OpenRA/OpenRA/pull/9313), [#9262](https://github.com/openra/openra/pull/9262), [#9400](https://github.com/OpenRA/OpenRA/pull/9400), [#9445](https://github.com/openra/openra/pull/9445), [#9635](https://github.com/openra/openra/pull/9635), [#9636](https://github.com/OpenRA/OpenRA/pull/9636), [#9753](https://github.com/openra/openra/pull/9753)]
* Changed DeployToUpgrade to support various new features. [[#9124](https://github.com/OpenRA/OpenRA/pull/9124), [#9578](https://github.com/OpenRA/OpenRA/pull/9578)]
* Changed several trait properties from cell ranges to world ranges. [[#9301](https://github.com/OpenRA/OpenRA/pull/9301)]
* Moved the `Health` trait to the `OpenRA.Mods.Common` project. [[#9593](https://github.com/OpenRA/OpenRA/pull/9593)]
* Renamed MapGrid types, `Rectangle` to `Rectangular` and `Diamond` to `RectangularIsometric`. [[#9526](https://github.com/OpenRA/OpenRA/pull/9526)]
* Renamed `WithMuzzleFlash` trait to `WithMuzzleOverlay`. [[#9390](https://github.com/OpenRA/OpenRA/pull/9390)]
* Renamed `WithRotor` trait to `WithSpriteRotorOverlay`. [[#9542](https://github.com/OpenRA/OpenRA/pull/9542)]
* Replaced `SpawnViceroid` and `LeavesHusk` with `SpawnActorOnDeath`. [[#8744](https://github.com/OpenRA/OpenRA/pull/8744), [#9051](https://github.com/OpenRA/OpenRA/pull/9051)]
* Replaced `TargetableSubmarine`, `TargetableAircraft`, `TargetableUnit`, `TargetableBuilding` with a generic `Targetable` trait. [[#8727](https://github.com/OpenRA/OpenRA/pull/8727)]
* Replaced the separate `TileSize`, `TileShape` and `SubCells` fields in the mod manifests (`mod.yaml`) with a single `MapGrid` field. [[#9342](https://github.com/OpenRA/OpenRA/pull/9342)]
* Replaced the Plane and Helicopter traits with a single Aircraft trait. Reinforcements can be scripted with all aircraft now.[[#9054](https://github.com/OpenRA/OpenRA/pull/9054)]
* Removed engine assumption that 0% versus an armor type means actors with that armor are not targetable. Use ValidTargets/InvalidTargets instead. [[#9006](https://github.com/OpenRA/OpenRA/pull/9006)]
* Removed `RenderBuilding` and its derivatives. Use `RenderSprites` + `WithSpriteBody` and its derivatives instead. [[#9189](https://github.com/OpenRA/OpenRA/pull/9189)]
* Removed `RenderSimple`. Use `RenderSprites` + `WithSpriteBody` instead. [[#9231](https://github.com/OpenRA/OpenRA/pull/9231)]
* Removed `WaterPaletteRotation`. Use `RotationPaletteEffect` instead. [[#9103](https://github.com/OpenRA/OpenRA/pull/9103)]
* Removed the Heal and AutoHeal traits. Use the regular Attack* traits instead. [[#8768](https://github.com/openra/openra/pull/8768)]
* Un-hardcoded several UI aspects related to icons. [[#9129](https://github.com/OpenRA/OpenRA/pull/9129), [#9220](https://github.com/OpenRA/OpenRA/pull/9220)]
* Un-hardcoded player color RemapIndex: to support any number of entries. [[#9654](https://github.com/OpenRA/OpenRA/pull/9654)]

**Dedicated server**

* Removed the game content check in headless mode. [[#9537](https://github.com/OpenRA/OpenRA/pull/9537)]
* Changed default time stamp format to be easily sortable. [[#9026](https://github.com/OpenRA/OpenRA/pull/9026)]

**Map Editor**

* Fixed tile/overlay/actor list widget not using the full screen height. [[#9551](https://github.com/OpenRA/OpenRA/pull/9551)]
* Fixed minimap preview getting duplicated after map save. [[#9661](https://github.com/OpenRA/OpenRA/pull/9661)]
* Added a coordinate display to the map editor. [[#9089](https://github.com/OpenRA/OpenRA/pull/9089)]
* Added a map cash counter to the map editor. [[#9139](https://github.com/OpenRA/OpenRA/pull/9139), [#9711](https://github.com/openra/openra/pull/9711)]
* Added owner and faction of units to tooltips [[#9715](https://github.com/OpenRA/OpenRA/pull/9715)]
* Changed the map editor to use mouse scrolling for rotating actors instead of left-clicking on them. [[#9258](https://github.com/OpenRA/OpenRA/pull/9258)]

**Packaging & Utility**

* Fixed the content installer not working on case sensitive OSes. [[#8773](https://github.com/OpenRA/OpenRA/pull/8773)]
* Added checks for syntax errors in Lua scripts. [[#8939](https://github.com/OpenRA/OpenRA/pull/8939)]
* Added a check for missing `luac` installations. [[#9330](https://github.com/OpenRA/OpenRA/pull/9330)]
* Added basic argument checking to the utility. [[#9397](https://github.com/openra/openra/pull/9397), [#9714](https://github.com/openra/openra/pull/9714)]
* Updated the MaxMind GeoIP dependencies to the 2.3.1 version. [[#9175](https://github.com/OpenRA/OpenRA/pull/9175)]
* Removed the actor stats export command. [[#9272](https://github.com/OpenRA/OpenRA/pull/9272)]
* Removed redundant palette and cursor files. [[#9483](https://github.com/openra/openra/pull/9483)]
* Reduced the size of shipped image files. [[#9478](https://github.com/openra/openra/pull/9478)]