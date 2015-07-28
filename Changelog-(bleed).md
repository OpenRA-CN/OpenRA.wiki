This is the changelog for the development branch. The changelog for the latest stable release is [here](Changelog). Archived changelogs from previous releases can be found on the [historical changelogs](Historical-Changelogs) page

Next release
------------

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
* Added a keyboard shortcut that toggles displaying the UI. [[#8582](https://github.com/openra/openra/pull/8582)]
* Added a log message to a client's server.log file when that client gets kicked due to broken maps. [[#8629](https://github.com/openra/openra/pull/8629)]
* Added a lobby notification to players when a map with custom rules is chosen. [[#8652](https://github.com/OpenRA/OpenRA/pull/8652)]
* Added an option to disable target lines. [[#8752](https://github.com/OpenRA/OpenRA/pull/8752)]
* Added back replay support for single-player missions. [[#8783](https://github.com/OpenRA/OpenRA/pull/8783)]
* Added a fallback for the "Jump to base" hotkey if the construction yard is destroyed. [[#8777](https://github.com/OpenRA/OpenRA/pull/8777)]
* Improved hotkey resolution performance. [[#8624](https://github.com/OpenRA/OpenRA/pull/8624)]
* Improved ingame performance. [[#8625](https://github.com/OpenRA/OpenRA/pull/8625), [#8649](https://github.com/OpenRA/OpenRA/pull/8649), [#8672](https://github.com/openra/openra/pull/8672), [#8622]
(https://github.com/openra/openra/pull/8622)]
* Improved harvester logic. [[#8622](https://github.com/openra/openra/pull/8622)]
* Improved handling of pressing the ESC key in text fields. [[#8680](https://github.com/openra/openra/pull/8680)]
* Changed the way music playback works. Map- or mod-defined music now always takes precedence over the user's choice and plays per map. The Map Music setting is gone. Use the volume slider to disable music instead. [[#8562](https://github.com/openra/openra/pull/8562)]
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
* Added new difficulties to the Allies02 and Allies05 missions. [[#8359](https://github.com/OpenRA/OpenRA/pull/8359), [#8693](https://github.com/openra/openra/pull/8693)]
* Added the ability to detect cloaked units and enemy spies to spies. [[#8616](https://github.com/OpenRA/OpenRA/pull/8616)]
* Added DisguiseAs and DisguiseAsType functions to the Lua API. [[#8417](https://github.com/OpenRA/OpenRA/pull/8417)]
* Added weather effects to the Fort Lonestar map. [[#7872](https://github.com/openra/openra/pull/7872)]
* Added units spawning with veterancy upon spy infiltration of enemy production buildings. [[#8210](https://github.com/OpenRA/OpenRA/pull/8210)]
* Added score screen music. [[#8710](https://github.com/openra/openra/pull/8710)]
* Changed parachuting units to be able to receive orders from the player during their descent. [[#8339](https://github.com/openra/openra/pull/8339)]
* Changed the screen position of the support power timer display slightly in observer mode. [[#8771](https://github.com/openra/openra/pull/8771)]

**Tiberian Dawn**

* Fixed not every mission playing the mission accomplished audio. [[#8528](https://github.com/OpenRA/OpenRA/pull/8528)]
* Fixed missing reinforcements have arrived announcements. [[#8528](https://github.com/OpenRA/OpenRA/pull/8528)]
* Fixed sandbags getting crushed by defenders of the base. [[#8528](https://github.com/OpenRA/OpenRA/pull/8528)]
* Fixed the initial camera placement in mission Mao Civil War (a). [[#8528](https://github.com/OpenRA/OpenRA/pull/8528)]
* Added missing music tracks to many campaign missions. [[#8528](https://github.com/OpenRA/OpenRA/pull/8528)]
* Added score screen music. [[#8710](https://github.com/openra/openra/pull/8710)]
* Changed the content installation dialog to be consistent with the other mods. [[#8585](https://github.com/openra/openra/pull/8585)]

**Dune 2000**

* Added score screen music. [[#8710](https://github.com/openra/openra/pull/8710), [#8726](https://github.com/OpenRA/OpenRA/pull/8726)]
* Changed the content installation dialog to be consistent with the other mods. [[#8585](https://github.com/openra/openra/pull/8585)]
* Changed the screen position of the support power timer display slightly in observer mode. [[#8771](https://github.com/openra/openra/pull/8771)]

**Engine / Modding**

* Fixed more potential NREs discovered by Coverity. [[#8612](https://github.com/OpenRA/OpenRA/pull/8612), [#8631](https://github.com/openra/openra/pull/8631), [#8645](https://github.com/openra/openra/pull/8645)]
* Fixed maps being unable to lock players' teams. [[#8653](https://github.com/OpenRA/OpenRA/pull/8653)]
* Added an Infiltrate function to the Lua API. [[#8416](https://github.com/OpenRA/OpenRA/pull/8416)]
* Added a Capture function to the Lua API. [[#8614](https://github.com/OpenRA/OpenRA/pull/8614)]
* Added a new `VisibilityType` field to `HiddenUnderFog`, `HiddenUnderShroud` and `RevealsShroud` traits. [[#8527](https://github.com/OpenRA/OpenRA/pull/8527)]
* Added a new lint rule to check the validity of actor footprints regarding visibility. [[#8527](https://github.com/OpenRA/OpenRA/pull/8527)]
* Added a method for flashing the screen to the Lua API. [[#7872](https://github.com/openra/openra/pull/7872)]
* Added a method for playing arbitrary sound files to the Lua API. [[#7872](https://github.com/openra/openra/pull/7872)]
* Added a method for adjusting `GlobalPaletteEffect` to the Lua API. [[#8684](https://github.com/OpenRA/OpenRA/pull/8684)]
* Added the ability for `AmbientSound` to emanate from a single actor. [[#7872](https://github.com/openra/openra/pull/7872)]
* Added `VeteranProductionIconOverlay` and `ProducibleWithLevel`. [[#8210](https://github.com/OpenRA/OpenRA/pull/8210), [#8712](https://github.com/OpenRA/OpenRA/pull/8712), [#8714](https://github.com/OpenRA/OpenRA/pull/8714)]
* Added upgrade support for `TargetableUnit`. [[#8662](https://github.com/OpenRA/OpenRA/pull/8662)]
* Added support for customizing objective descriptions. [[#8590](https://github.com/OpenRA/OpenRA/pull/8590)]
* Added support for multiple `WithDeathAnimation` traits on a single actor. [[#8742](https://github.com/OpenRA/OpenRA/pull/8742)]
* Added damage state awareness to `WithSpriteBody` and `WithHarvestAnimation`. [[#8725](https://github.com/OpenRA/OpenRA/pull/8725)]
* Added `StartSequence` to `WithIdleOverlay`. [[#8774](https://github.com/OpenRA/OpenRA/pull/8774)]
* Added heightmap awareness to the shroud. [[#8781](https://github.com/openra/openra/pull/8781)]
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
* Replaced `GainsStatUpgrades`, `InvulnerabilityUpgrade` and `Invulnerable` with multiplier modifier traits. [[#8572](https://github.com/OpenRA/OpenRA/pull/8572), [#8737](https://github.com/OpenRA/OpenRA/pull/8737), [#8756](https://github.com/OpenRA/OpenRA/pull/8756)]
* Renamed the `Race` and `LockRace` fields in `PlayerReference`s to `Faction` and `LockFaction`, respectively. [[#8659](https://github.com/openra/openra/pull/8659)]
* Renamed `Country` to `Faction`, and its `Race` field to `InternalName`. [[#8661](https://github.com/openra/openra/pull/8661)]
* Renamed `Country` and `Race` references to `Faction`. Upgrade rules will not touch the chrome yaml files, so those will have to be updated manually. [[#8718](https://github.com/OpenRA/OpenRA/pull/8718), [#8721](https://github.com/openra/openra/pull/8721)]
* Renamed `RenderEditorOnly` to `RenderSpritesEditorOnly`. [[#8725](https://github.com/OpenRA/OpenRA/pull/8725)]
* Unhardcoded `Sequence` and `ShadowPalette` of `Bullet` projectiles, added property descriptions. [[#8732](https://github.com/OpenRA/OpenRA/pull/8732)]
* Improved caching to reduce unnecessary memory allocations. [[#8729](https://github.com/OpenRA/OpenRA/pull/8729)]
* Improved file handle management. [[#8762][https://github.com/OpenRA/OpenRA/pull/8762]

**Packaging & Utility**

* Added automated uploads to Coverity Scan to the CI builds. [[#8313](https://github.com/openra/openra/pull/8313), [#8610](https://github.com/openra/openra/pull/8610)]
* Added extra debug information to linux builds. [[#8460](https://github.com/OpenRA/OpenRA/pull/8460)]
* Added utility checks for required trait properties in MiniYaml. [[#8703](https://github.com/OpenRA/OpenRA/pull/8703)]
* Unhardcoded projectile sequences and extended utility checks to cover them. [[#8685](https://github.com/OpenRA/OpenRA/pull/8685)]
* Changed the help screen to be a lot more readable. [[#8637](https://github.com/openra/openra/pull/8637)]
* Updated SDL2-CS library to latest upstream version. [[#8690](https://github.com/OpenRA/OpenRA/pull/8690)]