This is the changelog for the _upcoming stable release_. The [changelog for the development branch](Changelog (bleed)) can be found separately.  Additionally, changes from earlier releases can be found on the [historical changelogs](https://github.com/OpenRA/OpenRA/wiki/Historical-Changelogs) page.

Playtest 20150830
-----------------

**General Improvements**

* Fixed a regression introduced in the last playtest which made crushing walls and entering pillboxes impossible. [[#9014](https://github.com/OpenRA/OpenRA/pull/9014)]
* Fixed shroud outside map bounds being transparent on screenshots. [[#9020](https://github.com/OpenRA/OpenRA/pull/9020)]
* Fixed the observer widgets being loaded multiple times at game end. [[#9032](https://github.com/OpenRA/OpenRA/pull/9032)]
* Fixed health bars being visible through shroud. [[#9071](https://github.com/OpenRA/OpenRA/pull/9071)]

**Tiberian Dawn**

* Fixed the missing music installation button. [[#9050](https://github.com/OpenRA/OpenRA/pull/9050)]

**Red Alert**

* Fixed a crash in the "Drop Zone W" map. [[#9053](https://github.com/OpenRA/OpenRA/pull/9053)]
* Fixed force fire allowing spy infiltration of allies. [[#9117](https://github.com/OpenRA/OpenRA/pull/9117)]
* Added veterancy build palette overlays in RA95 style. [[#9080](https://github.com/OpenRA/OpenRA/pull/9080)]

**Engine / Modding**

* Fixed a desync involving `WithCargo`. [[#9172](https://github.com/OpenRA/OpenRA/pull/9172)]
* Fixed a number of issues with `HideMapCrateAction` and `RevealMapCrateAction`. [[#9075](https://github.com/OpenRA/OpenRA/pull/9075)]

Playtest 20150808
-----------------

**General Improvements**

* Fixed unnecessary blinking of the options button in non-mission type maps. [[#8590](https://github.com/OpenRA/OpenRA/pull/8590)]
* Fixed range circle not being visible to allies and spectators. [[#8589](https://github.com/OpenRA/OpenRA/pull/8589)]
* Fixed a bug in the colorpicker where it will not display properly. [[#8618](https://github.com/OpenRA/OpenRA/pull/8618)]
* Fixed the AI not maintaining enough reserve power. Configurable per bot via `MinimumExcessPower`. [[#8679](https://github.com/OpenRA/OpenRA/pull/8679)]
* Fixed a crash when activating a nuke during sudden powerdown. [[#8682](https://github.com/OpenRA/OpenRA/pull/8682)]
* Fixed a crash during building placement under rare circumstances. [[#8701](https://github.com/OpenRA/OpenRA/pull/8701)]
* Fixed a crash on Windows when switching mods after launching the game via an `openra://` URL. [[#8716](https://github.com/openra/openra/pull/8716)]
* Fixed a crash when canceling a repair order at the wrong time. [[#8791](https://github.com/openra/openra/pull/8791)]
* Fixed performance problems due to the AI ordering their units too fast. [[#8770](https://github.com/OpenRA/OpenRA/pull/8770)]
* Fixed AI bots re-trying to place buildings even though there is no empty space. [[#8759](https://github.com/OpenRA/OpenRA/pull/8759)]
* Fixed the bot AI to get it into a state of low power due to bad building choices. [[#8759](https://github.com/OpenRA/OpenRA/pull/8759)]
* Fixed drop-down selectors opening at the top instead of scrolling to the selected item. [[#8902](https://github.com/OpenRA/OpenRA/pull/8902)]
* Fixed tooltips not disappearing when closing a dropdown menu. [[#8946](https://github.com/OpenRA/OpenRA/pull/8946)]
* Added a keyboard shortcut that toggles displaying the UI. [[#8582](https://github.com/openra/openra/pull/8582)]
* Added a log message to a client's server.log file when that client gets kicked due to broken maps. [[#8629](https://github.com/openra/openra/pull/8629)]
* Added a lobby notification to players when a map with custom rules is chosen. [[#8652](https://github.com/OpenRA/OpenRA/pull/8652)]
* Added an option to disable target lines. [[#8752](https://github.com/OpenRA/OpenRA/pull/8752)]
* Added back replay support for single-player missions. [[#8783](https://github.com/OpenRA/OpenRA/pull/8783)]
* Added a fallback for the "Jump to base" hotkey if the construction yard is destroyed. [[#8777](https://github.com/OpenRA/OpenRA/pull/8777)]
* Added support for "Command & Conquer: The First Decade" discs. [[#8170](https://github.com/OpenRA/OpenRA/pull/8170)]
* Improved hotkey resolution performance. [[#8624](https://github.com/OpenRA/OpenRA/pull/8624)]
* Improved ingame performance. [[#8625](https://github.com/OpenRA/OpenRA/pull/8625), [#8649](https://github.com/OpenRA/OpenRA/pull/8649), [#8672](https://github.com/openra/openra/pull/8672), [#8622]
(https://github.com/openra/openra/pull/8622)]
* Improved harvester logic. [[#8622](https://github.com/openra/openra/pull/8622)]
* Improved handling of pressing the ESC key in text fields. [[#8680](https://github.com/openra/openra/pull/8680), [#8888](https://github.com/openra/openra/pull/8888)]
* Changed the way music playback works. Map- or mod-defined music now always takes precedence over the user's choice and plays per map. The Map Music setting is gone. Use the volume slider to disable music instead. [[#8562](https://github.com/openra/openra/pull/8562), [#8876](https://github.com/openra/openra/pull/8876)]
* Changed the 'Empty' filter in the server browser to match the behaviour of the website's server browser. [[#8713](https://github.com/openra/openra/pull/8713)]
* Changed the score screen so that viewing the map after game-over is possible again. [[#8105](https://github.com/openra/openra/pull/8105)]

**Red Alert**

* Fixed drop zone / hot box mini games not supporting team games. [[#8598](https://github.com/OpenRA/OpenRA/pull/8598)]
* Fixed a crash in Soviet mission 5 (Distant Thunder). [[#8615](https://github.com/OpenRA/OpenRA/pull/8615)]
* Fixed a visual glitch with the closing animation of the Landing Craft. [[#8642](https://github.com/OpenRA/OpenRA/pull/8642)]
* Fixed a crash when disguising the spy as infantry without stand2. [[#8663](https://github.com/OpenRA/OpenRA/pull/8663)]
* Fixed some actor tooltips in missions. [[#8715](https://github.com/openra/openra/pull/8715)]
* Fixed hard to read password protected color in the server browser. [[#8683](https://github.com/openra/openra/pull/8683)]
* Fixed a helicopter overlapping a building due to a too low flight height. [[#8018](https://github.com/OpenRA/OpenRA/issues/8018)]
* Fixed chronoshift duration being visible to enemy players. [[#8805](https://github.com/OpenRA/OpenRA/pull/8805)]
* Fixed AI bots being too picky for viable paratrooper drop zones. [[#8809](https://github.com/OpenRA/OpenRA/pull/8809)]
* Fixed AI bots building dogs in excess by disabling it entirely. [[#8809](https://github.com/OpenRA/OpenRA/pull/8809)]
* Fixed AI placement problems with naval buildings. [[#8759](https://github.com/OpenRA/OpenRA/pull/8759)]
* Fixed crates being removed during long delivery flights crashing the game. [[#8833](https://github.com/OpenRA/OpenRA/pull/8833)]
* Fixed grenadier prone-stand sequences [[#8874](https://github.com/OpenRA/OpenRA/pull/8874)]
* Fixed crate drop aircraft spawning at too high altitudes. [[#8878](https://github.com/openra/openra/pull/8878)]
* Fixed `Einstein` and `Chan` missing a shadow on frame 25. [[#8914](https://github.com/OpenRA/OpenRA/pull/8914)]
* Added three new maps: `Cold Front`, `Barracuda` and `Mad Science`. [[#8976](https://github.com/OpenRA/OpenRA/pull/8976)]
* Added new difficulties to the Allies02 and Allies05 missions. [[#8359](https://github.com/OpenRA/OpenRA/pull/8359), [#8693](https://github.com/openra/openra/pull/8693)]
* Added the ability to detect cloaked units and enemy spies to spies. [[#8616](https://github.com/OpenRA/OpenRA/pull/8616)]
* Added DisguiseAs and DisguiseAsType functions to the Lua API. [[#8417](https://github.com/OpenRA/OpenRA/pull/8417)]
* Added weather effects to the Fort Lonestar map. [[#7872](https://github.com/openra/openra/pull/7872), [#8842](https://github.com/OpenRA/OpenRA/pull/8842), [#8865](https://github.com/OpenRA/OpenRA/pull/8865)]
* Added units spawning with veterancy upon spy infiltration of enemy production buildings. [[#8210](https://github.com/OpenRA/OpenRA/pull/8210)]
* Added score screen music. [[#8710](https://github.com/openra/openra/pull/8710)]
* Added new missions Soviet04a and 04b. [[#8545](https://github.com/openra/openra/pull/8545)]
* Changed parachuting units to be able to receive orders from the player during their descent. [[#8339](https://github.com/openra/openra/pull/8339)]
* Changed the screen position of the support power timer display slightly in observer mode. [[#8771](https://github.com/openra/openra/pull/8771)]

**Tiberian Dawn**

* Fixed not every mission playing the mission accomplished audio. [[#8528](https://github.com/OpenRA/OpenRA/pull/8528)]
* Fixed missing reinforcements have arrived announcements. [[#8528](https://github.com/OpenRA/OpenRA/pull/8528)]
* Fixed sandbags getting crushed by defenders of the base. [[#8528](https://github.com/OpenRA/OpenRA/pull/8528)]
* Fixed the initial camera placement in mission Mao Civil War (a). [[#8528](https://github.com/OpenRA/OpenRA/pull/8528)]
* Fixed `Moebius` and `Chan` missing a shadow on frame 25. [[#8914](https://github.com/OpenRA/OpenRA/pull/8914)]
* Added missing music tracks to many campaign missions. [[#8528](https://github.com/OpenRA/OpenRA/pull/8528)]
* Added score screen music. [[#8710](https://github.com/openra/openra/pull/8710)]
* Added ammo-dependent turret art for the Mobile SAM. [[#8814](https://github.com/OpenRA/OpenRA/pull/8814)]
* Changed the content installation dialog to be consistent with the other mods. [[#8585](https://github.com/openra/openra/pull/8585)]
* Removed the unit duplication crate. [[#8873](https://github.com/openra/openra/pull/8873)]

**Dune 2000**

* Added score screen music. [[#8710](https://github.com/openra/openra/pull/8710), [#8726](https://github.com/OpenRA/OpenRA/pull/8726)]
* Changed the content installation dialog to be consistent with the other mods. [[#8585](https://github.com/openra/openra/pull/8585)]
* Changed the screen position of the support power timer display slightly in observer mode. [[#8771](https://github.com/openra/openra/pull/8771)]

**Engine / Modding**

* Fixed more potential NREs discovered by Coverity. [[#8612](https://github.com/OpenRA/OpenRA/pull/8612), [#8631](https://github.com/openra/openra/pull/8631), [#8645](https://github.com/openra/openra/pull/8645)]
* Fixed maps being unable to lock players' teams. [[#8653](https://github.com/OpenRA/OpenRA/pull/8653)]
* Fixed radar minimap rendering of maps with isometric tiles. [[#8846](https://github.com/openra/openra/pull/8846), [#9126](https://github.com/OpenRA/OpenRA/pull/9126)]
* Fixed map preview rendering of maps with isometric tiles. [[#8825](https://github.com/openra/openra/pull/8825)]
* Fixed the building placement tiles being misaligned when the building is moved over sloped terrain. [[#8860](https://github.com/OpenRA/OpenRA/pull/8860)]
* Added an Infiltrate function to the Lua API. [[#8416](https://github.com/OpenRA/OpenRA/pull/8416)]
* Added a Capture function to the Lua API. [[#8614](https://github.com/OpenRA/OpenRA/pull/8614)]
* Added a new `VisibilityType` field to `HiddenUnderFog`, `HiddenUnderShroud` and `RevealsShroud` traits. [[#8527](https://github.com/OpenRA/OpenRA/pull/8527)]
* Added a new lint rule to check the validity of actor footprints regarding visibility. [[#8527](https://github.com/OpenRA/OpenRA/pull/8527)]
* Added methods for adjusting the map lighting to the Lua API. [[#7872](https://github.com/openra/openra/pull/7872), [#8684](https://github.com/OpenRA/OpenRA/pull/8684), [#8865](https://github.com/OpenRA/OpenRA/pull/8865)]
* Added a method for playing arbitrary sound files to the Lua API. [[#7872](https://github.com/openra/openra/pull/7872)]
* Added the ability for `AmbientSound` to emanate from a single actor. [[#7872](https://github.com/openra/openra/pull/7872)]
* Added `VeteranProductionIconOverlay` and `ProducibleWithLevel`. [[#8210](https://github.com/OpenRA/OpenRA/pull/8210), [#8712](https://github.com/OpenRA/OpenRA/pull/8712), [#8714](https://github.com/OpenRA/OpenRA/pull/8714)]
* Added upgrade support for `TargetableUnit`. [[#8662](https://github.com/OpenRA/OpenRA/pull/8662)]
* Added support for customizing objective descriptions. [[#8590](https://github.com/OpenRA/OpenRA/pull/8590)]
* Added support for multiple `WithDeathAnimation` traits on a single actor. [[#8742](https://github.com/OpenRA/OpenRA/pull/8742)]
* Added damage state awareness to `WithSpriteBody` and `WithHarvestAnimation`. [[#8725](https://github.com/OpenRA/OpenRA/pull/8725)]
* Added `StartSequence` to `WithIdleOverlay`. [[#8774](https://github.com/OpenRA/OpenRA/pull/8774)]
* Added support for terrain heightmaps to the shroud and map borders. [[#8781](https://github.com/openra/openra/pull/8781), [#8813](https://github.com/openra/openra/pull/8813), [#8824](https://github.com/openra/openra/pull/8824), [#8847](https://github.com/OpenRA/OpenRA/pull/8847), [#8880](https://github.com/openra/openra/pull/8880)]
* Added an alternative weapon to be used for explosions to the `Explodes` trait. [[#8765](https://github.com/openra/openra/pull/8765)]
* Added support for specifying the package/folder in the virtual file system for faction-specific voices and icons [[#8799](https://github.com/OpenRA/OpenRA/pull/8799)]
* Added support for multiple sequences on `WithBuildingExplosion`. [[#8911](https://github.com/OpenRA/OpenRA/pull/8911)]
* Added support for helicopter takeoff and landing sounds. [[#8784](https://github.com/OpenRA/OpenRA/pull/8784)]
* Changed `WRange` to `WDist`. The `WRange` type in Lua scripts will be deprecated in a future release, so update your maps now! [[#8667](https://github.com/OpenRA/OpenRA/pull/8667), [#8691](https://github.com/openra/openra/pull/8691)]
* Changed timed upgrades to accumulate instead of refreshing if they are granted from different sources. [[#8658](https://github.com/openra/openra/pull/8658)]
* Changed the colours for game status messages in the server browser to be customizable. Mods with custom UI will need to be updated as there are no default colours. [[#8683](https://github.com/openra/openra/pull/8683)]
* Improved caching in harvester-related activities. [[#8708](https://github.com/openra/openra/pull/8708)]
* Moved remaining warheads from Game to Mods.Common. [[#8635](https://github.com/OpenRA/OpenRA/pull/8635)]
* Removed `RenderUnit` and inheriting traits (`RenderHarvester`, `RenderLandingCraft`). Use `WithHarvestAnimation`, `WithDockingAnimation` and `WithLandingCraftAnimation` instead. [[#8553](https://github.com/OpenRA/OpenRA/pull/8553)]
* Removed `RenderGunboat`. Use `WithGunboatBody` instead. [[#8728](https://github.com/OpenRA/OpenRA/pull/8728)]
* Removed the `InitialActivities` property on the `FreeActor` and `Buildable` traits. [[#8674](https://github.com/openra/openra/pull/8674)]
* Removed the hard-coded default Upgrades from `GainsExperience`. Set them manually or run the rule upgrade utiltiy. [[#8698](https://github.com/OpenRA/OpenRA/pull/8698)]
* Fixed sound and delay values from `PlaceBuilding` being hard-coded. [[#8688](https://github.com/OpenRA/OpenRA/pull/8688)]
* Fixed helicopters transforming in air. [[#8953](https://github.com/OpenRA/OpenRA/pull/8953)]
* Replaced `GainsStatUpgrades`, `InvulnerabilityUpgrade` and `Invulnerable` with multiplier modifier traits. [[#8572](https://github.com/OpenRA/OpenRA/pull/8572), [#8737](https://github.com/OpenRA/OpenRA/pull/8737), [#8756](https://github.com/OpenRA/OpenRA/pull/8756)]
* Renamed fields containing `Race` and `Country` to `Faction` throughout the engine. [[#8659](https://github.com/openra/openra/pull/8659), [#8661](https://github.com/openra/openra/pull/8661), [#8718](https://github.com/OpenRA/OpenRA/pull/8718), [#8721](https://github.com/openra/openra/pull/8721), [#8851](https://github.com/openra/openra/pull/8851), [#8975](https://github.com/OpenRA/OpenRA/pull/8975)]
* Renamed `RenderEditorOnly` to `RenderSpritesEditorOnly`. [[#8725](https://github.com/OpenRA/OpenRA/pull/8725)]
* Unhardcoded `Sequence` and `ShadowPalette` of `Bullet` projectiles, added property descriptions. [[#8732](https://github.com/OpenRA/OpenRA/pull/8732)]
* Improved caching to reduce unnecessary memory allocations. [[#8729](https://github.com/OpenRA/OpenRA/pull/8729)]
* Improved file handle management. [[#8762](https://github.com/OpenRA/OpenRA/pull/8762)]

**Packaging & Utility**

* Added automated uploads to Coverity Scan to the CI builds. [[#8313](https://github.com/openra/openra/pull/8313), [#8610](https://github.com/openra/openra/pull/8610)]
* Added extra debug information to linux builds. [[#8460](https://github.com/OpenRA/OpenRA/pull/8460)]
* Added a UNIX man page. [[#8247](https://github.com/OpenRA/OpenRA/pull/8247)]
* Added utility checks for required trait properties in MiniYaml. [[#8703](https://github.com/OpenRA/OpenRA/pull/8703)]
* Unhardcoded projectile sequences and extended utility checks to cover them. [[#8685](https://github.com/OpenRA/OpenRA/pull/8685)]
* Changed the help screen to be a lot more readable. [[#8637](https://github.com/openra/openra/pull/8637)]
* Updated SDL2-CS library to latest upstream version. [[#8690](https://github.com/OpenRA/OpenRA/pull/8690)]
* Updated FreeType library to latest upstream version. [[#8983](https://github.com/OpenRA/OpenRA/pull/8983)]
* Removed dependency on Microsoft Visual C++ 2010 redistributable. [[#8983](https://github.com/OpenRA/OpenRA/pull/8983)]


Playtest 20150628
-----------------

**General Improvements**

* Fixed an edge case in the disguise logic where disguising didn't work properly. [[#8216](https://github.com/OpenRA/OpenRA/pull/8216)]
* Fixed a bug where GPS icons were drawn over frozen actors for a split second. [[#8167](https://github.com/openra/openra/pull/8167)]
* Fixed turrets not firing at fast moving targets. [[#7940](https://github.com/OpenRA/OpenRA/pull/7940)]
* Fixed an exploit where choosing another player's color crashes the game. [[#8401](https://github.com/OpenRA/OpenRA/pull/8401)]
* Fixed content installation failures on Windows while music is playing. [[#8119](https://github.com/OpenRA/OpenRA/pull/8119)]
* Fixed actors not losing their target when it moves under fog or shroud. [[#8084](https://github.com/OpenRA/OpenRA/pull/8084)]
* Fixed upgrades not being applied when the trait order is not right. [[#8586](https://github.com/OpenRA/OpenRA/pull/8586)]
* Added ability to send units to a repair pad using the wrench button. [[#8056](https://github.com/openra/openra/pull/8056)]
* Added the ability to take ingame screenshots with a configurable hotkey. [[#7930](https://github.com/OpenRA/OpenRA/pull/7930)]
* Added player and server name sanitation. [[#8137](https://github.com/OpenRA/OpenRA/pull/8137)]
* Added UI skin support to the DropDownButtonWidget separator. [[#8472](https://github.com/OpenRA/OpenRA/pull/8472)]
* Changed the battlefield news applet to open instead of blinking when there is a new entry. [[#8370](https://github.com/openra/openra/pull/8370)]
* Changed the player color validation to be more strict. [[#8380](https://github.com/openra/openra/pull/8380)]
* Removed the ability to change player name and color outside the main menu and lobby. [[#8342](https://github.com/OpenRA/OpenRA/pull/8342)]
* Improved the selection logic by adding selection classes. [[#8212](https://github.com/OpenRA/OpenRA/pull/8212)]
* Improved selection logic and selection decorations configurability. [[#8388](https://github.com/OpenRA/OpenRA/pull/8388)]

**Red Alert**

* Fixed skipped heal/repair animations from medic/mechanic. [[#8265](https://github.com/OpenRA/OpenRA/pull/8265)]
* Fixed a visual glitch in the mission "Intervention!". [[#8453](https://github.com/OpenRA/OpenRA/pull/8453)]
* Fixed infantry take cover prone sequence clashes with other sequence modifying traits. [[#8497](https://github.com/OpenRA/OpenRA/pull/8497)]
* Fixed wrong wording in mission objective descriptions. [[#8509](https://github.com/OpenRA/OpenRA/pull/8509)]
* Fixed the demo truck explosion not affecting the actor that killed the demo truck. [[#8550](https://github.com/openra/openra/pull/8550)]
* Added status message display to several missions. [[#8273](https://github.com/openra/openra/pull/8273), [#8350](https://github.com/OpenRA/OpenRA/pull/8350)]
* Added a new singleplayer mission: Soviet05. [[#8484](https://github.com/OpenRA/OpenRA/pull/8484)]
* Added a mission to the campaign: Soviet02a [[#8285](https://github.com/OpenRA/OpenRA/pull/8285)]
* Added a disguise decoration for spies. [[#8478](https://github.com/OpenRA/OpenRA/pull/8478)]
* Changed some tooltip descriptions. [[#8277](https://github.com/OpenRA/OpenRA/pull/8277)]
* Removed "Enemy detected" warnings. [[#8352](https://github.com/openra/openra/pull/8352), [#8524](https://github.com/openra/openra/pull/8524)]

**Tiberian Dawn**

* Fixed infantry not going visually prone. [[#8072](https://github.com/OpenRA/OpenRA/pull/8072)]
* Fixed infantry take cover prone sequence clashes with other sequence modifying traits. [[#8497](https://github.com/OpenRA/OpenRA/pull/8497)]
* Fixed inconsistent punctuation in mission objective descriptions. [[#8356](https://github.com/openra/openra/pull/8356)]
* Fixed  visual glitches in the maps "Chokepoint, "Haos Ridges", "The Hot Box", "Instant Karma" and "Into the River Below". [[#8453](https://github.com/OpenRA/OpenRA/pull/8453)]
* Fixed wrong wording in mission objective descriptions. [[#8509](https://github.com/OpenRA/OpenRA/pull/8509)]
* Added missions Nod06b and Nod06c. [[#8199](https://github.com/openra/openra/pull/8199), [#8250](https://github.com/openra/openra/pull/8250), [#8359](https://github.com/OpenRA/OpenRA/pull/8359)]
* Changed light tank HP to 350 from 360 and damage vs heavy to 90 from 100. [[#8303](https://github.com/OpenRA/OpenRA/pull/8303)]
* Changed bike price to 500 from 600 credits. [[#8303](https://github.com/OpenRA/OpenRA/pull/8303)]
* Changed chem warrior reload delay from 65 from 70. [[#8303](https://github.com/OpenRA/OpenRA/pull/8303)]
* Changed grenade projectile speed 140 from 119. [[#8303](https://github.com/OpenRA/OpenRA/pull/8303)]
* Changed humvee and buggy damage vs. heavy to 15 from 20. [[#8303](https://github.com/OpenRA/OpenRA/pull/8303)]
* Removed the 75% percent chance of exploding artillery. [[#8303](https://github.com/OpenRA/OpenRA/pull/8303)]

**Dune 2000**

* Fixed attack voices not playing. [[#8336](https://github.com/OpenRA/OpenRA/pull/8336)]
* Fixed grenadier sequences offset to match other infantry. [[#8072](https://github.com/OpenRA/OpenRA)]
* Fixed selecting units by type not working properly for starport units. [[#8212](https://github.com/OpenRA/OpenRA/pull/8212)]
* Fixed infantry take cover prone sequence clashes with other sequence modifying traits. [[#8497](https://github.com/OpenRA/OpenRA/pull/8497)]
* Fixed the victory condition in nod05. [[#8561](https://github.com/OpenRA/OpenRA/pull/8561)]
* Added units being transported to repair pads by Carryalls. [[#8056](https://github.com/openra/openra/pull/8056)]
* Added missions Atreides01a and Atreides01b. [[#8117](https://github.com/OpenRA/OpenRA/pull/8117), [#8292](https://github.com/openra/openra/pull/8292), [#8157](https://github.com/OpenRA/OpenRA/pull/8157)]
* Added a 4th variant for all fremen voices. [[#8336](https://github.com/OpenRA/OpenRA/pull/8336)]
* Added an attack voice for the saboteur. [[#8336](https://github.com/OpenRA/OpenRA/pull/8336)]
* Added engineer and medic/thumper prone sequences. [[#8072](https://github.com/OpenRA/OpenRA/pull/8072)]
* Added movie installation from CD. [[#8119](https://github.com/OpenRA/OpenRA/pull/8119)]
* Improved the mission browser layout. [[#8290](https://github.com/OpenRA/OpenRA/pull/8290)]
* Improved shrapnel animation. [[#8411](https://github.com/OpenRA/OpenRA/pull/8411)]
* Removed "Enemy detected" warnings. [[#8524](https://github.com/openra/openra/pull/8524)]

**Engine / Modding**

* Fixed resource leaks discovered in a Coverity scan. [[#8251](https://github.com/openra/openra/pull/8251), [#8252](https://github.com/openra/openra/pull/8252)]
* Fixed NREs discovered in a Coverity scan. [[#8253](https://github.com/OpenRA/OpenRA/pull/8253), [#8254](https://github.com/OpenRA/OpenRA/pull/8254), [#8255](https://github.com/OpenRA/OpenRA/pull/8255), [#8256](https://github.com/OpenRA/OpenRA/pull/8256), [#8257](https://github.com/OpenRA/OpenRA/pull/8257), [#8259](https://github.com/OpenRA/OpenRA/pull/8259), [#8315](https://github.com/openra/openra/pull/8315), [#8318](https://github.com/openra/openra/pull/8318), [#8319](https://github.com/openra/openra/pull/8319), [#8320](https://github.com/openra/openra/pull/8320), [#8322](https://github.com/openra/openra/pull/8322), [#8327](https://github.com/openra/openra/pull/8327), [#8328](https://github.com/openra/openra/pull/8328), [#8329](https://github.com/openra/openra/pull/8329), [#8391](https://github.com/OpenRA/OpenRA/pull/8391), [#8393](https://github.com/OpenRA/OpenRA/pull/8393), [#8394](https://github.com/OpenRA/OpenRA/pull/8394), [#8420](https://github.com/OpenRA/OpenRA/pull/8420), [#8423](https://github.com/OpenRA/OpenRA/pull/8423), [#8457](https://github.com/OpenRA/OpenRA/pull/8457), [#8470](https://github.com/OpenRA/OpenRA/pull/8470)]
* Fixed actors not properly cleaning up their state upon destruction under certain circumstances. [[#8226](https://github.com/openra/openra/pull/8226), [#8536](https://github.com/OpenRA/OpenRA/pull/8536), [#8529](https://github.com/OpenRA/OpenRA/pull/8529)]
* Fixed division by zero bugs. [[#8325](https://github.com/openra/openra/pull/8325), [#8422](https://github.com/openra/openra/pull/8422)]
* Fixed using an ill-suited variable as a lock. [[#8425](https://github.com/openra/openra/pull/8425)]
* Fixed errors in the screen bounds calculation. [[#8518](https://github.com/openra/openra/pull/8518)]
* Added HSLColor support to the Lua API. [[#8191](https://github.com/openra/openra/pull/8191), [#8273](https://github.com/openra/openra/pull/8273)]
* Added support for displaying permanent text messages to the Lua API [[#8191](https://github.com/openra/openra/pull/8191)]
* Added more player properties to the Lua API. [[#8273](https://github.com/openra/openra/pull/8273)]
* Added facing constants for the eight (inter-)cardinal directions to the Lua API. [[#8275](https://github.com/openra/openra/pull/8275)]
* Added demolishing to the Lua API. [[#8576](https://github.com/OpenRA/OpenRA/pull/8576)]
* Added beacons to the Lua API. [[#8418](https://github.com/OpenRA/OpenRA/pull/8418)]
* Added entering transports to the Lua API. [[#8418](https://github.com/OpenRA/OpenRA/pull/8418)]
* Added groundwork for allowing map bounds to change dynamically. [[#8221](https://github.com/openra/openra/pull/8221), [#8299](https://github.com/OpenRA/OpenRA/pull/8299)]
* Added upgrade support for several more traits. [[#8090](https://github.com/OpenRA/OpenRA/pull/8090)]
* Added a `WithRankDecoration` trait. [[#8300](https://github.com/OpenRA/OpenRA/pull/8300)]
* Added support for individual cameo icon palettes. [[#8464](https://github.com/OpenRA/OpenRA/pull/8464)]
* Added support for damage stages to `WithSpriteBody` and `WithTurret` traits. [[#8508](https://github.com/OpenRA/OpenRA/pull/8508)]
* Improved the shroud renderer. [[#8337](https://github.com/openra/openra/pull/8337), [#8432](https://github.com/openra/openra/pull/8432), [#8474](https://github.com/OpenRA/OpenRA/pull/8474), [#8477](https://github.com/openra/openra/pull/8477), [#8479](https://github.com/OpenRA/OpenRA/pull/8479)]
* Changed the news button in the main menu to be optional for mods. [[#8259](https://github.com/OpenRA/OpenRA/pull/8259)]
* Changed the `Cursor` definitions for the `IonCannonPower` and `NukePower` to not be pre-defined anymore. [[#8070](https://github.com/openra/openra/pull/8070)]
* Deprecated `RenderSimple`, use `RenderSprites` plus `WithSpriteBody` and `AutoSelectionSize` instead. [[#8171](https://github.com/OpenRA/OpenRA/pull/8171/)]
* Deprecated `RenderUnit`, use `RenderSprites` plus `WithFacingSpriteBody` and `AutoSelectionSize` instead. [[#8171](https://github.com/OpenRA/OpenRA/pull/8171/)]
* Deprecated `RenderUnitReload`, use `RenderSprites` plus `WithAttackAnimation` and `AutoSelectionSize` instead. [[#8171](https://github.com/OpenRA/OpenRA/pull/8171/)]
* Deprecated `RenderUnitFlying`, use `RenderSprites` plus `WithMoveAnimation` and `AutoSelectionSize` instead. [[#8171](https://github.com/OpenRA/OpenRA/pull/8171/)]

**Map Editor**

* Fixed not correctly updating the map preview cache when saving maps. [[#8519](https://github.com/openra/openra/pull/8519)]
* Fixed map cordon tiles not being visible in the ingame map editor. [[#8430](https://github.com/OpenRA/OpenRA/pull/8430)]
* Fixed inconsistent tooltip texts between actor palette and editor world. [[#8556](https://github.com/OpenRA/OpenRA/pull/8556)]
* Removed the external map editor. [[#8511](https://github.com/openra/openra/pull/8511)]

**Packaging & Utility**

* Fixed `make dependencies` not working correctly on *BSD operating systems. [[#8408](https://github.com/openra/openra/pull/8408)]
* Fixed missing ships when importing legacy RA maps. [[#8426](https://github.com/OpenRA/OpenRA/pull/8426)]
* Fixed tracked `*.exe.config` files being removed by `make clean` on Windows. [[#8475](https://github.com/openra/openra/pull/8475)]
* Added detection of missing and duplicate spawn points to `make test`. [[#8154](https://github.com/openra/openra/pull/8154)]
* Added a lint check for invalid `DeathAnimations`. [[#8286](https://github.com/OpenRA/OpenRA/pull/8286)]
* Added a lint check for invalid `Owner` entries in actor references. [[#8308](https://github.com/openra/openra/pull/8308)]
* Added a lint check for Neutral players having allies or enemies defined. [[#8309](https://github.com/OpenRA/OpenRA/pull/8309)]
* Added a lint check for missing voice definitions. [[#8412](https://github.com/openra/openra/pull/8412)]
* Added a lint check for missing sequence definitions. [[#7709](https://github.com/openra/openra/pull/7709)]
* Added a lint check for unused and not grantable upgrades. [[#8321](https://github.com/openra/openra/pull/8321)]
* Added namespace information to the trait documentation. [[#8433](https://github.com/openra/openra/pull/8433)]
* Added a non-default release profile to the solution, and added a way to disable debug builds using the Makefile. [[#8282](https://github.com/openra/openra/pull/8282)]
* Added checks for OpenRA.Utility.exe in the Windows make script to prevent errors when the utility isn't compiled. [[#8415](https://github.com/OpenRA/OpenRA/pull/8415)]
* Added a FreeBSD rc.d script for running dedicated servers. [[#8424](https://github.com/OpenRA/OpenRA/pull/8424)]
* Improved shell scripts and Makefile to be more POSIX compliant and compatible with non-Linux UNIX systems in general. [[#8405](https://github.com/openra/openra/pull/8405), [#8428](https://github.com/openra/openra/pull/8428), [#8431](https://github.com/openra/openra/pull/8431)]

**Dedicated Server**

* Added server messages output to the command-line console. [[#7851](https://github.com/OpenRA/OpenRA/pull/7851)]
* Parametrized the example dedicated server launch script for Unix systems. [[#8413](https://github.com/OpenRA/OpenRA/pull/8413)]
* Fixed `AllowPortForward` being enabled by default in the dedicated server launch script. [[#8413](https://github.com/OpenRA/OpenRA/pull/8413)]
* Fixed `AdvertiseOnline` being disabled by default in the dedicated server launch script. [[#8413](https://github.com/OpenRA/OpenRA/pull/8413)]