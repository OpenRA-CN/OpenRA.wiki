This is the **changelog for the development branch**, not the [changelog for the current stable release](https://github.com/OpenRA/OpenRA/wiki/Changelog). Archived changelogs from previous releases can be found on the [historical changelogs](https://github.com/OpenRA/OpenRA/wiki/Historical-Changelogs) page.

**Next Release**
-------------------------

**General Improvements**
-------
* Fixed target lines still being visible after an owner change. [[#15742](https://github.com/OpenRA/OpenRA/pull/15742)]
* Fixed that aircraft pause rearming when given a stop order. [[#15363](https://github.com/OpenRA/OpenRA/pull/15363)]
* Fixed potential crash related to planes returning to base. [[#15681](https://github.com/OpenRA/OpenRA/pull/15681)]
* Fixed that infantry animation sometimes got stuck after shooting. [[#15701](https://github.com/OpenRA/OpenRA/pull/15701)]
* Fixed several problems with capturing/salvaging/hijacking units and husks. [[#15661](https://github.com/OpenRA/OpenRA/pull/15661), [#15696](https://github.com/OpenRA/OpenRA/pull/15696), [#15737](https://github.com/OpenRA/OpenRA/pull/15737)]
* Fixed a game crash when adding a unit in the map editor with a removed owner selected. [[#15628](https://github.com/OpenRA/OpenRA/pull/15628)]
* Improved content download display for servers that do not report the total file size. [[#15588](https://github.com/OpenRA/OpenRA/pull/15588), [#15611](https://github.com/OpenRA/OpenRA/pull/15611), [#15614](https://github.com/OpenRA/OpenRA/pull/15614)]
* Added support for queuing deploy orders from the command bar. [[#15596](https://github.com/OpenRA/OpenRA/pull/15596)]
* Added support for inserting units into the build queue right after the currently produced unit. [[#15764](https://github.com/OpenRA/OpenRA/pull/15764)]
* Changed "Cancel" buttons in map chooser and replay browser to "Back". [[#15410](https://github.com/OpenRA/OpenRA/pull/15410)]
* Changed target lines to show for allies and observers. [[#15782](https://github.com/OpenRA/OpenRA/pull/15782)]
* Improved performance. [[#15413](https://github.com/OpenRA/OpenRA/pull/15413), [#15464](https://github.com/OpenRA/OpenRA/pull/15464), [#15479](https://github.com/OpenRA/OpenRA/pull/15479), [#15787](https://github.com/OpenRA/OpenRA/pull/15787), [#15629](https://github.com/OpenRA/OpenRA/pull/15629), [#15503](https://github.com/OpenRA/OpenRA/pull/15503), [#15671](https://github.com/OpenRA/OpenRA/pull/15671)]

**Red Alert**
-------
* Fixed waypoints and removed unused actors outside map bounds from several missions. [[#15584](https://github.com/OpenRA/OpenRA/pull/15584)]
* Fixed Helipad reload animation speed. [[#15725](https://github.com/OpenRA/OpenRA/pull/15725)]
* Added the missions Allies07, Allies08a and 'Volkov & Chitzkoi'. [[#15542](https://github.com/OpenRA/OpenRA/pull/15542), [#15582](https://github.com/OpenRA/OpenRA/pull/15582), [#15693](https://github.com/OpenRA/OpenRA/pull/15693), [#15549](https://github.com/OpenRA/OpenRA/pull/15549), [#15694](https://github.com/OpenRA/OpenRA/pull/15694)]
* Polished the Evacuation mission. [[#15673](https://github.com/OpenRA/OpenRA/pull/15673)]
* Moved the `Moneycrate` override from individual missions to `campaign-rules.yaml`. [[#15730](https://github.com/OpenRA/OpenRA/pull/15730)]
* Removed a redundant yaml line. [[#15429](https://github.com/OpenRA/OpenRA/pull/15429)]
* Improved faction colors used for GPS indicators. [[#15659](https://github.com/OpenRA/OpenRA/pull/15659)]
* Improved the AI unit composition and avoid low power situations better. [[#15607](https://github.com/OpenRA/OpenRA/pull/15607)]
* Restored original $2000 money-crate value on allies-03 missions. [[#15666](https://github.com/OpenRA/OpenRA/pull/15666)]
* Changed balance:
  * Engineers are consumed after a delay by default. [[#15661](https://github.com/OpenRA/OpenRA/pull/15661), [#15058](https://github.com/OpenRA/OpenRA/pull/15058)]

**Tiberian Dawn**
-------
* Fixed the menu/exit fade effect for paused replays. [[#15597](https://github.com/OpenRA/OpenRA/pull/15597)]
* Fixed waypoints amd removed unused actors outside map bounds from several missions. [[#15584](https://github.com/OpenRA/OpenRA/pull/15584)]

**Dune 2000**
-------
* Fixed a rare game freeze. [[#14838](https://github.com/OpenRA/OpenRA/pull/14838)]
* Made concrete destructible. [[#15610](https://github.com/OpenRA/OpenRA/pull/15610), [#15784](https://github.com/OpenRA/OpenRA/pull/15784)]

**Engine/Modding**
-------
* Fixed compilation on the Raspberry Pi and other ARM-based systems. [[#15755](https://github.com/OpenRA/OpenRA/pull/15755)]
* Fixed glitch when a sequence with Start frame higher than 0 is played backwards. [[#15451](https://github.com/OpenRA/OpenRA/pull/15451)]
* Fixed crash on setting a terrain speed to 0 on `Locomotor.TerrainSpeeds` and updated description. [[#15709](https://github.com/OpenRA/OpenRA/pull/15709)]
* Fixed crash when `RallyPoint` doesn't define a Palette (even though it's unused when Image is disabled). [[#15530](https://github.com/OpenRA/OpenRA/pull/15530)]
* Fixed aircraft landing issue on elevated terrain. [[#15459](https://github.com/OpenRA/OpenRA/pull/15459)]
* Fixed a crash when multipile `INotifyBlockingMove` interfaces were used with the `EjectOnDeath` property of `Cargo`. [[#15510](https://github.com/OpenRA/OpenRA/pull/15510)]
* Fixed `LeavesTrails` being disabled when no `TerrainTypes` are defined. [[#15601](https://github.com/OpenRA/OpenRA/pull/15601)]
* Fixed game crashes when no maps are available to load. [[#15565](https://github.com/OpenRA/OpenRA/pull/15565)]
* Fixed `CustomTerrainDebugOverlay` not being rendered in isometric mods. [[#15626](https://github.com/OpenRA/OpenRA/pull/15626)]
* Fixed custom looping animations in `WithSpriteBody` not being played in sync with other animation traits. [[#15600](https://github.com/OpenRA/OpenRA/pull/15600)]
* Fixed `CrateSpawner` sometimes spawning one crate too much if Maximum equalled Minimum. [[#15587](https://github.com/OpenRA/OpenRA/pull/15587)]
* Fixed several traits having hardcoded dependencies on the `Valued` trait. [[#15367](https://github.com/OpenRA/OpenRA/pull/15367)]
* Fixed `GrantConditionOnDeploy` not waiting for turrets to align before undeploying. [[#15485](https://github.com/OpenRA/OpenRA/pull/15485)]
* Fixed `*CrateAction` traits' `Notification` field playing sounds instead of notifications. [[#15699](https://github.com/OpenRA/OpenRA/pull/15699), [#15747](https://github.com/OpenRA/OpenRA/pull/15747)]
* Fixed a crash when mods/maps use invalid SubCell references. [[#15770](https://github.com/OpenRA/OpenRA/pull/15770)]
* Fixed the condition of `WithMakeAnimation` not being revoked at the end of the tick. [[#15748](https://github.com/OpenRA/OpenRA/pull/15748)]
* Fixed not all traits respecting multiple instances of `Production`. [[#14795](https://github.com/OpenRA/OpenRA/pull/14795)]
* Fixed a linter crash when `Inherits` has child nodes. [[#15763](https://github.com/OpenRA/OpenRA/pull/15763)]
* Fixed VGA palettes not making use of the full color range. [[#15745](https://github.com/OpenRA/OpenRA/pull/15745)]
* Added support for linking `Armor` traits to specific `HitShape`s, refactored damage warheads. [[#14991](https://github.com/OpenRA/OpenRA/pull/14991)]
* Added support for PNG sprite sheets and `PaletteFromPng`. [[#15336](https://github.com/OpenRA/OpenRA/pull/15336)]
* Added `player.GetActorsByTypes` lua function. [[#15446](https://github.com/OpenRA/OpenRA/pull/15446)]
* Added `BaseActorOffset` to `MPSpawnUnits`. [[#15753](https://github.com/OpenRA/OpenRA/pull/15753)]
* Added support for custom palette on `WithSpriteTurret`. [[#15525](https://github.com/OpenRA/OpenRA/pull/15525)]
* Added support for horizontally aligning SupportPowersWidget. [[#15471](https://github.com/OpenRA/OpenRA/pull/15471)]
* Added a description for `Buildable.BuildPaletteOrder`. [[#15599](https://github.com/OpenRA/OpenRA/pull/15599)]
* Added plumbing for performing custom activity code on actor disposal. [[#15622](https://github.com/OpenRA/OpenRA/pull/15622)]
* Added a lint test for audio notifications. [[#15646](https://github.com/OpenRA/OpenRA/pull/15646)]
* Added dynamic `LaunchEffect` facing support to `LaserZap`. [[#15173](https://github.com/OpenRA/OpenRA/pull/15173)]
* Added `GrantConditionOnProduction` trait. [[#15303](https://github.com/OpenRA/OpenRA/pull/15303)]
* Added `TargetTypes` to `AttackSuicides`. [[#15660](https://github.com/OpenRA/OpenRA/pull/15660)]
* Added `ParallelProductionQueue`s. [[#15018](https://github.com/OpenRA/OpenRA/pull/15018)]
* Added a specific lua error for using `Actor.Create()` with no or invalid owner. [[#15679](https://github.com/OpenRA/OpenRA/pull/15679)]
* Added condition support to `Exit`. [[#15058](https://github.com/OpenRA/OpenRA/pull/15058)]
* Added condition support to `CreateAction`s [[#15723](https://github.com/OpenRA/OpenRA/pull/15723)]
* Added a `PlayToOwner` property to `AnnounceOnBuildInfo`. [[#15523](https://github.com/OpenRA/OpenRA/pull/15523)]
* Added support for parsing custom metadata from sprite files. [[#15668](https://github.com/OpenRA/OpenRA/pull/15668)]
* Added support for displaying different actor types in the color picker for each faction. [[#15735](https://github.com/OpenRA/OpenRA/pull/15735)]
* Added a dedicated `Rearmable` trait to manage unit rearming behaviour. [[#14357](https://github.com/OpenRA/OpenRA/pull/14357)]
* Added a `TurnToDock` property to `Aircraft`. [[#15724](https://github.com/OpenRA/OpenRA/pull/15724)]
* Added `IBotModule` plumbing and converted `HarvesterManager`. [[#15750](https://github.com/OpenRA/OpenRA/pull/15750), [#15791](https://github.com/OpenRA/OpenRA/pull/15791), [#15802](https://github.com/OpenRA/OpenRA/pull/15802)]
* Changed `Health` look-ups to use `IHealth`. [[#15378](https://github.com/OpenRA/OpenRA/pull/15378), [#15757](https://github.com/OpenRA/OpenRA/pull/15757)]
* Changed `Aircraft` `Takeoff-/LandingSounds` to support random sounds and work on non-VTOL aircraft. [[#15624](https://github.com/OpenRA/OpenRA/pull/15624)]
* Changed placement preview overlay to accept `build-valid` without tileset suffix. [[#15452](https://github.com/OpenRA/OpenRA/pull/15452)]
* Changed hardcoded notification sounds to be configurable and optional. [[#15357](https://github.com/OpenRA/OpenRA/pull/15357)]
* Changed UI sounds `ClickSound`, `ClickDisabledSound` and `ChatLine` to be configurable and optional. [[#15390](https://github.com/OpenRA/OpenRA/pull/15390)]
* Changed `Armaments` to call `PreparingAttack` before calculating `Muzzle`. [[#15656](https://github.com/OpenRA/OpenRA/pull/15656)]
* Changed `LowPowerSlowdown` to a more general modifier. [[#14664](https://github.com/OpenRA/OpenRA/pull/14664)]
* Changed `Cloak` to reset the cloak timeout when disabled. A new Paused status is introduced to maintain the previous behaviour. [[#15711](https://github.com/OpenRA/OpenRA/pull/15711)]
* Generalized variable and method names in aircraft activities. [[#15475](https://github.com/OpenRA/OpenRA/pull/15475)]
* Moved `TerrainRenderer` to a mod-defined trait. [[#15669](https://github.com/OpenRA/OpenRA/pull/15669)]
* Renamed `EditorTilesetFilter` to `MapEditorData`. [[#15630](https://github.com/OpenRA/OpenRA/pull/15630)]
* Replaced legacy locking code by conditions for Gates. [[#15676](https://github.com/OpenRA/OpenRA/pull/15676)]
* Refactored cursors.yaml to use palettes from rules. [[#15652](https://github.com/OpenRA/OpenRA/pull/15652)]
* Removed `INotifyBuildComplete`. [[#15682](https://github.com/OpenRA/OpenRA/pull/15682), [#15743](https://github.com/OpenRA/OpenRA/pull/15743)]
* Merged `WithRearmAnimation` and `WithRepairAnimation` into `WithResupplyAnimation`. [[#15543](https://github.com/OpenRA/OpenRA/pull/15543)]
* Merged `AttackPlane` and `AttackHeli` into `AttackAircraft`. [[#15781](https://github.com/OpenRA/OpenRA/pull/15781)]
* Disabled sync reports for replays and single-player games. [[#15593](https://github.com/OpenRA/OpenRA/pull/15593)]
