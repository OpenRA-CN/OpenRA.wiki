This page collates the changelogs from earlier releases.  See [[Changelog]] for the latest (pre-)release and [[Changelog (bleed)]] for development version changes.

# Release 20190314
-----------------

## General Improvements
* Added Ctrl modifier to queue units at the front of the production queue instead of the end. [[#15764](https://github.com/OpenRA/OpenRA/pull/15764)]
* Added support for asset installation from special-case mountpoints on Linux. [[15883](https://github.com/OpenRA/OpenRA/pull/15883)]
* Added target-line display for allied units and for spectators. [[#15782](https://github.com/OpenRA/OpenRA/pull/15782)]
* Added an Army Value graph and column to the spectator UI. [[#15767](https://github.com/OpenRA/OpenRA/pull/15767), [#15957](https://github.com/OpenRA/OpenRA/pull/15957)]
* Added a Developer section to the advanced game options. [[#15942](https://github.com/OpenRA/OpenRA/pull/15942)]
* Added support for the AI to rebuild lost harvesters. [[#15991](https://github.com/OpenRA/OpenRA/pull/15991)]
* Added new targeting logic that respects the Fog of War. [[#15866](https://github.com/OpenRA/OpenRA/pull/15866), [#15979](https://github.com/OpenRA/OpenRA/pull/15979), [#16051](https://github.com/OpenRA/OpenRA/pull/16051), [#16067](https://github.com/OpenRA/OpenRA/pull/16067), [#16093](https://github.com/OpenRA/OpenRA/pull/16093), [#16101](https://github.com/OpenRA/OpenRA/pull/16101), [#16109](https://github.com/OpenRA/OpenRA/pull/16109), [#16110](https://github.com/OpenRA/OpenRA/pull/16110), [#16119](https://github.com/OpenRA/OpenRA/pull/16119), [#16135](https://github.com/OpenRA/OpenRA/pull/16135), [#16150](https://github.com/OpenRA/OpenRA/pull/16150), [#16152](https://github.com/OpenRA/OpenRA/pull/16152), [#16168](https://github.com/OpenRA/OpenRA/pull/16168), [#16182](https://github.com/OpenRA/OpenRA/pull/16182), [#16194](https://github.com/OpenRA/OpenRA/pull/16194), [#16219](https://github.com/OpenRA/OpenRA/pull/16219), [#16252](https://github.com/OpenRA/OpenRA/pull/16252), [#16271](https://github.com/OpenRA/OpenRA/pull/16271)]
* Added ability of turreted units to acquire and attack targets while moving. [[#16112](https://github.com/OpenRA/OpenRA/pull/16112)]
* Fixed download progress display for servers that do not report the total file size. [[#15588](https://github.com/OpenRA/OpenRA/pull/15588), [#15611](https://github.com/OpenRA/OpenRA/pull/15611), [#15614](https://github.com/OpenRA/OpenRA/pull/15614)]
* Fixed deploy orders not being queuable from the command bar. [[#15596](https://github.com/OpenRA/OpenRA/pull/15596)]
* Fixed incorrect production tooltip background sizes. [[#15890](https://github.com/OpenRA/OpenRA/pull/15890)]
* Fixed volume slider sensitivity (now uses logarithmic scaling). [[#14875](https://github.com/OpenRA/OpenRA/pull/14875)]
* Fixed player score not updating while game info screen is visible. [[#15915](https://github.com/OpenRA/OpenRA/pull/15915)]
* Fixed target lines showing the wrong location for newly-captured units. [[#15742](https://github.com/OpenRA/OpenRA/pull/15742)]
* Fixed a typo in lobby tooltip for the Crates checkbox. [[#15953](https://github.com/OpenRA/OpenRA/pull/15953)]
* Fixed infantry animations sometimes remaining in the last shooting frame instead of changing to stand. [[#15701](https://github.com/OpenRA/OpenRA/pull/15701)]
* Fixed "game is full" error when joining a server with spectators disabled. [[#15927](https://github.com/OpenRA/OpenRA/pull/15927)]
* Fixed AI and factions being partially truncated in their selection lists. [[#15678](https://github.com/OpenRA/OpenRA/pull/15678)]
* Fixed trees disappearing completely when destroyed below the Fog of War. [[#15579](https://github.com/OpenRA/OpenRA/issues/15579)]
* Fixed incorrect "exploit detected" warnings that occasionally occurred after capturing an enemy unit. [[#16081](https://github.com/OpenRA/OpenRA/pull/16081)]
* Fixed actors captured by enemy players remaining in the active selection. [[#16084](https://github.com/OpenRA/OpenRA/pull/16084)]
* Fixed husks being visible below Fog of War. [[#16011](https://github.com/OpenRA/OpenRA/pull/16011)]
* Fixed aircraft circling endlessly when target is too close. [[#16054](https://github.com/OpenRA/OpenRA/pull/16054)]
* Fixed "ready" clients who are made a spectator by the server admin not being able to move back to a player slot. [[#16043](https://github.com/OpenRA/OpenRA/pull/16043)]
* Changed "Cancel" buttons in map chooser and replay browser to "Back". [[#15410](https://github.com/OpenRA/OpenRA/pull/15410)]
* Changed the `Return Fire` stance so that attacked units will no longer follow their attackers. [[#15567](https://github.com/OpenRA/OpenRA/pull/15567)]
* Changed replay percent completion tooltip to show the game progress than the replay progress. [[#15704](https://github.com/OpenRA/OpenRA/pull/15704), [#15999](https://github.com/OpenRA/OpenRA/pull/15999)]
* Changed the lobby teamchat selector match the in-game selector. [[#15595](https://github.com/OpenRA/OpenRA/pull/15595)]
* Changed "Building"/"Training" notifications to reduce audio overlapping when ordered in quick succession. [[#15360](https://github.com/OpenRA/OpenRA/pull/15360), [#16083](https://github.com/OpenRA/OpenRA/pull/16083), [#16220](https://github.com/OpenRA/OpenRA/pull/16220)]
* Improved performance. [[#15413](https://github.com/OpenRA/OpenRA/pull/15413), [#15464](https://github.com/OpenRA/OpenRA/pull/15464), [#15479](https://github.com/OpenRA/OpenRA/pull/15479), [#15593](https://github.com/OpenRA/OpenRA/pull/15593), [#15787](https://github.com/OpenRA/OpenRA/pull/15787), [#15629](https://github.com/OpenRA/OpenRA/pull/15629), [#15503](https://github.com/OpenRA/OpenRA/pull/15503), [#15671](https://github.com/OpenRA/OpenRA/pull/15671), [#15859](https://github.com/OpenRA/OpenRA/pull/15859), [#15974](https://github.com/OpenRA/OpenRA/pull/15974), [#16072](https://github.com/OpenRA/OpenRA/pull/16072)]

## Map Editor
* Added an actor property editor. [[#15551](https://github.com/OpenRA/OpenRA/pull/15551), [#15881](https://github.com/OpenRA/OpenRA/pull/15881), [#16221](https://github.com/OpenRA/OpenRA/pull/16221)]
* Added multi-category filtering to the tile selector. [[#15976](https://github.com/OpenRA/OpenRA/pull/15976)]
* Added multi-category filtering to Copy/Paste. [[#15989](https://github.com/OpenRA/OpenRA/pull/15989)]
* Added a hotkey for the Copy/Paste tool. [[#16008](https://github.com/OpenRA/OpenRA/pull/16008)]
* Fixed a crash when adding a unit while an invalid owner is selected. [[#15628](https://github.com/OpenRA/OpenRA/pull/15628)]
* Removed actors incompatible with direct placement on maps. [[#15987](https://github.com/OpenRA/OpenRA/pull/15987)]
* Changed trees and other decoration actors to automatically use the Neutral owner. [[#15461](https://github.com/OpenRA/OpenRA/pull/15461), [#15861](https://github.com/OpenRA/OpenRA/pull/15861)]

## Red Alert
* Added the missing Mechanic repair voice clips. [[#16299](https://github.com/OpenRA/OpenRA/pull/16299)]
* Added an audio notification ("Unit lost") when a player's unit gets stolen. [[#16268](https://github.com/OpenRA/OpenRA/pull/16268)]
* Fixed repair cursor not working on aircraft. [[#15543](https://github.com/OpenRA/OpenRA/pull/15543), [#15822](https://github.com/OpenRA/OpenRA/pull/15822)]
* Fixed Mad Tank detonate order not being queueable. [[#15893](https://github.com/OpenRA/OpenRA/pull/15893)]
* Fixed Helipad reload animation speed. [[#15725](https://github.com/OpenRA/OpenRA/pull/15725)]
* Fixed Refinery not using damaged art when below 50% health. [[#15821](https://github.com/OpenRA/OpenRA/pull/15821)]
* Fixed aircraft reloading stopping on the airfield when given a stop order. [[#15363](https://github.com/OpenRA/OpenRA/pull/15363)]
* Fixed paradrop/parabomb beacons disappearing if one of the planes is shot down before reaching the target. [[#15835](https://github.com/OpenRA/OpenRA/pull/15835)]
* Fixed a rare crash when calculating the bounties of passengers in a killed transport. [[#16175](https://github.com/OpenRA/OpenRA/pull/16175)]
* Fixed stolen vehicles displaying wrong stance. [[#16156](https://github.com/OpenRA/OpenRA/pull/16156)]
* Fixed camera remaining on the map if paratrooper/parabomb aircraft is destroyed. [[#16155](https://github.com/OpenRA/OpenRA/pull/16155), [#16304](https://github.com/OpenRA/OpenRA/pull/16304)]
* Fixed an issue that could cause gps symbols to remaining on the map after a unit is destroyed. [[#16222](https://github.com/OpenRA/OpenRA/pull/16222)]
* Fixed uneven volumes of music tracks. [[#16161](https://github.com/OpenRA/OpenRA/pull/16161)]
* Fixed helicopters ignoring orders after reloading at the helipad. [[#16170](https://github.com/OpenRA/OpenRA/pull/16170)]
* Improved faction colors used for GPS indicators and the Hind. [[#15659](https://github.com/OpenRA/OpenRA/pull/15659), [#15836](https://github.com/OpenRA/OpenRA/pull/15836)]
* Improved the AI unit composition and avoid low power situations better. [[#15607](https://github.com/OpenRA/OpenRA/pull/15607)]
* Reduced volume of cash tick sounds. [[#16034](https://github.com/OpenRA/OpenRA/pull/16034)]
* Campaign/Mission/Map Changes:
  * Fixed a scripting error in Infiltration. [[#16022](https://github.com/OpenRA/OpenRA/pull/16022)]
  * Fixed issues with Monster Tank Madness mission. [[#16128](https://github.com/OpenRA/OpenRA/pull/16128), [#16162](https://github.com/OpenRA/OpenRA/pull/16162)]
  * Fixed several other minor mission issues. [[#16079](https://github.com/OpenRA/OpenRA/pull/16079), [#15584](https://github.com/OpenRA/OpenRA/pull/15584), [#15673](https://github.com/OpenRA/OpenRA/pull/15673)]
  * Fixed a scripting error in Soviet 05. [[#16238](https://github.com/OpenRA/OpenRA/pull/16238)]
  * Fixed errors in the dropzone maps. [[#16247](https://github.com/OpenRA/OpenRA/pull/16247)]
  * Fixed ore mine placement on 'Pitfall'. [[#16211](https://github.com/OpenRA/OpenRA/pull/16211)]
  * Added Allies 07: Sunken Treasure. [[#15542](https://github.com/OpenRA/OpenRA/pull/15542)]
  * Added Allies08 (a and b): Protect the Chronosphere. [[#15582](https://github.com/OpenRA/OpenRA/pull/15582), [#15693](https://github.com/OpenRA/OpenRA/pull/15693), [#15583](https://github.com/OpenRA/OpenRA/pull/15583), [#15940](https://github.com/OpenRA/OpenRA/pull/15940)]
  * Added Soviet08a: Investigate Elba Island. [[#14972](https://github.com/OpenRA/OpenRA/pull/14972)]
  * Added Soviet Soldier Volkov & Chitzkoi. [[#15549](https://github.com/OpenRA/OpenRA/pull/15549)]
  * Added It Came From Red Alert 1: Discovery. [[#15396](https://github.com/OpenRA/OpenRA/pull/15396)]
  * Added Sarin Gas 1: Crackdown. [[#15898](https://github.com/OpenRA/OpenRA/pull/15898), [#16035](https://github.com/OpenRA/OpenRA/pull/16035)]
  * Added Aftermath and Counterstrike categories to the mission selector. [[#15694](https://github.com/OpenRA/OpenRA/pull/15694)]
  * Changed money crate value to $2000 by default in missions. [[#15666](https://github.com/OpenRA/OpenRA/pull/15666), [#15730](https://github.com/OpenRA/OpenRA/pull/15730)]
  * Improved behaviour in Allies-02 when the soviet base is destroyed. [[#16030](https://github.com/OpenRA/OpenRA/pull/16030)]
* <a name="ra-balance-changes"></a>Game Mechanic / Balance Changes:
  * Engineers are now consumed when capturing buildings. [[#15661](https://github.com/OpenRA/OpenRA/pull/15661), [#15696](https://github.com/OpenRA/OpenRA/pull/15696), [#15737](https://github.com/OpenRA/OpenRA/pull/15737), [#15810](https://github.com/OpenRA/OpenRA/pull/15810), [#15986](https://github.com/OpenRA/OpenRA/pull/15986), [#16130](https://github.com/OpenRA/OpenRA/pull/16130)]
  * Dog attack behaviour overhauled to remove bugs and behave closer to the original game. [[#15008](https://github.com/OpenRA/OpenRA/pull/15008), [#15998](https://github.com/OpenRA/OpenRA/pull/15998), [#16005](https://github.com/OpenRA/OpenRA/pull/16005), [#16007](https://github.com/OpenRA/OpenRA/pull/16007), [#16080](https://github.com/OpenRA/OpenRA/pull/16080), [#16236](https://github.com/OpenRA/OpenRA/pull/16236)]
  * Replaced Soviet Hijacker with Thief: improved vehicle capturing behaviour, and can now steal funds from enemy refineries. [[#15875](https://github.com/OpenRA/OpenRA/pull/15875), [#16130](https://github.com/OpenRA/OpenRA/pull/16130)]
  * Mechanics now repair husks owned by allied players instead of capturing them. [[#15851](https://github.com/OpenRA/OpenRA/pull/15851), [#15935](https://github.com/OpenRA/OpenRA/pull/15935)]
  * Infantry in pillboxes no longer gain experience. [[#15907](https://github.com/OpenRA/OpenRA/pull/15907)]
  * Increased dog attack damage and vision range. [[#16247](https://github.com/OpenRA/OpenRA/pull/16247), [#16244](https://github.com/OpenRA/OpenRA/pull/16244)]
  * Increased Hind cost. [[#16244](https://github.com/OpenRA/OpenRA/pull/16244)]
  * Increased Camo Pillbox cost. [[#16244](https://github.com/OpenRA/OpenRA/pull/16244)]
  * Increased the turn speed of naval transports. [[#16025](https://github.com/OpenRA/OpenRA/pull/16025)]
  * Reduced Artillery effectiveness vs. infantry, improved accuracy. [[#16244](https://github.com/OpenRA/OpenRA/pull/16244)]
  * Reduced MiG missile inaccuracy. [[#16244](https://github.com/OpenRA/OpenRA/pull/16244)]
  * Reduced Engineer cost, inreased capture delay. [[#16244](https://github.com/OpenRA/OpenRA/pull/16244)]
  * Reduced speed of Medic and Mechanic. [[#16244](https://github.com/OpenRA/OpenRA/pull/16244)]
  * Reduced speed and cost of Radar Jammer. [[#16244](https://github.com/OpenRA/OpenRA/pull/16244)]
  * Reduced speed of Mobile Gap Generator. [[#16244](https://github.com/OpenRA/OpenRA/pull/16244)]
  * Reduced Chronosphere effect duration. [[#16244](https://github.com/OpenRA/OpenRA/pull/16244)]
  * Changed fake structure prices to be consistently 10% of their real equivalent. [[#16188](https://github.com/OpenRA/OpenRA/pull/16188)]

## Tiberian Dawn
* Fixed the menu/exit fade effect for paused replays. [[#15597](https://github.com/OpenRA/OpenRA/pull/15597)]
* Fixed waypoints and removed unused actors outside map bounds from several missions. [[#15584](https://github.com/OpenRA/OpenRA/pull/15584)]
* Fixed repair cursor not working with aircraft. [[#15543](https://github.com/OpenRA/OpenRA/pull/15543), [#15822](https://github.com/OpenRA/OpenRA/pull/15822)]
* Fixed music tracks being hidden/having a wrong name. [[#15909](https://github.com/OpenRA/OpenRA/pull/15909)]
* Fixed uneven volumes of music tracks. [[#16161](https://github.com/OpenRA/OpenRA/pull/16161)]
* Reduced volume of cash increase tick sound. [[#16034](https://github.com/OpenRA/OpenRA/pull/16034)]
* Campaign/Mission Changes:
  * Added Nod 10a: Terminate Doctor Wong. [[#15870](https://github.com/OpenRA/OpenRA/pull/15870)]
  * Added Nod 10b: Destroy the Mammoth Tank Facility. [[#15902](https://github.com/OpenRA/OpenRA/pull/15902)]

## Dune 2000
* Added concrete damage and destruction. [[#15610](https://github.com/OpenRA/OpenRA/pull/15610), [#15784](https://github.com/OpenRA/OpenRA/pull/15784), [#15924](https://github.com/OpenRA/OpenRA/pull/15924), [#15944](https://github.com/OpenRA/OpenRA/pull/15944)]
* Fixed a rare game freeze. [[#14838](https://github.com/OpenRA/OpenRA/pull/14838), [#15856](https://github.com/OpenRA/OpenRA/pull/15856), [#16253](https://github.com/OpenRA/OpenRA/pull/16253)]
* Fixed in-game screenshots displaying shrouded areas as transparent pixels. [#15978](https://github.com/OpenRA/OpenRA/pull/15978)]

## Engine/Modding
* Added support for PNG sprite sheets and `PaletteFromPng`. [[#15336](https://github.com/OpenRA/OpenRA/pull/15336)]
* Added support for horizontally aligning SupportPowersWidget. [[#15471](https://github.com/OpenRA/OpenRA/pull/15471)]
* Added plumbing for performing custom activity code on actor disposal. [[#15622](https://github.com/OpenRA/OpenRA/pull/15622)]
* Added dynamic `LaunchEffect` facing support to `LaserZap`. [[#15173](https://github.com/OpenRA/OpenRA/pull/15173)]
* Added support for parsing custom metadata from sprite files. [[#15668](https://github.com/OpenRA/OpenRA/pull/15668)]
* Added support for displaying different actor types in the color picker for each faction. [[#15735](https://github.com/OpenRA/OpenRA/pull/15735)]
* Added a world-specific random number source to replace the existing `CosmeticRandom` in the long term. [[15788](https://github.com/OpenRA/OpenRA/pull/15788)]
* Added facing support to `GravityBomb`. [[#15848](https://github.com/OpenRA/OpenRA/pull/15848), [#15895](https://github.com/OpenRA/OpenRA/pull/15895)]
* Added support for per-track volume modifiers for music files. [[#16138](https://github.com/OpenRA/OpenRA/pull/16138)]
* Added `VolumeModifier` for custom voice/notification sound volumes. [[#16034](https://github.com/OpenRA/OpenRA/pull/16034)]
* Fixed a crash when multiple `INotifyBlockingMove` interfaces were used with the `EjectOnDeath` property of `Cargo`. [[#15510](https://github.com/OpenRA/OpenRA/pull/15510)]
* Fixed compilation on the Raspberry Pi and other ARM-based systems. [[#15755](https://github.com/OpenRA/OpenRA/pull/15755)]
* Fixed glitch when a sequence with Start frame higher than 0 is played backwards. [[#15451](https://github.com/OpenRA/OpenRA/pull/15451)]
* Fixed game crashes when no maps are available to load. [[#15565](https://github.com/OpenRA/OpenRA/pull/15565)]
* Fixed a crash when mods/maps use invalid SubCell references. [[#15770](https://github.com/OpenRA/OpenRA/pull/15770)]
* Fixed VGA palettes not making use of the full color range. [[#15745](https://github.com/OpenRA/OpenRA/pull/15745)]
* Fixed remote map status remaining in the "Searching" state when multi-map queries fail. [[#15933](https://github.com/OpenRA/OpenRA/pull/15933)]
* Fixed custom looping animations in `WithSpriteBody` not being played in sync with other animation traits. [[#15600](https://github.com/OpenRA/OpenRA/pull/15600)]
* Fixed a crash when an actor with both `TakeCover` and `GrantConditionOnDeploy` traits undeploys. [[#15806](https://github.com/OpenRA/OpenRA/pull/15806)]
* Fixed mission groups not working for SDK-based mods. [[#16041](https://github.com/OpenRA/OpenRA/pull/16041)]
* Fixed a crash when using chat commands in a replay where the first player to join the server left before the game started. [[#16085](https://github.com/OpenRA/OpenRA/pull/16085)]
* Changed `Health` look-ups to use `IHealth`. [[#15378](https://github.com/OpenRA/OpenRA/pull/15378), [#15757](https://github.com/OpenRA/OpenRA/pull/15757)]
* Changed placement preview overlay to accept `build-valid` without tileset suffix. [[#15452](https://github.com/OpenRA/OpenRA/pull/15452)]
* Changed hardcoded notification sounds to be configurable and optional. [[#15357](https://github.com/OpenRA/OpenRA/pull/15357)]
* Changed UI sounds `ClickSound`, `ClickDisabledSound` and `ChatLine` to be configurable and optional. [[#15390](https://github.com/OpenRA/OpenRA/pull/15390)]
* Changed cursors.yaml to use palettes from rules. [[#15652](https://github.com/OpenRA/OpenRA/pull/15652), [#16269](https://github.com/OpenRA/OpenRA/pull/16269)]
* Removed `INotifyBuildComplete`. [[#15676](https://github.com/OpenRA/OpenRA/pull/15676), [#15682](https://github.com/OpenRA/OpenRA/pull/15682), [#15884](https://github.com/OpenRA/OpenRA/pull/15884), [#16113](https://github.com/OpenRA/OpenRA/pull/16113)]
* Removed the `IExplodeModifier` interface and replaced its functionality with conditions. [[#15825](https://github.com/OpenRA/OpenRA/pull/15825)]
* Removed hardcoded negative-damage check from damage warheads. [[#15751](https://github.com/OpenRA/OpenRA/pull/15751)]
* Removed sync report generation by default and added `Server.EnableSyncReports` option to re-enable in MP. [[#15593](https://github.com/OpenRA/OpenRA/pull/15593), [#15859](https://github.com/OpenRA/OpenRA/pull/15859)]
* Trait Changes:
  * `Aircraft`: Replaced `TakeoffSound` with `TakeoffSounds` list, `LandingSound` with `LandingSounds` list, and added `TurnToDock` parameter. [[#15624](https://github.com/OpenRA/OpenRA/pull/15624), [#15724](https://github.com/OpenRA/OpenRA/pull/15724)]
  * `Aircraft`: Fixed issues related to terrain heightmaps. [[#15918](https://github.com/OpenRA/OpenRA/pull/15918), [#15459](https://github.com/OpenRA/OpenRA/pull/15459)]
  * `AnnounceOnBuild`: Replaced by new `VoiceAnnouncement` trait. [[#15743](https://github.com/OpenRA/OpenRA/pull/15743), [#16158](https://github.com/OpenRA/OpenRA/pull/16158)]
  * `Armament`: Changed to call `PreparingAttack` before calculating `Muzzle`. [[#15656](https://github.com/OpenRA/OpenRA/pull/15656)]
  * `AttackHeli`: Replaced by `AttackAircraft`. [[#15781](https://github.com/OpenRA/OpenRA/pull/15781)]
  * `AttackLeap`: Rewritten to implement classic dog behaviour. Now used with `EdibleByLeap`, `GrantConditionOnAttack`, `GrantConditionWhileAiming`. [[#15008](https://github.com/OpenRA/OpenRA/pull/15008)]
  * `AttackPlane` Replaced by `AttackAircraft`. [[#15781](https://github.com/OpenRA/OpenRA/pull/15781)]
  * `AttackSuicides`: Removed in favour of using `AttackFrontal` with a conditional `KillsSelf`. [[#16101](https://github.com/OpenRA/OpenRA/pull/16101)]
  * `Cloak`: Changed disabled status to reset cloak timeout, and added `PauseOnCondition` parameter to maintain the previous behaviour. [[#15711](https://github.com/OpenRA/OpenRA/pull/15711)]
  * `CustomTerrainDebugOverlay`: Fixed rendered in isometric mods. [[#15626](https://github.com/OpenRA/OpenRA/pull/15626)]
  * `CrateSpawner`: Fixed one too may crates being spawned if Maximum equalled Minimum. [[#15587](https://github.com/OpenRA/OpenRA/pull/15587)]
  * `*CrateAction`: Added `RequiresCondition` support for disabling the action, replaced `Effect` with the more standard `Image` and `Sequence` parameters. [[#15690](https://github.com/OpenRA/OpenRA/pull/15690), [#15747](https://github.com/OpenRA/OpenRA/pull/15747)]
  * `*CrateAction`: changed `Notification` field to reference a notification name instead of a sound file. [[#15699](https://github.com/OpenRA/OpenRA/pull/15699)]
  * New trait: `CreatesShroudMultiplier`. [[#15707](https://github.com/OpenRA/OpenRA/pull/15707)]
  * `Demolition`: Added `TargetStances` and `ForceTargetStances` parameters. [[#15702](https://github.com/OpenRA/OpenRA/pull/15702)]
  * `EditorTilesetFilter`: Renamed to `MapEditorData`. [[#15630](https://github.com/OpenRA/OpenRA/pull/15630)]
  * `Exit`: Added `RequiresCondition` support for disabling exits. [[#15058](https://github.com/OpenRA/OpenRA/pull/15058)]
  * New trait: `GrantConditionWhileAiming`. [[#15008](https://github.com/OpenRA/OpenRA/pull/15008)]
  * New trait: `GrantConditionOnProduction`. [[#15303](https://github.com/OpenRA/OpenRA/pull/15303)]
  * `GrantExternalConditionPower`: Added `ValidStances` parameters to support targeting enemy actors. [[#15984](https://github.com/OpenRA/OpenRA/pull/15984)]
  * `HackyAI`: Replaced by new `ModularBot` plus `HarvesterBotModule`, `SupportPowerBotModule`, `BaseBuilderBotModule` and `BuildingRepairBotModule`, `McvManagerModule`, `SquadManagerBotModule`, `UnitBuilderBotModule` traits. [[#15750](https://github.com/OpenRA/OpenRA/pull/15750), [#15791](https://github.com/OpenRA/OpenRA/pull/15791), [#15802](https://github.com/OpenRA/OpenRA/pull/15802), [#15830](https://github.com/OpenRA/OpenRA/pull/15830), [#15786](https://github.com/OpenRA/OpenRA/pull/15786), [#15855](https://github.com/OpenRA/OpenRA/pull/15855), [#15857](https://github.com/OpenRA/OpenRA/pull/15857), [#15921](https://github.com/OpenRA/OpenRA/pull/15921), [#15942](https://github.com/OpenRA/OpenRA/pull/15942), [#15922](https://github.com/OpenRA/OpenRA/pull/15922), [#15977](https://github.com/OpenRA/OpenRA/pull/15977), [#15980](https://github.com/OpenRA/OpenRA/pull/15980), [#15982](https://github.com/OpenRA/OpenRA/pull/15982), [#16125](https://github.com/OpenRA/OpenRA/pull/16125), [#16149](https://github.com/OpenRA/OpenRA/pull/16149)]
  * `HitShape`: Added `ArmorTypes` parameter to apply different `Armor` bonuses to each hitshape (directional armor, etc). [[#14991](https://github.com/OpenRA/OpenRA/pull/14991)]
  * `LeaveSmudgeWarhead`: Added `Chance` parameter. [[#15815](https://github.com/OpenRA/OpenRA/pull/15815)]
  * `LeavesTrails`: Fixed trait being disabled when no `TerrainTypes` are defined. [[#15601](https://github.com/OpenRA/OpenRA/pull/15601)]
  * `Locomotor`: Fixed crash when an entry in `TerrainSpeeds` is set to 0. [[#15709](https://github.com/OpenRA/OpenRA/pull/15709)]
  * `MPSpawnUnits`: Added `BaseActorOffset` parameter. [[#15753](https://github.com/OpenRA/OpenRA/pull/15753)]
  * New trait: `ParallelProductionQueue`. [[#15018](https://github.com/OpenRA/OpenRA/pull/15018)]
  * `Production`: Now properly supports `RequiresCondition`, `PauseOnCondition`, and multiple instances on an actor. [[#14795](https://github.com/OpenRA/OpenRA/pull/14795), [#15045](https://github.com/OpenRA/OpenRA/pull/15045)]
  * `ProductionQueue`: Replaced `LowPowerSlowdown` with `LowPowerModifier` and added `InfiniteBuildLimit` parameter. [[#14664](https://github.com/OpenRA/OpenRA/pull/14664), [#15021](https://github.com/OpenRA/OpenRA/pull/15021)]
  * `RallyPoint`: Fixed crash when `Palette` isn't defined (even though it's unused when Image is disabled). [[#15530](https://github.com/OpenRA/OpenRA/pull/15530)]
  * New trait: `Rearmable` manages unit rearming behaviour. [[#14357](https://github.com/OpenRA/OpenRA/pull/14357)]
  * `RenderShroudCircle`: Added `Color` and `ContrastColor` parameters. [[#15419](https://github.com/OpenRA/OpenRA/pull/15419)]
  * New trait: `RequiresSpecificOwners` used to generate warnings when map-placed actors use incorrect owners. [[#15461](https://github.com/OpenRA/OpenRA/pull/15461), [#15861](https://github.com/OpenRA/OpenRA/pull/15861)]
  * New trait: `RevealsShroudMultiplier`. [[#15707](https://github.com/OpenRA/OpenRA/pull/15707)]
  * New trait: `TerrainRenderer` now manages map terrain rendering. [[#15669](https://github.com/OpenRA/OpenRA/pull/15669)]
  * `Turreted`: Added `RequiresCondition` support for disabling the turret and `PauseOnCondition` support for disabling its movement. [[#15811](https://github.com/OpenRA/OpenRA/pull/15811)]
  * `Valued`: Trait is now optional, and can be omitted by mods which do not need it. [[#15367](https://github.com/OpenRA/OpenRA/pull/15367)]
  * `WithMakeAnimation`: `Condition` is now revoked after other traits have ticked to avoid behaviours toggling too early. [[#15748](https://github.com/OpenRA/OpenRA/pull/15748)]
  * `WithRearmAnimation` and `WithRepairAnimation`: Replaced by`WithResupplyAnimation`. [[#15543](https://github.com/OpenRA/OpenRA/pull/15543), [#15822](https://github.com/OpenRA/OpenRA/pull/15822)]
  * `WithResources`: Renamed to `WithResourceLevelOverlay`. [[#15906](https://github.com/OpenRA/OpenRA/pull/15906)]
  * `WithSiloAnimation`: Replaced by `WithResourceLevelSpriteBody`. [[#15906](https://github.com/OpenRA/OpenRA/pull/15906)]
  * `WithSpriteBody`: Added `ForceToGround` parameter. [[#15844](https://github.com/OpenRA/OpenRA/pull/15844)]
  * `WithSpriteTurret`: Added `Palette` and `IsPlayerPalette` parameters. [[#15525](https://github.com/OpenRA/OpenRA/pull/15525)]
* Lua API Changes:
  * Added `player.GetActorsByTypes` lua function. [[#15446](https://github.com/OpenRA/OpenRA/pull/15446)]
  * Added a specific lua error for using `Actor.Create()` with no or invalid owner. [[#15679](https://github.com/OpenRA/OpenRA/pull/15679)]
  * Fixed a Lua error when attempting to use the `Attack` API on actors that have multiple `Attack*` traits. [[#15603](https://github.com/OpenRA/OpenRA/pull/15603)]
  * Fixed `Trigger.OnAllRemovedFromWorld` Lua API not accounting for units being removed and then re-entering the world before the condition triggers. [[#15680](https://github.com/OpenRA/OpenRA/pull/15680)]
* OpenRA.Utility changes:
  * Added a `--utility` argument to the Linux AppImages to allow calling the OpenRA Utility. [[#15894](https://github.com/OpenRA/OpenRA/pull/15894)]
  * Added a `--check-yaml` test for invalid audio notifications. [[#15646](https://github.com/OpenRA/OpenRA/pull/15646)]
  * Fixed `--png` crash on Linux/macOS. [[#15892](https://github.com/OpenRA/OpenRA/pull/15892)]
  * Fixed `--check-yaml` crash when encountering an `Inherits` yaml node with children. [[#15763](https://github.com/OpenRA/OpenRA/pull/15763)]
  * Removed `--fix-classic-tilesets` utility command along with its obsolete code. [[#15828](https://github.com/OpenRA/OpenRA/pull/15828)]

**Release 20181215**
-----------------

**General Improvements**
-------
* Fixed servers showing as "Waiting" in the server list after their game has started. [[#15498](https://github.com/OpenRA/OpenRA/pull/15498)]
* Fixed a rare crash when aircraft are ordered to land on an airfield. [[#15681](https://github.com/OpenRA/OpenRA/pull/15681)]
* Fixed a crash when the `/levelup` cheat is used multiple times. [[#15639](https://github.com/OpenRA/OpenRA/pull/15639)]
* Fixed a crash when a player switches slot in the lobby while another player is joining. [[#13915](https://github.com/OpenRA/OpenRA/issues/13915)]
* Fixed a crash when all selected actors die while ordering an attack-move. [[#15838](https://github.com/OpenRA/OpenRA/pull/15838)]
* Fixed players appearing as "Anonymous" in a lobby after switching from another mod. [[#15756](https://github.com/OpenRA/OpenRA/pull/15756)]
* Fixed compatibility with certain GPUs. [[#15677](https://github.com/OpenRA/OpenRA/pull/15677), [#15754](https://github.com/OpenRA/OpenRA/pull/15754)]
* Fixed parts of the lobby UI disappearing after transferring admin to another player. [[#15818](https://github.com/OpenRA/OpenRA/pull/15818)]
* Fixed a rare bug where actors can become temporarily uncontrollable after unloading from a transport. [[#15885](https://github.com/OpenRA/OpenRA/pull/15885)]

**Red Alert**
-------
* Fixed Construction yards being killed if a building is placed while a Chrono-vortex is active. [[#15658](https://github.com/OpenRA/OpenRA/pull/15658)]
* Fixed MCVs being duplicated if undeployed exactly when the Chronoshift timer expires. [[#15889](https://github.com/OpenRA/OpenRA/pull/15889)]
* Fixed tech structure capturing not ending if the original owner surrenders during the capture. [[#15643](https://github.com/OpenRA/OpenRA/pull/15643)]
* Removed tech-structure abilities from Bio Lab, Technology Center, Forward command posts in campaign missions. [[#15665](https://github.com/OpenRA/OpenRA/pull/15665)]


**Release 20180923**
-----------------

**General Improvements**
-------
* Added in-game player accounts integrated with the OpenRA forum. [[#15333](https://github.com/OpenRA/OpenRA/pull/15333), [#15467](https://github.com/OpenRA/OpenRA/pull/15467), [#15499](https://github.com/OpenRA/OpenRA/pull/15499), [#15504](https://github.com/OpenRA/OpenRA/pull/15504), [#15557](https://github.com/OpenRA/OpenRA/pull/15557)]
* Added preset colors and the ability to save custom colors to the color chooser. [[#14853](https://github.com/OpenRA/OpenRA/pull/14853), [#14947](https://github.com/OpenRA/OpenRA/pull/14947), [#15197](https://github.com/OpenRA/OpenRA/pull/15197)]
* Added options for game admins to move players to spectators and transfer admin to other players. [[#15307](https://github.com/OpenRA/OpenRA/pull/15307), [#15353](https://github.com/OpenRA/OpenRA/pull/15353), [#15469](https://github.com/OpenRA/OpenRA/pull/15469)]
* Added text selection and modification support to text fields. [[#14980](https://github.com/OpenRA/OpenRA/pull/14980), [#15466](https://github.com/OpenRA/OpenRA/pull/15466)]
* Added a "Slowest" gamespeed. [[#14861](https://github.com/OpenRA/OpenRA/pull/14861)]
* Added FPS counter to to the performance debug text. [[#15222](https://github.com/OpenRA/OpenRA/pull/15222)]
* Added tooltip descriptions to tech structures. [[#14890](https://github.com/OpenRA/OpenRA/pull/14890), [#15144](https://github.com/OpenRA/OpenRA/pull/15144)]
* Added a "Separate Team Spawns" game option to enable truly random spawn locations. [[#15137](https://github.com/OpenRA/OpenRA/pull/15137), [#15287](https://github.com/OpenRA/OpenRA/pull/15287)]
* Added death animations to units and vehicles that die when a player surrenders or loses a match. [[#15279](https://github.com/OpenRA/OpenRA/pull/15279)]
* Fixed a shroud-related game exploit. [[#15179](https://github.com/OpenRA/OpenRA/pull/15179)]
* Fixed a crash when clicking on empty replay map previews. [[#14899](https://github.com/OpenRA/OpenRA/pull/14899)]
* Fixed a crash when spectating a map that plays a movie in the radar panel. [[#15057](https://github.com/OpenRA/OpenRA/pull/15057)]
* Fixed a crash when invalid or not yet created LAN games are discovered. [[#14929](https://github.com/OpenRA/OpenRA/pull/14929)]
* Fixed a crash when all selected units die while attack-moving. [[#14976](https://github.com/OpenRA/OpenRA/pull/14976)]
* Fixed a crash when ordering a unit to guard a dying unit. [[#15122](https://github.com/OpenRA/OpenRA/pull/15122)]
* Fixed various other potential crashes related to orders. [[#15176](https://github.com/OpenRA/OpenRA/pull/15176)]
* Fixed the AI building excessive numbers of power plants. [[#14594](https://github.com/OpenRA/OpenRA/pull/14594)]
* Fixed units losing the ability to rearm when the structure they are using is sold or destroyed under them. [[#15178](https://github.com/OpenRA/OpenRA/pull/15178)]
* Fixed infantry and building decorations overlapping (veterancy, repair and similar symbols). [[#15147](https://github.com/OpenRA/OpenRA/pull/15147)]
* Fixed the harvester spawned with a new refinery not always going for closest resource patch. [[#14874](https://github.com/OpenRA/OpenRA/pull/14874)]
* Fixed missions not always showing in their correct campaign category on Windows. [[#14868](https://github.com/OpenRA/OpenRA/pull/14868)]
* Fixed incorrect production icon overlay rendering in the spectator UI. [[#14915](https://github.com/OpenRA/OpenRA/pull/14915)]
* Fixed multi-turreted units not appearing in the map editor. [[#14975](https://github.com/OpenRA/OpenRA/pull/14975)]
* Fixed units near bridges being killed when the bridge is repaired or destroyed. [[#15025](https://github.com/OpenRA/OpenRA/pull/15025)]
* Fixed the map editor accepting invalid filenames and then failing. [[#15089](https://github.com/OpenRA/OpenRA/pull/15089)]
* Fixed the news-feed querying the web when the Fetch News option is disabled. [[#15324](https://github.com/OpenRA/OpenRA/pull/15324)]
* Fixed a calculation error prevented cash from being spent uniformly while building a unit/structure. [[#15387](https://github.com/OpenRA/OpenRA/pull/15387)]
* Fixed an issue that would prevent units from moving into an adjacent cell. [[#15339](https://github.com/OpenRA/OpenRA/pull/15339)]
* Fixed the game always resetting to the main menu after leaving a match. [[#15361](https://github.com/OpenRA/OpenRA/pull/15361), [#15388](https://github.com/OpenRA/OpenRA/pull/15388)]
* Fixed "Invalid configuration command" message when starting a singleplayer mission. [[#15483](https://github.com/OpenRA/OpenRA/pull/15483)]
* Fixed infantry showing multiple overlapping sprites in the map editor. [[#15495](https://github.com/OpenRA/OpenRA/pull/15495)]
* Fixed black screen freeze when restarting a single-player game on a dedicated server. [[#15634](https://github.com/OpenRA/OpenRA/pull/15634)]
* Partially fixed issues with the server list not updating when a game starts or finishes. [[#15498](https://github.com/OpenRA/OpenRA/pull/15498)]
* Improved performance and memory usage. [[#14913](https://github.com/OpenRA/OpenRA/pull/14913), [#14928](https://github.com/OpenRA/OpenRA/pull/14928), [#14935](https://github.com/OpenRA/OpenRA/pull/14935), [#14932](https://github.com/OpenRA/OpenRA/pull/14932), [#14917](https://github.com/OpenRA/OpenRA/pull/14917), [#14934](https://github.com/OpenRA/OpenRA/pull/14934), [#14930](https://github.com/OpenRA/OpenRA/pull/14930), [#14931](https://github.com/OpenRA/OpenRA/pull/14931), [#14933](https://github.com/OpenRA/OpenRA/pull/14933), [#14900](https://github.com/OpenRA/OpenRA/pull/14900), [#14943](https://github.com/OpenRA/OpenRA/pull/14943), [#14940](https://github.com/OpenRA/OpenRA/pull/14940). [#14977](https://github.com/OpenRA/OpenRA/pull/14977), [#15036](https://github.com/OpenRA/OpenRA/pull/15036), [#15034](https://github.com/OpenRA/OpenRA/pull/15034), [#15069](https://github.com/OpenRA/OpenRA/pull/15069), [#14984](https://github.com/OpenRA/OpenRA/pull/14984), [#15098](https://github.com/OpenRA/OpenRA/pull/15098), [#15109](https://github.com/OpenRA/OpenRA/pull/15109), [#15121](https://github.com/OpenRA/OpenRA/pull/15121), [#15148](https://github.com/OpenRA/OpenRA/pull/15148), [#15129](https://github.com/OpenRA/OpenRA/pull/15129), [#15149](https://github.com/OpenRA/OpenRA/pull/15149), [#15182](https://github.com/OpenRA/OpenRA/pull/15182), [#15194](https://github.com/OpenRA/OpenRA/pull/15194), [#15198](https://github.com/OpenRA/OpenRA/pull/15198), [#15290](https://github.com/OpenRA/OpenRA/pull/15290), [#15375](https://github.com/OpenRA/OpenRA/pull/15375), [#15385](https://github.com/OpenRA/OpenRA/pull/15385), [#15400](https://github.com/OpenRA/OpenRA/pull/15400), [#15407](https://github.com/OpenRA/OpenRA/pull/15407), [#15417](https://github.com/OpenRA/OpenRA/pull/15417), [#15465](https://github.com/OpenRA/OpenRA/pull/15465), [#15470](https://github.com/OpenRA/OpenRA/pull/15470), [#15550](https://github.com/OpenRA/OpenRA/pull/15550)]

**Red Alert**
-------
* Added parachuting artwork for infantry. [[#15106](https://github.com/OpenRA/OpenRA/pull/15106)]
* Added a heal indicator to infantry while healing via a captured Hospital. [[#15147](https://github.com/OpenRA/OpenRA/pull/15147)]
* Added Oil Pumps and some other map decorations for the desert tileset. [[#14815](https://github.com/OpenRA/OpenRA/pull/14815)]
* Added support for installing assets from community-patched Origin versions of 'The Ultimate Collection'. [[#15488](https://github.com/OpenRA/OpenRA/pull/15488)]
* Fixed desert bridges not being destroyable. [[#15159](https://github.com/OpenRA/OpenRA/pull/15159)]
* Fixed V2 launcher losing the ability to target while reloading. [[#14926](https://github.com/OpenRA/OpenRA/pull/14926)]
* Fixed Mechanic not auto-repairing ships. [[#14951](https://github.com/OpenRA/OpenRA/pull/14951)]
* Fixed several issues related to aircraft crashes. [[#14982](https://github.com/OpenRA/OpenRA/pull/14982)]
* Fixed infantry using wrong death animations in some situations. [[#15260](https://github.com/OpenRA/OpenRA/pull/15260)]
* Fixed "full" harvester artwork not being used. [[#15253](https://github.com/OpenRA/OpenRA/pull/15253)]
* Fixed BOXES01 appearing in the wrong category in the map editor. [[#15253](https://github.com/OpenRA/OpenRA/pull/15253)]
* Fixed "wobbling" transport helicopter on the shellmap. [[#15270](https://github.com/OpenRA/OpenRA/pull/15270)]
* Fixed starting cash being configurable on several minigame maps where it does not make sense. [[#14950](https://github.com/OpenRA/OpenRA/pull/14950)]
* Fixed incorrect Cruiser and Destroyer turret offsets. [[#14945](https://github.com/OpenRA/OpenRA/pull/14945)]
* Fixed Chronoshift and Iron Curtain effects being cancelled when a MCV/Construction yard deploys. [[#15300](https://github.com/OpenRA/OpenRA/pull/15300)]
* Fixed incorrect Medic and Mechanic idle animations. [[#15402](https://github.com/OpenRA/OpenRA/pull/15402)]
* Fixed missing hijacker idle animation. [[#15408](https://github.com/OpenRA/OpenRA/pull/15408)]
* Fixed the AI not building airfields as Ukraine. [[#15598](https://github.com/OpenRA/OpenRA/pull/15598)]
* Fixed tiling and decoration owner on several maps. [[#15409](https://github.com/OpenRA/OpenRA/pull/15409), [#15457](https://github.com/OpenRA/OpenRA/pull/15457)]
* Fixed death animations of Einstein, Delphi and Dr. Chan. [[#15473](https://github.com/OpenRA/OpenRA/pull/15473)]
* Fixed vehicles not returning after the Chronoshift duration has elapsed. [[#15505](https://github.com/OpenRA/OpenRA/pull/15505), [#15509](https://github.com/OpenRA/OpenRA/pull/15509)]
* Updated the maps Pitfight and Ascent to their latest versions. [[#14888](https://github.com/OpenRA/OpenRA/pull/14888)]
* Changed Short Game defeat condition to not count Silos. [[#14941](https://github.com/OpenRA/OpenRA/pull/14941)]
* Changed Service Depot and Fake Service Depot hit-boxes to better match their sprite. [[#14897](https://github.com/OpenRA/OpenRA/pull/14897)]
* Changed pip color to gray for Civilians and blue for Thief, Medic, Mechanic, Spy. [[#15354](https://github.com/OpenRA/OpenRA/pull/15354)]
* Changed Kill Bounties game option to be disabled by default (and removed from campaigns). [[#15180](https://github.com/OpenRA/OpenRA/pull/15180)]
* Removed Kill Bounty value scaling based on unit veterancy. [[#15342](https://github.com/OpenRA/OpenRA/pull/15342)]
* Removed unused gate actors. [[#15069](https://github.com/OpenRA/OpenRA/pull/15069), [#15205](https://github.com/OpenRA/OpenRA/pull/15205)]
* Removed the "Training Camp" minigame map. [[#15206](https://github.com/OpenRA/OpenRA/pull/15206)]
* <a name="ra-balance-changes"></a>Balance changes [[#15091](https://github.com/OpenRA/OpenRA/pull/15091), [#14982](https://github.com/OpenRA/OpenRA/pull/14982), [#15302](https://github.com/OpenRA/OpenRA/pull/15302), [#15340](https://github.com/OpenRA/OpenRA/pull/15340), [#15500](https://github.com/OpenRA/OpenRA/pull/15500)]
  * AA Gun inter-shot delay increased by 20%
  * Sam Site Vision increased from 6 to 8 cells
  * Added 10 cell Submarine detection radius to Subpen and Naval Yard
  * Shock Trooper price increased from 300 to 350
  * Tesla Tank speed decreased by 12%
  * Missile Sub vision increased from 6c0 to 8c0, damage vs wood increased by 10%
  * Lowered selection priority of Minelayers
  * Artillery cost increased to 850 from 800
  * Phase Transport and Mobile Gap Generator swapped between England and France
  * Phase Transport Cloaking speed reduced from 9 seconds to 6
  * Chrono Tank Chronoshift charge time reduced to ~9 seconds
  * Unified base structure sight ranges to 5 cells
  * Unified tech structure sight ranges to 4 cells
  * Reduced fake structure sight ranges to 1 cell
  * Allow fake structures to build off other fake structures
  * Walls remain on the map after their owner is defeated
  * Tech structures revert to neutral after their owner is defeated
  * Increased the build speed of tier 3 units by 20%
  * Decreased the Refinery sell value to 300
  * Construction yards deployed from a Chronoshifted MCV receive a 50% damage penalty when the timer elapses

**Tiberian Dawn**
-------
* Added more difficulty settings to missions Nod06a and Nod06b. [[#14842](https://github.com/OpenRA/OpenRA/pull/14842), [#14854](https://github.com/OpenRA/OpenRA/pull/14854)]
* Added support for installing assets from community-patched Origin versions of 'The Ultimate Collection'. [[#15488](https://github.com/OpenRA/OpenRA/pull/15488)]
* Fixed production tab numbering increasing indefinitely as structures are destroyed or sold. [[#15217](https://github.com/OpenRA/OpenRA/pull/15217)]
* Fixed Orca and Apache losing the ability to target while reloading. [[#14926](https://github.com/OpenRA/OpenRA/pull/14926)]
* Fixed infantry using wrong death animations in some situations. [[#15260](https://github.com/OpenRA/OpenRA/pull/15260)]
* Fixed buildings being able to be placed on and block bridges. [[#14844](https://github.com/OpenRA/OpenRA/pull/14844)]
* Fixed incorrect Communications Center tooltip in Nod03b. [[#15253](https://github.com/OpenRA/OpenRA/pull/15253)]
* Fixed incorrect explosion effects on AA weapons. [[#15348](https://github.com/OpenRA/OpenRA/pull/15348)]
* Fixed several map issues. [[#15409](https://github.com/OpenRA/OpenRA/pull/15409), [#15457](https://github.com/OpenRA/OpenRA/pull/15457), [#15463](https://github.com/OpenRA/OpenRA/pull/15463)]
* Changed Service Depot hit-box to better match its sprite. [[#14897](https://github.com/OpenRA/OpenRA/pull/14897)]
* Changed pip color to gray for Civilians. [[#15354](https://github.com/OpenRA/OpenRA/pull/15354)]
* Changed water crossings to Rough terrain. [[#14909](https://github.com/OpenRA/OpenRA/pull/14909)]
* Changed civilian Crop Fields to be targetable and destroyable. [[#15331](https://github.com/OpenRA/OpenRA/pull/15331)]
* <a name="cnc-balance-changes"></a>Balance changes: [[#14982](https://github.com/OpenRA/OpenRA/pull/14982), [#15163](https://github.com/OpenRA/OpenRA/pull/15163), [#15150](https://github.com/OpenRA/OpenRA/pull/15150)]
  * Walls remain on the map after their owner is defeated 
  * Tech structures revert to neutral after their owner is defeated
  * Apache damage vs prone infantry increased from 50% to 80%
  * MCV price reduced from 4000 to 3500
  * Repair pad full-repair time has been improved and standardized to 55% of each vehicles build time 
  * APC effectiveness has been comprehensively reduced:
    * Price increased from 550 to 600
    * Build duration increased by 5%
    * HP decreased by 10%
    * Turn speed reduced by 40%
    * Vision range reduced from 7 cells to 6
    * Anti-air range reduced from 7 cells to 5
    * Ant-ground projectile speed reduced by 60%
  * Power changes:
    * Power plant health increased by 10%, build time reduced by 30%
    * Airstrip, War Factor, Refinery power usage standardized to 40
    * Repair pad power usage reduced from 30 to 20
  * Rocket Launcher price reduced from 1000 to 900.
  * Significantly decreased destroyed wreckage lifetime for Jeep, Bike, Buggy, APC
  * Oil Derrick health decreased by 20%
  * Engineer capture threshold increased to 55%

**Dune 2000**
-------
* Added ability to place turrets on top of walls. [[#14862](https://github.com/OpenRA/OpenRA/pull/14862)]
* Added Ordos mission 5. [[#14798](https://github.com/OpenRA/OpenRA/pull/14798)]
* Fixed crash in Atreides mission 5. [[#15032](https://github.com/OpenRA/OpenRA/pull/15032)]
* Fixed missing Death Hand missile launched audio notification. [[#15253](https://github.com/OpenRA/OpenRA/pull/15253)]
* Fixed upgrade research triggering production animations on structures. [[#15391](https://github.com/OpenRA/OpenRA/pull/15391)]
* Fixed one of Fremen's death animations displaying Sardaukar run frames. [[#15418](https://github.com/OpenRA/OpenRA/pull/15418)]
* Balance changes:
   * Changed building sight ranges to better match the original game. [[#15319](https://github.com/OpenRA/OpenRA/pull/15319)]
   * Walls remain on the map after their owner is defeated [[#14982](https://github.com/OpenRA/OpenRA/pull/14982)]
   * Added vision and VTOL husk to the carryall while in process of lifting harvesters [[#14956](https://github.com/OpenRA/OpenRA/pull/14956)]

**Engine/Modding**
-------
* Added support for mod-specific ingame credits tab. [[#15204](https://github.com/OpenRA/OpenRA/pull/15204)]
* Added `--dump-sequence-sheets` Utility command. [[#15094](https://github.com/OpenRA/OpenRA/pull/15094)]
* Added lint tests to check unknown field definitions on traits and weapons. [[#15288](https://github.com/OpenRA/OpenRA/pull/15288)]
* Added new and significantly improved `--update-mod` and `--update-map` commands to replace the old --upgrade-* commands. [[#14964](https://github.com/OpenRA/OpenRA/pull/14964), [#15005](https://github.com/OpenRA/OpenRA/pull/15005), [#15009](https://github.com/OpenRA/OpenRA/pull/15009), [#15011](https://github.com/OpenRA/OpenRA/pull/15011), [#15090](https://github.com/OpenRA/OpenRA/pull/15090), [#15095](https://github.com/OpenRA/OpenRA/pull/15095), [#15096](https://github.com/OpenRA/OpenRA/pull/15096), [#15010](https://github.com/OpenRA/OpenRA/pull/15010), [#15125](https://github.com/OpenRA/OpenRA/pull/15125), [#15128](https://github.com/OpenRA/OpenRA/pull/15128), [#15156](https://github.com/OpenRA/OpenRA/pull/15156), [#15219](https://github.com/OpenRA/OpenRA/pull/15219), [#15295](https://github.com/OpenRA/OpenRA/pull/15295), [#15335](https://github.com/OpenRA/OpenRA/pull/15335), [#15409](https://github.com/OpenRA/OpenRA/pull/15409)]
* Added support for GIMP and JASC palettes with per-color alpha. [[#14851](https://github.com/OpenRA/OpenRA/pull/14851)]
* Added customizable production queue limit. [[#15006](https://github.com/OpenRA/OpenRA/pull/15006)]
* Added logic to allow disabling hold status on a queue. [[#14916](https://github.com/OpenRA/OpenRA/pull/14916)]
* Added `HpPerStep` override to `Repairable`. [[#15111](https://github.com/OpenRA/OpenRA/pull/15111)]
* Added `DamageTypes` to `Kill()` and made some traits use it. [[#14777](https://github.com/OpenRA/OpenRA/pull/14777)]
* Added `IsPlayerPalette` support to `WithDecoration`. [[#14760](https://github.com/OpenRA/OpenRA/pull/14760)]
* Added `GrantExternalConditionToCrusher` trait. [[#15022](https://github.com/OpenRA/OpenRA/pull/15022)]
* Added `GrantRandomCondition` trait. [[#14216](https://github.com/OpenRA/OpenRA/pull/14216)]
* Added `CashTricklerMultiplier` trait. [[#15306](https://github.com/OpenRA/OpenRA/pull/15306)]
* Added `Replaceable` and `Replacement` traits. [[#14862](https://github.com/OpenRA/OpenRA/pull/14862)]
* Added `Polygon` HitShape. [[#14840](https://github.com/OpenRA/OpenRA/pull/14840)]
* Added `IsPlayerPalette` support to `Bullet`, `Missile` and `GravityBomb`. [[#14818](https://github.com/OpenRA/OpenRA/pull/14818)]
* Added lua functions for `DeliverCash` and `DeliverExperience`. [[#14791](https://github.com/OpenRA/OpenRA/pull/14791)]
* Added `CaptureTypes` to `GiveCashOnCapture`. [[#15072](https://github.com/OpenRA/OpenRA/pull/15072)]
* Added `CargoConditions` support to `Passenger` to grant a condition to actors inside transports. [[#15066](https://github.com/OpenRA/OpenRA/pull/15066)]
* Added custom cursor support to `GrantExternalConditionPower`. [[#14757](https://github.com/OpenRA/OpenRA/pull/14757)]
* Added a stance filter to `TooltipDescription`. [[#15144](https://github.com/OpenRA/OpenRA/pull/15144), [#15203](https://github.com/OpenRA/OpenRA/pull/15203)]
* Added `ReloadingCondition` to grant a condition from an `Armament`. [[#15140](https://github.com/OpenRA/OpenRA/pull/15140)]
* Added some additional mod metadata in master server game advertisements. [[#15185](https://github.com/OpenRA/OpenRA/pull/15185)]
* Added make.ps1 command shortcuts. [[#14882](https://github.com/OpenRA/OpenRA/pull/14882)]
* Added support for Dark Reign format wav audio files [[#15007](https://github.com/OpenRA/OpenRA/pull/15007)]
* Added support for multiple `AutoCarryable` traits on an actor. [[#14837](https://github.com/OpenRA/OpenRA/pull/14837)]
* Added condition support to `BaseProvider`, `AttackSuicides`, `ThrowsShrapnel`, `WithTurretAttackAnimation`, `WithTurretAimAnimation`, `FreeActor`, `GrantConditionOnDeploy`, `EjectOnDeath`, `SpawnActorsOnSell`. [[#14738](https://github.com/OpenRA/OpenRA/pull/14738), [#14759](https://github.com/OpenRA/OpenRA/pull/14759), [#14817](https://github.com/OpenRA/OpenRA/pull/14817), [#14895](https://github.com/OpenRA/OpenRA/pull/14895), [#14896](https://github.com/OpenRA/OpenRA/pull/14896), [#15043](https://github.com/OpenRA/OpenRA/pull/15043), [#15328](https://github.com/OpenRA/OpenRA/pull/15328), [#15341](https://github.com/OpenRA/OpenRA/pull/15341)]
* Added `DamageInterval` and `DamageDuration` for continous-damage support. [[#14988](https://github.com/OpenRA/OpenRA/pull/14988)]
* Added `LaunchEffect*` as a more flexible alternative to `WithMuzzleFlash`. [[#14988](https://github.com/OpenRA/OpenRA/pull/14988)]
* Added `AlwaysConsiderTurnAsMove` property to `Mobile` (to display move anims while turning). [[#15317](https://github.com/OpenRA/OpenRA/pull/15317)]
* Added Lua wrappers for the Nuke and Ion Cannon. [[#14790](https://github.com/OpenRA/OpenRA/pull/14790)]
* Added additional unit tests for the MiniYaml parser. [[#15157](https://github.com/OpenRA/OpenRA/pull/15157)]
* Added `Radar.Ping` Lua API for scripted maps to trigger radar pings. [[#15359](https://github.com/OpenRA/OpenRA/pull/15359), [#15481](https://github.com/OpenRA/OpenRA/pull/15481)]
* Added support for `wget` as a fallback for `curl` in the build scripts. [[#15351](https://github.com/OpenRA/OpenRA/pull/15351)]
* Added a `PlaceBuildingInit`. [[#15040](https://github.com/OpenRA/OpenRA/pull/15040)]
* Added Engine.SupportDir argument. [[#15514](https://github.com/OpenRA/OpenRA/pull/15514)]
* Fixed launch-game.cmd accepting wrong mod IDs. [[#14831](https://github.com/OpenRA/OpenRA/pull/14831)]
* Fixed crashes caused by partial abstract actor definitions. [[#14859](https://github.com/OpenRA/OpenRA/pull/14859), [#15001](https://github.com/OpenRA/OpenRA/pull/15001)]
* Fixed the utility crashing while updating maps with invalid rules. [[#14948](https://github.com/OpenRA/OpenRA/pull/14948)]
* Fixed Asset Browser not handling multiple files with same name correctly. [[#14249](https://github.com/OpenRA/OpenRA/pull/14249)]
* Fixed projectiles not using `IRulesetLoaded` properly. [[#15064](https://github.com/OpenRA/OpenRA/pull/15064)]
* Fixed `GrantConditionOnTerrain` not accounting for custom layers. [[#14684](https://github.com/OpenRA/OpenRA/pull/14684)]
* Fixed `ShakesOnDeath.Intensity` being used for duration and added `Duration`. [[#15108](https://github.com/OpenRA/OpenRA/pull/15108)]
* Fixed AI interaction with custom layers. [[#14974](https://github.com/OpenRA/OpenRA/pull/14974)]
* Fixed an infinite loop if a helicopter does not define any rearm buildings. [[#14946](https://github.com/OpenRA/OpenRA/pull/14946)]
* Fixed empty groups being displayed in the mission chooser. [[#15031](https://github.com/OpenRA/OpenRA/pull/15031)]
* Fixed carried units not being killed properly when the Carryall is killed. [[#15030](https://github.com/OpenRA/OpenRA/pull/15030)]
* Fixed beacon and reveal times of `NukePower` when `SkipAscent` is true. [[#14286](https://github.com/OpenRA/OpenRA/pull/14286)]
* Fixed the passing of arguments in linux server scripts. [[#15103](https://github.com/OpenRA/OpenRA/pull/15103)]
* Fixed various situations that could cause negative player cash. [[#14424](https://github.com/OpenRA/OpenRA/pull/14424)]
* Fixed the linter hiding errors for maps with custom rules. [[#15252](https://github.com/OpenRA/OpenRA/pull/15252)]
* Fixed units losing their "Moving" status (e.g. for `GrantConditionOnMovement`, animations) under certain conditions. [[#15224](https://github.com/OpenRA/OpenRA/pull/15224)]
* Fixed negative prerequisites being shown in tooltip. [[#15065](https://github.com/OpenRA/OpenRA/pull/15065)]
* Fixed `With*Animation` traits crashing if the actor has more than one `With*SpriteBody` trait. [[#15145](https://github.com/OpenRA/OpenRA/pull/15145)]
* Fixed `LaserZap` beam source not tracking the source muzzle. [[#14988](https://github.com/OpenRA/OpenRA/pull/14988)]
* Fixed the requirement for mods to define a `MapBuildRadius` trait. [[#15366](https://github.com/OpenRA/OpenRA/pull/15366)]
* Fixed the requirement for mods to define a `PowerManager` trait if they don't use power. [[#15365](https://github.com/OpenRA/OpenRA/pull/15365)]
* Fixed the prerequisite lint test not accounting for `LobbyPrerequisiteCheckbox` and other custom traits. [[#15344](https://github.com/OpenRA/OpenRA/pull/15344)]
* Fixed `Explodes` ignoring `DeathTypes` when damaged below the trigger threshold. [[#15382](https://github.com/OpenRA/OpenRA/pull/15382)]
* Fixed `GrantConditionOnBotOwner` not working on player actors. [[#15272](https://github.com/OpenRA/OpenRA/pull/15272)]
* Fixed potential download issues on Windows systems. [[#15519](https://github.com/OpenRA/OpenRA/pull/15519)]
* Fixed several compiler warnings on linux. [[#15558](https://github.com/OpenRA/OpenRA/pull/15558)]
* Fixed `GivesExperienceModifier` not working. [[#15528](https://github.com/OpenRA/OpenRA/pull/15528)]
* Fixed a crash and added a warning on truncated orders. [[#15554](https://github.com/OpenRA/OpenRA/pull/15554)]
* Moved `WormManager` from Mods.D2k to Mods.Common as `ActorSpawnManager`. [[#14349](https://github.com/OpenRA/OpenRA/pull/14349)]
* Moved `AimSequence` from `WithAttackAnimation` to a new `WithAimAnimation`. [[#15140](https://github.com/OpenRA/OpenRA/pull/15140)]
* Moved most of the movement parameters from `Mobile` to new shared `Locomotor` traits on the world actor. [[#14893](https://github.com/OpenRA/OpenRA/pull/14893), [#15115](https://github.com/OpenRA/OpenRA/pull/15115), [#15262](https://github.com/OpenRA/OpenRA/pull/15262)]
* Moved `SupportPowerDecisions` to a single parent node. [[#15263](https://github.com/OpenRA/OpenRA/pull/15263)]
* Moved `WithSpriteTurret.AimSequence` to a dedicated `WithTurretAimAnimation` trait. [[#14846](https://github.com/OpenRA/OpenRA/pull/14846)]
* Changed map editor to load an `EditorPlayer` to avoid loading unnecessary traits. [[#14997](https://github.com/OpenRA/OpenRA/pull/14997), [#15209](https://github.com/OpenRA/OpenRA/pull/15209)]
* Changed `EmitInfantryOnSell` to `SpawnActorsOnSell` and removed the internal `e1` default. [[#15161](https://github.com/OpenRA/OpenRA/pull/15161), [#15171](https://github.com/OpenRA/OpenRA/pull/15171)]
* Changed default damage source on `Explodes` to the actor being destroyed. [[#15304](https://github.com/OpenRA/OpenRA/pull/15304), [#15594](https://github.com/OpenRA/OpenRA/pull/15594)]
* Changed PowerShell requirement to version 3 or higher. [[#15088](https://github.com/OpenRA/OpenRA/pull/15088)]
* Removed some redundant yaml overrides. [[#15269](https://github.com/OpenRA/OpenRA/pull/15269)]
* Removed various bogus/outdated yaml entries across all mods. [[#15253](https://github.com/OpenRA/OpenRA/pull/15253), [#15258](https://github.com/OpenRA/OpenRA/pull/15258)]
* Removed `TileSet.Palette` and the `PaletteFromCurrentTileset` trait. [[#15028](https://github.com/OpenRA/OpenRA/pull/15028)]
* Removed the unused `IsWater` flag. [[#14839](https://github.com/OpenRA/OpenRA/pull/14839)]
* Removed the deprecated `Difficulty` member from MapGlobal (lua). [[#14978](https://github.com/OpenRA/OpenRA/pull/14978)]
* Removed `WithReloadingSpriteTurret` (use conditions instead). [[#14845](https://github.com/OpenRA/OpenRA/pull/14845)]
* Removed hardcoded screen shaking from bridge traits (use `ShakesOnDeath` instead). [[#15108](https://github.com/OpenRA/OpenRA/pull/15108)]
* Removed all remaining internal `.aud` sound defaults from Mods.Common. [[#14892](https://github.com/OpenRA/OpenRA/pull/14892)]
* Removed default corpse sequences from `Parachutable`. [[#15326](https://github.com/OpenRA/OpenRA/pull/15326)]
* Removed pre-20171014 upgrade rules. [[#14949](https://github.com/OpenRA/OpenRA/pull/14949)]
* Removed support for the RA2 .bag file. [[#15037](https://github.com/OpenRA/OpenRA/pull/15037)]
* Removed obsolete `CheckDeathTypes` lint rule. [[#15210](https://github.com/OpenRA/OpenRA/pull/15210)]
* Removed redundant explicit `ScanRadius` parameters. [[#14742](https://github.com/OpenRA/OpenRA/pull/14742)]
* Removed creation of unused irc.log. [[#15428](https://github.com/OpenRA/OpenRA/pull/15428)]
* Removed leftover references to removed ExternalPort from scripts. [[#15458](https://github.com/OpenRA/OpenRA/pull/15458)]
* Improved/de-duplicated/modularized some code in `HackyAI` in preparation for future improvements. [[#14685](https://github.com/OpenRA/OpenRA/pull/14685), [#14889](https://github.com/OpenRA/OpenRA/pull/14889), [#15607](https://github.com/OpenRA/OpenRA/pull/15607), [#15440](https://github.com/OpenRA/OpenRA/pull/15440)]

**Dedicated Server**
-------
* Fixed new player notification not being reported for the first player. [[#15152](https://github.com/OpenRA/OpenRA/pull/15152)]
* Removed broken Server.ExternalPort setting. [[#15003](https://github.com/OpenRA/OpenRA/pull/15003)]

**Packaging**
-------
* Replaced deb packaging with improved cross-distribution AppImages. [[#15086](https://github.com/OpenRA/OpenRA/pull/15086), [#15291](https://github.com/OpenRA/OpenRA/pull/15291), [#15299](https://github.com/OpenRA/OpenRA/pull/15299), [#15316](https://github.com/OpenRA/OpenRA/pull/15316), [#15374](https://github.com/OpenRA/OpenRA/pull/15374), [#15496](https://github.com/OpenRA/OpenRA/pull/15496)]


**Release 20180307**
-------------------------

**General Improvements**
-------

* Fixed an issue that could cause excessive debug log file sizes. [[#14754](https://github.com/OpenRA/OpenRA/pull/14754)]
* Fixed a compatibility issue with mono 5.10 and newer. [[#14871](https://github.com/OpenRA/OpenRA/pull/14871), [#14886](https://github.com/OpenRA/OpenRA/pull/14886)]
* Increased the minimum required mono version to 4.2. [[#14870](https://github.com/OpenRA/OpenRA/pull/14870)]

**Packaging**
-------
* Fixed Windows build scripts to account for [GitHub API changes](https://blog.github.com/2018-02-23-weak-cryptographic-standards-removed/). [[#14855](https://github.com/OpenRA/OpenRA/pull/14855)]

**Release 20180218**
-------------------------

**General Improvements**
-------
* Fixed dead vehicle husks disappearing when a player surrenders. [[#13276](https://github.com/OpenRA/OpenRA/pull/13276), [#14804](https://github.com/OpenRA/OpenRA/pull/14804), [#14780](https://github.com/OpenRA/OpenRA/pull/14780)]
* Fixed helicopters facing the center of a building instead of the position it is targeting. [[#14180](https://github.com/OpenRA/OpenRA/pull/14180)]
* Fixed players retaining their team affiliation when switching to a spectator in the lobby. [[#14213](https://github.com/OpenRA/OpenRA/pull/14213)]
* Fixed "Unit Ready" notification playing when a production structure is sold while waiting to produce a unit. [[#14221](https://github.com/OpenRA/OpenRA/pull/14221)]
* Fixed the "Retry" button not working for failed map downloads. [[#14410](https://github.com/OpenRA/OpenRA/pull/14410)]
* Fixed units and buildings failing to render in some cases when at the edge of the screen. [[#13899](https://github.com/OpenRA/OpenRA/pull/13899), [#14398](https://github.com/OpenRA/OpenRA/pull/14398), [#14473](https://github.com/OpenRA/OpenRA/pull/14473), [#14482](https://github.com/OpenRA/OpenRA/pull/14482), [#14509](https://github.com/OpenRA/OpenRA/pull/14509), [#14626](https://github.com/OpenRA/OpenRA/pull/14626), [#14666](https://github.com/OpenRA/OpenRA/pull/14666), [#14781](https://github.com/OpenRA/OpenRA/pull/14781)]
* Fixed a bug that allowed players to send messages to protected game lobbies. [[#14566](https://github.com/OpenRA/OpenRA/pull/14566)]
* Fixed a crash caused when invalid unicode characters appear in chat. [[#14176](https://github.com/OpenRA/OpenRA/pull/14199)]
* Fixed "Pin to Taskbar" not working on Windows. [[#14435](https://github.com/OpenRA/OpenRA/pull/14435), [#14783](https://github.com/OpenRA/OpenRA/pull/14783)]
* Fixed ingame mod switching not working on macOS 10.13. [[#14246](https://github.com/OpenRA/OpenRA/pull/14246)]
* Fixed server browser not showing compatible games if the engine is launched with an incorrect LaunchPath. [[#14422](https://github.com/OpenRA/OpenRA/pull/14422)]
* Fixed an issue that could allow a player to un-pause a completed game. [[#14778](https://github.com/OpenRA/OpenRA/pull/14778)]
* Fixed UI time displaying in red for queues unaffected by low power. [[#14702](https://github.com/OpenRA/OpenRA/pull/14702)]
* Fixed a crash when the mouse is hovering over a support power when it loses its prerequisites. [[#14650](https://github.com/OpenRA/OpenRA/pull/14650)]
* Added a chat panel to the in-game menu. [[#13408](https://github.com/OpenRA/OpenRA/pull/13408), [#14765](https://github.com/OpenRA/OpenRA/pull/14765)]
* Added hotkeys for the observer Statistics panels. [[#13781](https://github.com/OpenRA/OpenRA/pull/13781), [#14779](https://github.com/OpenRA/OpenRA/pull/14779)]
* Added 'Enable debug commands in replays' option under Advanced settings. [[#13813](https://github.com/OpenRA/OpenRA/pull/13813)]
* Added support for loading replays from sub-directories. [[#13818](https://github.com/OpenRA/OpenRA/pull/13818)]
* Added an outdated version warning to the main menu. [[#14596](https://github.com/OpenRA/OpenRA/pull/14596)]
* Added support for maps and minigames to customize the visible options in the lobby. [[#14359](https://github.com/OpenRA/OpenRA/pull/14359), [#14532](https://github.com/OpenRA/OpenRA/pull/14532)]
* Added a server list tab to the multiplayer lobby. [[#14599](https://github.com/OpenRA/OpenRA/pull/14599)]
* Improved the multiplayer menu UI. [[#14563](https://github.com/OpenRA/OpenRA/pull/14563), [#14571](https://github.com/OpenRA/OpenRA/pull/14571), [#14581](https://github.com/OpenRA/OpenRA/pull/14581), [#14591](https://github.com/OpenRA/OpenRA/pull/14591), [#14610](https://github.com/OpenRA/OpenRA/pull/14610), [#14611](https://github.com/OpenRA/OpenRA/pull/14611), [#14622](https://github.com/OpenRA/OpenRA/pull/14622), [#14627](https://github.com/OpenRA/OpenRA/pull/14627), [#14646](https://github.com/OpenRA/OpenRA/pull/14646)]
* Removed the ingame IRC Global Chat. [[#14496](https://github.com/OpenRA/OpenRA/pull/14496)]
* Improved performance and memory usage. [[#13777](https://github.com/OpenRA/OpenRA/pull/13777), [#13603](https://github.com/OpenRA/OpenRA/pull/13603), [#13797](https://github.com/OpenRA/OpenRA/pull/13797), [#13979](https://github.com/OpenRA/OpenRA/pull/13979), [#14560](https://github.com/OpenRA/OpenRA/pull/14560), [#14043](https://github.com/OpenRA/OpenRA/pull/14043), [#14048](https://github.com/OpenRA/OpenRA/pull/14048), [#14167](https://github.com/OpenRA/OpenRA/pull/14167), [#14374](https://github.com/OpenRA/OpenRA/pull/14374), [#14376](https://github.com/OpenRA/OpenRA/pull/14376), [#14375](https://github.com/OpenRA/OpenRA/pull/14375), [#14437](https://github.com/OpenRA/OpenRA/pull/14437), [#14441](https://github.com/OpenRA/OpenRA/pull/14441), [#14443](https://github.com/OpenRA/OpenRA/pull/14443), [#14444](https://github.com/OpenRA/OpenRA/pull/14444), [#14440](https://github.com/OpenRA/OpenRA/pull/14440), [#14442](https://github.com/OpenRA/OpenRA/pull/14442), [#14439](https://github.com/OpenRA/OpenRA/pull/14439), [#14477](https://github.com/OpenRA/OpenRA/pull/14477), [#14438](https://github.com/OpenRA/OpenRA/pull/14438), [#14436](https://github.com/OpenRA/OpenRA/pull/14436), [#14469](https://github.com/OpenRA/OpenRA/pull/14469), [#14528](https://github.com/OpenRA/OpenRA/pull/14528), [#14524](https://github.com/OpenRA/OpenRA/pull/14524), [#14531](https://github.com/OpenRA/OpenRA/pull/14531), [#14530](https://github.com/OpenRA/OpenRA/pull/14530), [#14513](https://github.com/OpenRA/OpenRA/pull/14513), [#14510](https://github.com/OpenRA/OpenRA/pull/14510), [#14529](https://github.com/OpenRA/OpenRA/pull/14529), [#14525](https://github.com/OpenRA/OpenRA/pull/14525), [#14082](https://github.com/OpenRA/OpenRA/pull/14082)]
* Improved hotkey customization support.  Please note that any custom hotkeys must be reset in the settings. [[#13706](https://github.com/OpenRA/OpenRA/pull/13706), [#13711](https://github.com/OpenRA/OpenRA/pull/13711), [#13966](https://github.com/OpenRA/OpenRA/pull/13966), [#13974](https://github.com/OpenRA/OpenRA/pull/13974), [#14379](https://github.com/OpenRA/OpenRA/pull/14379)]
* Changed all access to web services to use HTTPS. [[#14669](https://github.com/OpenRA/OpenRA/pull/14669)]

**AI Improvements**
-------
* Fixed the AI treating naval units as if they were ground based. [[#13605](https://github.com/OpenRA/OpenRA/pull/13605)]
* Fixed the AI building more structures of certain types than it should. [[#14025](https://github.com/OpenRA/OpenRA/pull/14025)]
* Fixed the AI ignoring the shroud targeting superweapons. [[#14492](https://github.com/OpenRA/OpenRA/pull/14492)]
* Added MCVs to the AI protection logic. [[#14637](https://github.com/OpenRA/OpenRA/pull/14637)]
* Improved "Attack or Flee" decision logic. [[#14466](https://github.com/OpenRA/OpenRA/pull/14466), [#14468](https://github.com/OpenRA/OpenRA/pull/14468)]

**Red Alert**
-------
* Fixed the atomic bomb missile delay and offsets. [[#13874](https://github.com/OpenRA/OpenRA/pull/13874)]
* Fixed naval Transport moving through the (too small) submarine doors of Sub Pens. [[#14098](https://github.com/OpenRA/OpenRA/pull/14098)]
* Fixed unarmed units being able to gain veterancy via crates. [[#14125](https://github.com/OpenRA/OpenRA/pull/14125)]
* Fixed Chronoshifting an actor multiple times overriding the original return location. [[#14155](https://github.com/OpenRA/OpenRA/pull/14155)]
* Fixed Chronoshift being able to target areas outside the map. [[#14200](https://github.com/OpenRA/OpenRA/issues/14200)]
* Fixed Submarines not auto-targeting submerged enemy subs when detected by sensors. [[#14198](https://github.com/OpenRA/OpenRA/pull/14198)]
* Fixed units not auto-targeting revealed mines. [[#14588](https://github.com/OpenRA/OpenRA/pull/14588)]
* Fixed Supply Trucks being able to target Gap Generators, and not Chronospheres. [[#14269](https://github.com/OpenRA/OpenRA/pull/14269)]
* Fixed name of Fake Naval Yard. [[#14299](https://github.com/OpenRA/OpenRA/pull/14299)]
* Fixed Spies using the wrong voice responses for Move and Disguise orders. [[#14322](https://github.com/OpenRA/OpenRA/pull/14322)]
* Fixed various polish issues with tooltips. [[#14371](https://github.com/OpenRA/OpenRA/pull/14371), [#14414](https://github.com/OpenRA/OpenRA/pull/14414), [#14400](https://github.com/OpenRA/OpenRA/pull/14400), [#14540](https://github.com/OpenRA/OpenRA/pull/14540), [#14625](https://github.com/OpenRA/OpenRA/pull/14625)]
* Fixed burnt desert trees using the wrong color palette. [[#14373](https://github.com/OpenRA/OpenRA/pull/14373)]
* Fixed burnt trees appearing white on the minimap. [[#14584](https://github.com/OpenRA/OpenRA/pull/14584)]
* Fixed V2 Rocket Launcher artwork glitches when firing from certain facings. [[#14393](https://github.com/OpenRA/OpenRA/pull/14393)]
* Fixed engineers not being able to capture buildings from certain angles. [[#14539](https://github.com/OpenRA/OpenRA/pull/14539)]
* Fixed Longbow only firing missiles from one side. [[#14579](https://github.com/OpenRA/OpenRA/pull/14579)]
* Fixed civilians not panicking when coming out of a destroyed building. [[#14601](https://github.com/OpenRA/OpenRA/pull/14601)]
* Fixed blocked enemy units being produced when an enemy factory is captured. [[#14220](https://github.com/OpenRA/OpenRA/pull/14220)]
* Fixed mechanics requiring manual targeting for many vehicle types. [[#14663](https://github.com/OpenRA/OpenRA/pull/14663)]
* Added unique GPS indicators for Communications Center and Forward Command. [[#14274](https://github.com/OpenRA/OpenRA/pull/14274)]
* Added "Reinforcements arrived" notification when paratroopers land. [[#14161](https://github.com/OpenRA/OpenRA/pull/14161)]
* Added "Limit ConYard Area", "Kill Bounties", and "Redeployable MCVs" lobby options. [[#14209](https://github.com/OpenRA/OpenRA/pull/14209), [#14417](https://github.com/OpenRA/OpenRA/pull/14417), [#14363](https://github.com/OpenRA/OpenRA/pull/14363), [#14590](https://github.com/OpenRA/OpenRA/pull/14590), [#14567](https://github.com/OpenRA/OpenRA/pull/14567)]
* Added a random visual (only) explosion on Flamethrower death. [[#14107](https://github.com/OpenRA/OpenRA/pull/14107), [#14751](https://github.com/OpenRA/OpenRA/pull/14751)]
* Aded and removed several maps in the default pool. [[#14768](https://github.com/OpenRA/OpenRA/pull/14768)]
* Changed "V2 Rocket" name to "V2 Rocket Launcher". [[#14296](https://github.com/OpenRA/OpenRA/pull/14296)]
* Improved visual explosions when aircraft crash. [[#14106](https://github.com/OpenRA/OpenRA/pull/14106)]
* Campaign Changes:
  * Added Allies 06b mission. [[#14071](https://github.com/OpenRA/OpenRA/pull/14071), [#14631](https://github.com/OpenRA/OpenRA/pull/14631)]
  * Changed faction colors to match the original game. [[#14277](https://github.com/OpenRA/OpenRA/pull/14277)]
  * Fixed "Secure the convoy's path" objective being completed without securing a path on Allies 02. [[#14123](https://github.com/OpenRA/OpenRA/pull/14123)]
  * Fixed several minor issues on Allies 03a and 03b missions. [[#14121](https://github.com/OpenRA/OpenRA/pull/14121)]
  * Fixed General Stavros's run animation and made him take cover when under fire. [[#13787](https://github.com/OpenRA/OpenRA/pull/13787)]
  * Fixed unwinnable game situations in Allies05a. [[#14772](https://github.com/OpenRA/OpenRA/pull/14772)]
  * Added "Real tough guy" difficulty to Allies04. [[#14394](https://github.com/OpenRA/OpenRA/pull/14394)]
  * Added capturing as a possibility for completing the objectives on Soviets06. [[#14776](https://github.com/OpenRA/OpenRA/pull/14776)]
  * The enemy base is now revealed after capturing radar dome in Allies 06a and Soviet 05. [[#14328](https://github.com/OpenRA/OpenRA/pull/14328), [#14329](https://github.com/OpenRA/OpenRA/pull/14329)]
  * General code quality fixes for campaign mission yaml files. [[#14326](https://github.com/OpenRA/OpenRA/pull/14326), [#14386](https://github.com/OpenRA/OpenRA/pull/14386)]
* Other Map Fixes:
  * Fixed small cactus being available in the map editor on temperate and snow terrain. [[#14472](https://github.com/OpenRA/OpenRA/pull/14472)]
  * Added missing red wall tiles to Interior tileset. [[#13793](https://github.com/OpenRA/OpenRA/pull/13793)]
  * Fixed some bridge tiles being categorized as road tiles. [[#14132](https://github.com/OpenRA/OpenRA/pull/14132)]
  * Fixed tile errors on several maps. [[#14127](https://github.com/OpenRA/OpenRA/pull/14127), [#14128](https://github.com/OpenRA/OpenRA/pull/14128), [#14318](https://github.com/OpenRA/OpenRA/pull/14318)]
  * Fixed various issues with custom minigames. [[#13845](https://github.com/OpenRA/OpenRA/pull/13845), [#14377](https://github.com/OpenRA/OpenRA/pull/14377), [#14353](https://github.com/OpenRA/OpenRA/pull/14353)]
  * Fixed outdated weapon definitions on maps Monster Tank Madness and Survival 02. [[#14317](https://github.com/OpenRA/OpenRA/pull/14317)]
  * Fixed waypoints on Survival 01 and Evacuation, which also fixed the latter not ending. [[#14452](https://github.com/OpenRA/OpenRA/pull/14452)]
* Balancing:
  * All unit health and damage amounts have been scaled by 100 to reduce calculation errors. [[#14301](https://github.com/OpenRA/OpenRA/pull/14301), [#14651](https://github.com/OpenRA/OpenRA/pull/14651)]
  * Reduced damage to structures from exploding barrels. [[#14314](https://github.com/OpenRA/OpenRA/pull/14314)]
  * Units will no longer target units revealed by the GPS Satellite. [[#14117](https://github.com/OpenRA/OpenRA/pull/14117)]
  * Disabled Tesla Coils no longer detect stealthed units. [[#14370](https://github.com/OpenRA/OpenRA/pull/14370)]
  * Gunboat and Submarine are now available at Low tech level. [[#14188](https://github.com/OpenRA/OpenRA/pull/14188)]
  * Improved Soviet faction crate bonuses to match Allies. [[#14204](https://github.com/OpenRA/OpenRA/pull/14204)]
  * Reduced Pillbox damage versus light armor. [[#14244](https://github.com/OpenRA/OpenRA/pull/14244)]
  * Light Tank damage versus wood increased by 10%. Reload delay reduced from 22 to 21. [[#14471](https://github.com/OpenRA/OpenRA/pull/14471)]
  * Minimum range of `Artillery` and `V2 Rocket Launcher` increased to 4 cells. [[#14471](https://github.com/OpenRA/OpenRA/pull/14471), [#14753](https://github.com/OpenRA/OpenRA/pull/14753)]
  * Grenadiers now always expode on death but with reduced damage. [[#14471](https://github.com/OpenRA/OpenRA/pull/14471)]
  * Pillbox and Camo Pillbox power consumption increased to 20 from 15. [[#14471](https://github.com/OpenRA/OpenRA/pull/14471)]
  * Fake Building destruction threshold improved from 90% to 70%. [[#14471](https://github.com/OpenRA/OpenRA/pull/14471)]
  * MiG damage versus heavy increased by 15%. HP increased to 75 from 70. [[#14471](https://github.com/OpenRA/OpenRA/pull/14471)]
  * Cruiser and Missile Sub range increased from 16 cells to 20. [[#14471](https://github.com/OpenRA/OpenRA/pull/14471)]
  * Cruiser inaccuracy decreased from 2c938 to 1c938. [[#14471](https://github.com/OpenRA/OpenRA/pull/14471)]
  * Missile Sub inaccuracy reduced by 80%. [[#14471](https://github.com/OpenRA/OpenRA/pull/14471)]
  * Depth Charge speed increased from 85 to 125. [[#14471](https://github.com/OpenRA/OpenRA/pull/14471)]
  * Submarine vision increased to 8 cells. [[#14471](https://github.com/OpenRA/OpenRA/pull/14471)]

**Tiberian Dawn**
-------
* Fixed unit pathability of "north-facing" cliffs on tilesets other than desert. [[#14413](https://github.com/OpenRA/OpenRA/pull/14413)]
* Fixed Rocket Launcher turret artwork glitches when turning while aiming. [[#14425](https://github.com/OpenRA/OpenRA/pull/14425)]
* Fixed dead trees appearing white on the minimap. [[#14584](https://github.com/OpenRA/OpenRA/pull/14584)]
* Fixed incorrect dead tree artwork for `t08`. [[#14369](https://github.com/OpenRA/OpenRA/pull/14369)]
* Fixed dead tree `t09` availability in the map editor. [[#14372](https://github.com/OpenRA/OpenRA/pull/14372)]
* Fixed Orca and APCs only firing from one barrel/side. [[#14579](https://github.com/OpenRA/OpenRA/pull/14579)]
* Added the nuclear missile smoke animation to the Temple of Nod. [[#13874](https://github.com/OpenRA/OpenRA/pull/13874)]
* Added "Limit ConYard Area" and "Redeployable MCVs" lobby options. [[#14209](https://github.com/OpenRA/OpenRA/pull/14209), [#14567](https://github.com/OpenRA/OpenRA/pull/14567)]
* Removed helicopter "Return to base" hotkey. [[#14649](https://github.com/OpenRA/OpenRA/pull/14649), [#14730](https://github.com/OpenRA/OpenRA/pull/14730)]
* Campaign Changes:
  * Fixed GDI07 secondary objective description. [[#14344](https://github.com/OpenRA/OpenRA/pull/14344)]
  * Fixed Chinooks not being removed in Nod04b. [[#14593](https://github.com/OpenRA/OpenRA/pull/14593)]
  * Fixed Chinook unloading mid-air and not being removed in Nod05. [[#14617](https://github.com/OpenRA/OpenRA/pull/14617)]
  * Fixed GDI base being on low power in Nod05. [[#14617](https://github.com/OpenRA/OpenRA/pull/14617)]
  * Fixed reinforcements in Nod06a not playing a notification. [[#14354](https://github.com/OpenRA/OpenRA/pull/14354)]
  * Removed enemy airstrike from Normal difficulty on Nod06a. [[#14343](https://github.com/OpenRA/OpenRA/pull/14343)]
* Balance Changes:
  * Advanced base defenses and Communcation Center / Temple of Nod no longer detect stealth while low power. [[#14368](https://github.com/OpenRA/OpenRA/pull/14368)]
  * All unit health and damage amounts have been scaled by 100 to reduce calculation errors. [[#14448](https://github.com/OpenRA/OpenRA/pull/14448), [#14651](https://github.com/OpenRA/OpenRA/pull/14651)]
  * Reduced the value of civilians to 10 to avoid too high XP awards. [[#14630](https://github.com/OpenRA/OpenRA/pull/14630)]
  * Decreased the damage of APCs and increased the health of Obelisks. [[#14728](https://github.com/OpenRA/OpenRA/pull/14728)]
  * Increased build time of APCs. [[#14829](https://github.com/OpenRA/OpenRA/pull/14829)]

**Dune 2000**
-------
* Fixed MCV and Harvester being able to gain veterancy via crates. [[#14125](https://github.com/OpenRA/OpenRA/pull/14125)]
* Fixed terrain types of tile 1060 (dead sandworm) and tile 401. [[#14456](https://github.com/OpenRA/OpenRA/pull/14456), [#14430](https://github.com/OpenRA/OpenRA/pull/14430)]
* Fixed positions of the refinery smoke animation and hi-tech factory. [[#14430](https://github.com/OpenRA/OpenRA/pull/14430)]
* Fixed a crash when maps remove the `FreeActorWithDelivery` trait from refineries. [[#14545](https://github.com/OpenRA/OpenRA/pull/14545)]
* Fixed incorrect carryall-pickup indicator position. [[#14585](https://github.com/OpenRA/OpenRA/pull/14585)]
* Fixed missing Harkonnen palace death hand launch animation. [[#13874](https://github.com/OpenRA/OpenRA/pull/13874)]
* Fixed incorrect background for the in-game client tooltip. [[#14628](https://github.com/OpenRA/OpenRA/pull/14628)]
* Fixed missing production progress bar on the High-tech Factory. [[#14682](https://github.com/OpenRA/OpenRA/pull/14682)]
* Fixed Death Hand missiles spawning at palaces of other factions. [[#14722](https://github.com/OpenRA/OpenRA/pull/14722), [#14793](https://github.com/OpenRA/OpenRA/pull/14793), [#14826](https://github.com/OpenRA/OpenRA/pull/14826)]
* Fixed Fremen and Saboteurs spawning at Harkonnen and Corrino palaces. [[#14722](https://github.com/OpenRA/OpenRA/pull/14722), [#14793](https://github.com/OpenRA/OpenRA/pull/14793), [#14826](https://github.com/OpenRA/OpenRA/pull/14826)]
* Fixed walls being visible through through the fog of war. [[#14683](https://github.com/OpenRA/OpenRA/pull/14683)]
* Improved destroyed vehicle tooltips. [[#14401](https://github.com/OpenRA/OpenRA/pull/14401)]
* Improved selection box sizes for several buildings. [[#14405](https://github.com/OpenRA/OpenRA/pull/14405)]
* Added support for 3 more game disc versions to from-CD installer. [[#14446](https://github.com/OpenRA/OpenRA/pull/14446)]
* Added devastator self destruct upon deployment. [[#13884](https://github.com/OpenRA/OpenRA/pull/13884), [#14137](https://github.com/OpenRA/OpenRA/pull/14137)]
* Added additional maps from the original game. [[#14512](https://github.com/OpenRA/OpenRA/pull/14512), [#14514](https://github.com/OpenRA/OpenRA/pull/14514), [#14515](https://github.com/OpenRA/OpenRA/pull/14515), [#14516](https://github.com/OpenRA/OpenRA/pull/14516), [#14517](https://github.com/OpenRA/OpenRA/pull/14517), [#14518](https://github.com/OpenRA/OpenRA/pull/14518), [#14519](https://github.com/OpenRA/OpenRA/pull/14519), [#14520](https://github.com/OpenRA/OpenRA/pull/14520), [#14521](https://github.com/OpenRA/OpenRA/pull/14521), [#14522](https://github.com/OpenRA/OpenRA/pull/14522)]
* Added `PrimaryBuilding` support to palaces. [[#14661](https://github.com/OpenRA/OpenRA/pull/14661)]
* Removed most cloak/uncloak sounds to match original D2k. [[#13872](https://github.com/OpenRA/OpenRA/pull/13872)]
* Removed "Mission Aborted" sound when leaving a game. [[#14677](https://github.com/OpenRA/OpenRA/pull/14677)]
* Campaign Changes:
  * Added global script for campaign missions and fixed a few mission script bugs. [[#13592](https://github.com/OpenRA/OpenRA/pull/13592)]
  * Fixed faction colors in missions and on shellmap. [[#13655](https://github.com/OpenRA/OpenRA/pull/13655)]
  * Finished implementing Harkonnen campaign (added missions Harkonnen 5, 6a, 6b, 7, 8, 9a and 9b). [[#14164](https://github.com/OpenRA/OpenRA/pull/14164), [#14288](https://github.com/OpenRA/OpenRA/pull/14288), [#14388](https://github.com/OpenRA/OpenRA/pull/14388), [#14457](https://github.com/OpenRA/OpenRA/pull/14457), [#14458](https://github.com/OpenRA/OpenRA/pull/14458), [#14459](https://github.com/OpenRA/OpenRA/pull/14459), [#14426](https://github.com/OpenRA/OpenRA/pull/14426), [#14429](https://github.com/OpenRA/OpenRA/pull/14429), [#14427](https://github.com/OpenRA/OpenRA/pull/14427), [#14434](https://github.com/OpenRA/OpenRA/pull/14434), [#14658](https://github.com/OpenRA/OpenRA/pull/14658), [#14678](https://github.com/OpenRA/OpenRA/pull/14678), [#14786](https://github.com/OpenRA/OpenRA/pull/14786)]
  * Improved AI super weapon targeting on Harkonnen missions 7, 8, 9a and 9b. [[#14607](https://github.com/OpenRA/OpenRA/pull/14607)]
  * Changes tooltips to match the original game. [[#14403](https://github.com/OpenRA/OpenRA/pull/14403)]
* Balance Changes:
  * Building upgrades no longer require a Construction Yard. [[#14433](https://github.com/OpenRA/OpenRA/pull/14433), [#14700](https://github.com/OpenRA/OpenRA/pull/14700), [#14701](https://github.com/OpenRA/OpenRA/pull/14701)]
  * All unit health and damage amounts have been scaled by 10 to reduce calculation errors. [[#14461](https://github.com/OpenRA/OpenRA/pull/14461), [#14651](https://github.com/OpenRA/OpenRA/pull/14651)]
  * Fixed incorrect armor type definitions for several structures. [[#14690](https://github.com/OpenRA/OpenRA/pull/14690)]

**Engine/Modding**
-------
* Fixed an AI crashes when a faction does not define a deployable MCV actor. [[#13886](https://github.com/OpenRA/OpenRA/pull/13886), [#14205](https://github.com/OpenRA/OpenRA/pull/14205)]
* Fixed incorrect height offsets in custom terrain layers on RectangularIsometric mods. [[#14038](https://github.com/OpenRA/OpenRA/pull/14038)]
* Fixed default/idle animation not always resuming after a custom animation. [[#13745](https://github.com/OpenRA/OpenRA/pull/13745)]
* Fixed `WithShadow` making the whole actor invisible when disabled. [[#13952](https://github.com/OpenRA/OpenRA/pull/13952)]
* Fixed SHP(TS) sprites starting with an empty frame not getting loaded. [[#13882](https://github.com/OpenRA/OpenRA/pull/13882)]
* Fixed a crash when `Cargo` was defined on an actor without a `ConditionManager` trait. [[#14113](https://github.com/OpenRA/OpenRA/pull/14113)]
* Fixed a map editor crash when the map contains an invisible actor. [[#14122](https://github.com/OpenRA/OpenRA/pull/14122)]
* Fixed `AttackMove` ignoring `Mobile`'s `MoveIntoShroud` property. [[#13935](https://github.com/OpenRA/OpenRA/pull/13935)]
* Fixed the `Refund` tooltip appearing when the `Sellable` trait is disabled. [[#14285](https://github.com/OpenRA/OpenRA/pull/14285)]
* Fixed a crash when a yaml file contains multiple definitions of the same node. [[#14090](https://github.com/OpenRA/OpenRA/pull/14090)]
* Fixed an issue that could prevent mouseover actions from working properly with custom UI layouts. [[#14418](https://github.com/OpenRA/OpenRA/pull/14418)]
* Fixed `PassengerConditions` not being granted for `InitialUnits`. [[#14485](https://github.com/OpenRA/OpenRA/pull/14485)]
* Fixed crash when `GrantConditionOnPrerequisite` is defined on the player. [[#14568](https://github.com/OpenRA/OpenRA/pull/14568)]
* Fixed `WithProductionDoorOverlay` not disappearing during transform animations. [[#14546](https://github.com/OpenRA/OpenRA/pull/14546)]
* Fixed the command bar stance selector not updating when stances are changed using Lua. [[#14421](https://github.com/OpenRA/OpenRA/pull/14421)]
* Fixed in-game text overlays not changing color when owner changed through lua script. [[#14391](https://github.com/OpenRA/OpenRA/pull/14391)]
* Fixed the map importer failing to import newlines in briefings. [[#14503](https://github.com/OpenRA/OpenRA/pull/14503)]
* Added chat commands to toggle visualization overlays. [[#13328](https://github.com/OpenRA/OpenRA/pull/13328)]
* Added support for restricting production `Exit`s to specific production types. [[#14098](https://github.com/OpenRA/OpenRA/pull/14098), [#14508](https://github.com/OpenRA/OpenRA/pull/14508), [#14605](https://github.com/OpenRA/OpenRA/pull/14605)]
* Added `InitialDelay` to `CashTrickler` and added `CashTricklerBar` trait. [[#14026](https://github.com/OpenRA/OpenRA/pull/14026)]
* Added `ValidStances`, `TargetTypes`, and `RevealDisguiseType` `Move` to `Disguise` trait. [[#14236](https://github.com/OpenRA/OpenRA/pull/14236)]
* Added support for multiple `(External)Capturable` types. [[#14230](https://github.com/OpenRA/OpenRA/pull/14230)]
* Added support for custom sell cursors. [[#14364](https://github.com/OpenRA/OpenRA/pull/14364)]
* Added `Railgun` projectile type. [[#13463](https://github.com/OpenRA/OpenRA/pull/13463)]
* Added support for playing sound on delivered/accepted donation and playing animation on receiving actor. [[#13717](https://github.com/OpenRA/OpenRA/pull/13717)]
* Added support for disabling adjacency on the `Building` trait. [[#13845](https://github.com/OpenRA/OpenRA/pull/13845)]
* Added support for per-burst weapon delays, and renamed `BurstDelay` to `BurstDelays`. [[#13684](https://github.com/OpenRA/OpenRA/pull/13684)]
* Added more `RevealDisguiseOn` types and unhardcoded some events. [[#13639](https://github.com/OpenRA/OpenRA/pull/13639)]
* Added support for by-passing resource storage and directly adding resources to cash balance. [[#13800](https://github.com/OpenRA/OpenRA/pull/13800)]
* Added `VTOL`, `TakeOffOnResupply` and `TakeOffOnCreation` to `Aircraft`. [[#13865](https://github.com/OpenRA/OpenRA/pull/13865)]
* Added `ShowTicks` to `InfiltrateForCash`. [[#14361](https://github.com/OpenRA/OpenRA/pull/14361)]
* Added `DeliversExperience` and `AcceptsDeliveredExperience` traits ("Generals pilot logic"). [[#13623](https://github.com/OpenRA/OpenRA/pull/13623)]
* Added `StartSequence` and `EndSequence` fields to `WithRepairOverlay`. [[#13940](https://github.com/OpenRA/OpenRA/pull/13940)]
* Added support for a percentual chance to play the `ImpactSound` of a `CreateEffectWarhead`. [[#14089](https://github.com/OpenRA/OpenRA/pull/14089)]
* Added check for invalid default gamespeed when loading mod or map rules. [[#14149](https://github.com/OpenRA/OpenRA/pull/14149)]
* Added support for disabling display the time display in the production palette. [[#14268](https://github.com/OpenRA/OpenRA/pull/14268)]
* Added `ShowTicks` to `Sellable`. [[#14287](https://github.com/OpenRA/OpenRA/pull/14287)]
* Added a `GrantConditionOnAttack` trait. [[#13736](https://github.com/OpenRA/OpenRA/pull/13736)]
* Added `CaptureTypes` filter to `TransformOnCapture`. [[#13523](https://github.com/OpenRA/OpenRA/pull/13523)]
* Added `ReloadAmmoPool` and refactored the way that limited ammunition works. [[#13538](https://github.com/OpenRA/OpenRA/pull/13538), [#14556](https://github.com/OpenRA/OpenRA/pull/14556)]
* Added a temporary `RenderBeforeBuildComplete` option to `WithIdleOverlay` to force the overlay to display during make animations. [[#14271](https://github.com/OpenRA/OpenRA/pull/14271)]
* Added `RequiresBuildableArea` trait and `AreaTypes` filter on both `GivesBuildableArea` and `RequiresBuildableArea`. [[#13641](https://github.com/OpenRA/OpenRA/pull/13641)]
* Added actor `EffectiveOwner` property to the Lua API. [[#14454](https://github.com/OpenRA/OpenRA/pull/14454)]
* Added `Types` support to the `InfiltrateFor*` traits. [[#14311](https://github.com/OpenRA/OpenRA/pull/14311)]
* Added `/kill` and `/dispose` developer chat commands. [[#14291](https://github.com/OpenRA/OpenRA/pull/14291), [#14705](https://github.com/OpenRA/OpenRA/pull/14705)]
* Added condition support to many more traits. [[#13010](https://github.com/OpenRA/OpenRA/pull/13010), [#13386](https://github.com/OpenRA/OpenRA/pull/13386), [#13434](https://github.com/OpenRA/OpenRA/pull/13434), [#13516](https://github.com/OpenRA/OpenRA/pull/13516), [#13811](https://github.com/OpenRA/OpenRA/pull/13811), [#13842](https://github.com/OpenRA/OpenRA/pull/13842), [#13854](https://github.com/OpenRA/OpenRA/pull/13854), [#14059](https://github.com/OpenRA/OpenRA/pull/14059), [#14363](https://github.com/OpenRA/OpenRA/pull/14363), [#14383](https://github.com/OpenRA/OpenRA/pull/14383), [#14387](https://github.com/OpenRA/OpenRA/pull/14387), [#14567](https://github.com/OpenRA/OpenRA/pull/14567), [#14507](https://github.com/OpenRA/OpenRA/pull/14507), [#14574](https://github.com/OpenRA/OpenRA/pull/14574)]
* Added a player stance filter to `AppearsOnRadar`. [[#13386](https://github.com/OpenRA/OpenRA/pull/13386)]
* Added support for mods that don't define a `ResourceLayer`. [[#14088](https://github.com/OpenRA/OpenRA/pull/14088)]
* Added support for custom generic stance prefixes on `Tooltip`. [[#14404](https://github.com/OpenRA/OpenRA/pull/14404)]
* Added support for customizing `RallyPoint` cursor and indicator artwork. [[#14266](https://github.com/OpenRA/OpenRA/pull/14266), [#14267](https://github.com/OpenRA/OpenRA/pull/14267)]
* Added support for defining `ProvidesPrerequisite` on the player actor. [[#14428](https://github.com/OpenRA/OpenRA/pull/14428)]
* Added `PrimaryBuilding` support to `ProduceActorPower`. [[#14661](https://github.com/OpenRA/OpenRA/pull/14661)]
* Improved behaviour of the `Move` activity. [[#13749](https://github.com/OpenRA/OpenRA/pull/13749)]
* Improved behaviour of `AttackFrontal`'s `FacingTolerance` property. [[#13530](https://github.com/OpenRA/OpenRA/pull/13530), [#13794](https://github.com/OpenRA/OpenRA/pull/13794)]
* Improved behaviour of scripted transports when the desired landing zone is blocked. [[#13785](https://github.com/OpenRA/OpenRA/pull/13785)]
* Improved error messages when traits reference invalid weapons. [[#14111](https://github.com/OpenRA/OpenRA/pull/14111)]
* Changed `Land` activity to support landing mid-air. [[#13701](https://github.com/OpenRA/OpenRA/pull/13701)]
* Changed `Burst: 1` weapons to cycle through all defined muzzle points. [[#14579](https://github.com/OpenRA/OpenRA/pull/14579)]
* Changed remaining uses of seconds in support power times (now specified in ticks). [[#14366](https://github.com/OpenRA/OpenRA/pull/14366)]
* Changed `--check-yaml` utility command / `make test` to not check custom maps by default. [[#14136](https://github.com/OpenRA/OpenRA/pull/14136)]
* Changed macOS builds to 64 bit and updated SDL2 dependency. [[#14378](https://github.com/OpenRA/OpenRA/pull/14378)]
* Refactored order interaction with targets. [[#13995](https://github.com/OpenRA/OpenRA/pull/13995), [#14189](https://github.com/OpenRA/OpenRA/pull/14189), [#14295](https://github.com/OpenRA/OpenRA/pull/14295), [#14537](https://github.com/OpenRA/OpenRA/pull/14537), [#14561](https://github.com/OpenRA/OpenRA/pull/14561), [#14558](https://github.com/OpenRA/OpenRA/pull/14558), [#14608](https://github.com/OpenRA/OpenRA/pull/14608), [#14619](https://github.com/OpenRA/OpenRA/pull/14619), [#14748](https://github.com/OpenRA/OpenRA/pull/14748)]
* Refactored GPS dot code. [[#14117](https://github.com/OpenRA/OpenRA/pull/14117), [#14764](https://github.com/OpenRA/OpenRA/pull/14764)]
* Refactored power-related traits. [[#13998](https://github.com/OpenRA/OpenRA/pull/13998), [#14416](https://github.com/OpenRA/OpenRA/pull/14416)]
* Removed `PlayerPaletteFromCurrentTileset` trait. [[#13944](https://github.com/OpenRA/OpenRA/pull/13944)]
* Removed `Actor.IsDisabled` checks in favor of `IsTraitPaused` or `IsTraitDisabled` checks. [[#14202](https://github.com/OpenRA/OpenRA/pull/14202), [#14387](https://github.com/OpenRA/OpenRA/pull/14387), [#14562](https://github.com/OpenRA/OpenRA/pull/14562)]
* Replaced the `Mobile.OnRails` flag used by the TD Gunboat with dedicated traits. [[#13635](https://github.com/OpenRA/OpenRA/pull/13635)]
* Replaced `CanPowerDown` with a more general `ToggleConditionOnOrder` trait. [[#14583](https://github.com/OpenRA/OpenRA/pull/14583)]
* Renamed `WithTurretedSpriteBody` to `WithEmbeddedTurretSpriteBody`. [[#14023](https://github.com/OpenRA/OpenRA/pull/14023)]

**Release 20171014**
-------------------------

**General Improvements**
-------------------------
* Fixed an issue that could prevent infantry from moving into range to attack a target. [[#13620](https://github.com/OpenRA/OpenRA/pull/13620)]
* Fixed issues with unit pathfinding when moving to a repair depot rally point. [[#13093](https://github.com/OpenRA/OpenRA/pull/13093)]
* Fixed issues with Harvester resource claim logic. [[#13646](https://github.com/OpenRA/OpenRA/pull/13646)]
* Fixed faction-specific support powers not being enabled by the "Build Everything" cheat. [[#12859](https://github.com/OpenRA/OpenRA/pull/12859), [#14042](https://github.com/OpenRA/OpenRA/pull/14042)]
* Fixed several issues with queued unit orders. [[#13508](https://github.com/OpenRA/OpenRA/pull/13508), [#13528](https://github.com/OpenRA/OpenRA/pull/13528), [#13714](https://github.com/OpenRA/OpenRA/pull/13714), [#13715](https://github.com/OpenRA/OpenRA/pull/13715), [#13830](https://github.com/OpenRA/OpenRA/pull/13830)]
* Fixed a visual gitch when using the repair cursor on damaged units. [[#13181](https://github.com/OpenRA/OpenRA/pull/13181)]
* Fixed several issues with mouse and hotkey scrolling. [[#13096](https://github.com/OpenRA/OpenRA/pull/13096), [#13115](https://github.com/OpenRA/OpenRA/pull/13115), [#13310](https://github.com/OpenRA/OpenRA/pull/13310), [#13812](https://github.com/OpenRA/OpenRA/pull/13812)]
* Fixed duplicated AI names when multiple of the same type are in a game. [[#13232](https://github.com/OpenRA/OpenRA/pull/13232)]
* Fixed an issue that could prevent the "quick install" assets from being extracted on non-english locales. [[#13573](https://github.com/OpenRA/OpenRA/pull/13573)]
* Fixed multiplayer games starting automatically with only one player when the game admin switches to a spectator slot. [[#13271](https://github.com/OpenRA/OpenRA/pull/13271)]
* Fixed an issue that could reset a player's color when switching slots in the lobby. [[#13201](https://github.com/OpenRA/OpenRA/pull/13201)]
* Fixed the screenshot hotkey not working in menus. [[#13186](https://github.com/OpenRA/OpenRA/pull/13186)]
* Fixed "Connection Failed" errors when connecting to a server hosting a map with invalid custom rules. [[#12976](https://github.com/OpenRA/OpenRA/pull/12976)]
* Fixed several issues with the global chat UI and behaviour. [[#12971](https://github.com/OpenRA/OpenRA/pull/12971), [#13185](https://github.com/OpenRA/OpenRA/pull/13185), [#14072](https://github.com/OpenRA/OpenRA/pull/14072)]
* Fixed inconsistent message prefixes for system messages in the game chat. [[#12974](https://github.com/OpenRA/OpenRA/pull/12974)]
* Fixed several visual glitches related to tooltips. [[#13005](https://github.com/OpenRA/OpenRA/pull/13005), [#13365](https://github.com/OpenRA/OpenRA/pull/13365), [#13409](https://github.com/OpenRA/OpenRA/pull/13409), [#13541](https://github.com/OpenRA/OpenRA/pull/13541), [#13602](https://github.com/OpenRA/OpenRA/pull/13602)]
* Fixed not being able to launch a mod after installing the required content. [[#13665](https://github.com/OpenRA/OpenRA/pull/13665)]
* Fixed a crash in the lobby if a player quits while the client tooltip is active. [[#13757](https://github.com/OpenRA/OpenRA/pull/13757)]
* Fixed display of non-english audio device names in the settings menu. [[#13621](https://github.com/OpenRA/OpenRA/pull/13621)]
* Fixed mousewheel scrolling issues with dropdowns. [[#13921](https://github.com/OpenRA/OpenRA/pull/13921)]
* Added character limit of 2500 to chat. [[#14166](https://github.com/OpenRA/OpenRA/pull/14166)]
* Added detection of LAN games to the multiplayer server list. [[#13132](https://github.com/OpenRA/OpenRA/pull/13132), [#13351](https://github.com/OpenRA/OpenRA/pull/13351), [#13824](https://github.com/OpenRA/OpenRA/pull/13824)]
* Added support for game admins changing the Team and Spawn of other players. [[#13002](https://github.com/OpenRA/OpenRA/pull/13002)]
* Added a new 'Scroll-zoom Modifier' option `None` for simpler/faster zooming. [[#13066](https://github.com/OpenRA/OpenRA/pull/13066)]
* Added new tooltips to the spectator production statistics. [[#13007](https://github.com/OpenRA/OpenRA/pull/13007)]
* Added the ability to install maps from the replay browser. [[#13233](https://github.com/OpenRA/OpenRA/pull/13233)]
* Added a `ViewportEdgeScrollMargin` settings entry to improve use on touch screens. [[#13815](https://github.com/OpenRA/OpenRA/pull/13815)]
* Improved the ordering of games in the multiplayer server list. [[#12973](https://github.com/OpenRA/OpenRA/pull/12973), [#13413](https://github.com/OpenRA/OpenRA/pull/13413)]
* Improved in-game performance and memory usage. [[#13461](https://github.com/OpenRA/OpenRA/pull/13461), [#13485](https://github.com/OpenRA/OpenRA/pull/13485), [#13502](https://github.com/OpenRA/OpenRA/pull/13502), [#13521](https://github.com/OpenRA/OpenRA/pull/13521), [#13527](https://github.com/OpenRA/OpenRA/pull/13527), [#13535](https://github.com/OpenRA/OpenRA/pull/13535), [#14017](https://github.com/OpenRA/OpenRA/pull/14017)]
* Changed default observer/replay setting to 'All players' if shroud is disabled. [[#13927](https://github.com/OpenRA/OpenRA/pull/13927)]
* Replaced the in-game mod chooser with OS-level shortcuts for each game. [[#13049](https://github.com/OpenRA/OpenRA/pull/13049), [#13133](https://github.com/OpenRA/OpenRA/pull/13133), [#13172](https://github.com/OpenRA/OpenRA/pull/13172), [#13380](https://github.com/OpenRA/OpenRA/pull/13380)]

**Gameplay Improvements**
-------------------------
* Added a unit command bar with buttons to issue common commands and change unit stances. [[#13263](https://github.com/OpenRA/OpenRA/pull/13263), [#13488](https://github.com/OpenRA/OpenRA/pull/13488), [#13548](https://github.com/OpenRA/OpenRA/pull/13548), [#13552](https://github.com/OpenRA/OpenRA/pull/13552), [#13593](https://github.com/OpenRA/OpenRA/pull/13593), [#13700](https://github.com/OpenRA/OpenRA/pull/13700), [#13782](https://github.com/OpenRA/OpenRA/pull/13782), [#13807](https://github.com/OpenRA/OpenRA/pull/13807), [#13834](https://github.com/OpenRA/OpenRA/pull/13834), [#14007](https://github.com/OpenRA/OpenRA/pull/14007), [#14074](https://github.com/OpenRA/OpenRA/pull/14074)]
* Improved unit targeting and damage calculations to account for the physical size of buildings. [[#13196](https://github.com/OpenRA/OpenRA/pull/13196), [#13314](https://github.com/OpenRA/OpenRA/pull/13314), [#13340](https://github.com/OpenRA/OpenRA/pull/13340), [#13448](https://github.com/OpenRA/OpenRA/pull/13448), [#13460](https://github.com/OpenRA/OpenRA/pull/13460), [#13495](https://github.com/OpenRA/OpenRA/pull/13495), [#13497](https://github.com/OpenRA/OpenRA/pull/13497), [#13529](https://github.com/OpenRA/OpenRA/pull/13529), [#13553](https://github.com/OpenRA/OpenRA/pull/13553), [#13561](https://github.com/OpenRA/OpenRA/pull/13561), [#13563](https://github.com/OpenRA/OpenRA/pull/13563), [#13672](https://github.com/OpenRA/OpenRA/pull/13672), [#13693](https://github.com/OpenRA/OpenRA/pull/13693), [#13738](https://github.com/OpenRA/OpenRA/pull/13738), [#13758](https://github.com/OpenRA/OpenRA/pull/13758), [#13961](https://github.com/OpenRA/OpenRA/pull/13961), [#13990](https://github.com/OpenRA/OpenRA/pull/13990), [#14058](https://github.com/OpenRA/OpenRA/pull/14058)]
  * Units will now fire at multiple locations on most structures.
  * Units that enter structures (commandos, spies, etc) no longer have to run to the middle of large structures.
* Added "Assault Move" modifier (Ctrl) to attack move. [[#14010](https://github.com/OpenRA/OpenRA/pull/14010), [#14070](https://github.com/OpenRA/OpenRA/pull/14070)]
* Changed the "Defend" stance to no longer automatically target non-combat structures. [[#13520](https://github.com/OpenRA/OpenRA/pull/13520), [#13542](https://github.com/OpenRA/OpenRA/pull/13542), [#14119](https://github.com/OpenRA/OpenRA/pull/14119)]

**Red Alert**
-------------------------
* Fixed Rush AI building too many airfields and helipads. [[#13500](https://github.com/OpenRA/OpenRA/pull/13500)]
* Fixed bots being enabled on Poland Raid (they were supposed to be disabled for performance reasons). [[#13696](https://github.com/OpenRA/OpenRA/pull/13696)]
* Fixed ship wakes not animating. [[#13627](https://github.com/OpenRA/OpenRA/pull/13627)]
* Fixed some pixels on Longbow and Chinook sprites not being remapped. [[#13640](https://github.com/OpenRA/OpenRA/pull/13640)]
* Fixed helicopters not travelling to the closes helipad to reload. [[#13178](https://github.com/OpenRA/OpenRA/pull/13178)]
* Fixed the repair cursor not working for ships. [[#13104](https://github.com/OpenRA/OpenRA/pull/13104)]
* Fixed some code workarounds in allies05a. [[#12896](https://github.com/OpenRA/OpenRA/pull/12896)]
* Fixed black tile on template 438 of the desert tileset in the map editor. [[#13622](https://github.com/OpenRA/OpenRA/pull/13622)]
* Fixed supply trucks being selected by the "Select all combat units" hotkey. [[#13668](https://github.com/OpenRA/OpenRA/pull/13668)]
* Fixed the Aftermath expansion disc detection on Linux. [[#13760](https://github.com/OpenRA/OpenRA/pull/13760)]
* Fixed incorrect SAM Site firing offset. [[#13808](https://github.com/OpenRA/OpenRA/pull/13808)]
* Fixed incorrect APC and Jeep muzzle offsets. [[#13957](https://github.com/OpenRA/OpenRA/pull/13957)]
* Fixed editor category of interior tile 384 (wall corner). [[#13792](https://github.com/OpenRA/OpenRA/pull/13792)]
* Fixed map glitches on Dual Cold Front and Opposite Force. [[#13887](https://github.com/OpenRA/OpenRA/pull/13887), [#13958](https://github.com/OpenRA/OpenRA/pull/13958)]
* Fixed incorrect pathability on a specific beach tile. [[#13786](https://github.com/OpenRA/OpenRA/pull/13786)]
* Added win/loss videos to "Monster Tank Madness" mission. [[#13819](https://github.com/OpenRA/OpenRA/pull/13819)]
* Added combat stances to the MiG and Yak. [[#13695](https://github.com/OpenRA/OpenRA/pull/13695)]
* Added MiG fly-bys to the shellmap. [[#13909](https://github.com/OpenRA/OpenRA/pull/13909)]
* Added Forward Command and Communications Center tech structures. [[#13790](https://github.com/OpenRA/OpenRA/pull/13790)]
* Added 2-player map 'Agenda' and updated 'Great Sahara 2'. [[#13828](https://github.com/OpenRA/OpenRA/pull/13828), [#13972](https://github.com/OpenRA/OpenRA/pull/13972)]
* Added "set primary building" modifier (ctrl) to rally points. [[#12977](https://github.com/OpenRA/OpenRA/pull/12977)]
* Reorganized the templates for desert beaches. [[#13644](https://github.com/OpenRA/OpenRA/pull/13644#issuecomment-315799169)]
* Tweaked performance by reducing harvester ore scan radius from order/last mined position. [[#13640](https://github.com/OpenRA/OpenRA/pull/13640)]
* Increased distance of how far helicopters move from helipad after reloading. [[#13640](https://github.com/OpenRA/OpenRA/pull/13640)]
* Balance changes: [[#13640](https://github.com/OpenRA/OpenRA/pull/13640), [#13643](https://github.com/OpenRA/OpenRA/pull/13643), [#13653](https://github.com/OpenRA/OpenRA/pull/13653), [#13680](https://github.com/OpenRA/OpenRA/pull/13680), [#13712](https://github.com/OpenRA/OpenRA/pull/13712), [#13790](https://github.com/OpenRA/OpenRA/pull/13790), [#13877](https://github.com/OpenRA/OpenRA/pull/13877), [#13878](https://github.com/OpenRA/OpenRA/pull/13878), [#13930](https://github.com/OpenRA/OpenRA/pull/13930)]
  * Silo - Stores 3k
  * Service Depot - 30% faster repair speed, add traversable cells
  * Unified anti-ground defense cloak detection range to 6 cells
  * Removed cloak detection from anti-air defenses and powered-down Radar domes
  * Added cloak detection to Mammoth Tank and Tanya
  * Removed experience bonuses from killing walls
  * Adjusted health, armor types, and damage vs buildings to account for new hit shape mechanics.
  * Adjusted vision ranges of most structures and units
  * Increased Medium/Heavy/Mammoth tank damage vs infantry and heavy armor
  * Reduced build time of Phase Tank, Chrono Tank, Tesla Tank, MiG, Longbow, Cruiser, Missile Sub
  * Increased health of Heavy Tank, Chrono Tank, Tesla Tank, Chinook, Soviet Tech Center, Dog
  * Reduced health of Medic, Shock Trooper, Camo. Pillbox
  * Increased Radar Jammer, Mobile Gap Generator, Chinook movement speed
  * Reduced MCV movement speed
  * Reduced Chinook land/take off speed
  * Reduced Shock Trooper cost and damage vs heavy armor
  * Increased Grenadier damage vs infantry
  * Doubled War Factory production speed bonus.  Four structures will now halve vehicle production time
  * Reduced charge time for Paradrop, Parabomb, Spy Plane

**Tiberian Dawn**
-------------------------
* Fixed helicopters not repairing on their helipad. [[#13388](https://github.com/OpenRA/OpenRA/pull/13388)]
* Fixed production prerequisites not being displayed for some units. [[#13789](https://github.com/OpenRA/OpenRA/pull/13789)]
* Added Supply Truck vehicle to allow transferring funds between players. [[#13795](https://github.com/OpenRA/OpenRA/pull/13795)]
* Balance changes: [[#13056](https://github.com/OpenRA/OpenRA/pull/13056), [#13139](https://github.com/OpenRA/OpenRA/pull/13139), [#13231](https://github.com/OpenRA/OpenRA/pull/13231), [#13556](https://github.com/OpenRA/OpenRA/pull/13556), [#13636](https://github.com/OpenRA/OpenRA/pull/13636), [#13764](https://github.com/OpenRA/OpenRA/pull/13764), [#13776](https://github.com/OpenRA/OpenRA/pull/13776)]
  * Commando will now identify targets at its maximum weapon range.
  * Increased the Flamethrower infantry attack spread.
  * Adjusted Airstrike damage versus non-defense structures to account for larger hit zones.
  * Orca damage increased by 10%.
  * Apache reloading changed to reload individual shots instead of full clips.
  * SAM Site range and damage increased.
  * Humvee damage vs light armor increased by 10%.
  * Added "bad" crate effects: Spawn Visceroid and Atomic explosion.
  * Adjusted Veterancy crate effect to grant elite status.
  * Engineer movement speed reduced to 48 from 56.
  * Helicopter crash damage increased to 100 from 40.
  * Rocket infantry damage against no armor reduced to 20 from 30.
  * Orca damage against no armor reduced to 30 from 50.
  * Increased HP and added heavy armor type to bridges.

**Dune 2000**
-------------------------
* Fixed concrete slabs being visible on radar. [[#13537](https://github.com/OpenRA/OpenRA/pull/13537)]
* Fixed and improved several tileset issues in the map importer and map editor. [[#12784](https://github.com/OpenRA/OpenRA/pull/12784), [#13297](https://github.com/OpenRA/OpenRA/pull/13297)]
* Fixed harvester husks rendering beneath the refinery. [[#13875](https://github.com/OpenRA/OpenRA/pull/13875)]
* Added new higher resolution mod logo. [[#13211](https://github.com/OpenRA/OpenRA/pull/13211)]
* Added campaign missions Ordos 2a, 2b, 3a, 3b and 4, Atreides 5, Harkonnen 3a, 3b and 4. [[#12785](https://github.com/OpenRA/OpenRA/pull/12785), [#12880](https://github.com/OpenRA/OpenRA/pull/12880), [#13047](https://github.com/OpenRA/OpenRA/pull/13047), [#13063](https://github.com/OpenRA/OpenRA/pull/13063), [#13118](https://github.com/OpenRA/OpenRA/pull/13118), [#13156](https://github.com/OpenRA/OpenRA/pull/13156), [#13259](https://github.com/OpenRA/OpenRA/pull/13259), [#13324](https://github.com/OpenRA/OpenRA/pull/13324), [#13377](https://github.com/OpenRA/OpenRA/pull/13377)]
* Added new maps from the original game: [[#12900](https://github.com/OpenRA/OpenRA/pull/12900), [#12901](https://github.com/OpenRA/OpenRA/pull/12901), [#12902](https://github.com/OpenRA/OpenRA/pull/12902), [#12903](https://github.com/OpenRA/OpenRA/pull/12903), [#12904](https://github.com/OpenRA/OpenRA/pull/12904), [#13395](https://github.com/OpenRA/OpenRA/pull/13395), [#13396](https://github.com/OpenRA/OpenRA/pull/13396), [#13397](https://github.com/OpenRA/OpenRA/pull/13397), [#13398](https://github.com/OpenRA/OpenRA/pull/13398)]
* Updated Habbanya Erg and Imperial Basin maps. [[#13399](https://github.com/OpenRA/OpenRA/pull/13399)]
* Balancing:
  * Changed airstrike damage to account for hit-shape changes. [[#13465](https://github.com/OpenRA/OpenRA/pull/13465)]
  * Units now reveal shroud for a short amount of time after they are killed. [[#12999](https://github.com/OpenRA/OpenRA/pull/12999)]
  * Changed sonic tank damage to more accurately match the original game. [[#13870](https://github.com/OpenRA/OpenRA/pull/13870)]

**Engine / Modding (Game logic)**
-------------------------
* Fixed contrails getting rendered between loading in and loading out position. [[#12882](https://github.com/OpenRA/OpenRA/pull/12882)]
* Fixed `GrantConditionOnPrerequisite` not refreshing when the actor's owner changes. [[#12981](https://github.com/OpenRA/OpenRA/pull/12981)]
* Fixed `VeteranProductionIcons` overlay not being removed when the prerequisite is removed. [[#13117](https://github.com/OpenRA/OpenRA/pull/13117)]
* Fixed several issues with subterranean unit and tunnel logic. [[#12924](https://github.com/OpenRA/OpenRA/pull/12924), [#13149](https://github.com/OpenRA/OpenRA/pull/13149), [#13159](https://github.com/OpenRA/OpenRA/pull/13159), [#13160](https://github.com/OpenRA/OpenRA/pull/13160), [#13511](https://github.com/OpenRA/OpenRA/pull/13511)]
* Fixed a visual glitch with duplicated muzzle rendering. [[#13088](https://github.com/OpenRA/OpenRA/pull/13088)]
* Fixed armaments blocking the use of other armaments in `AttackGarrisoned`. [[#13110](https://github.com/OpenRA/OpenRA/pull/13110)]
* Fixed `RangeMultiplier` not working as expected. [[#13219](https://github.com/OpenRA/OpenRA/pull/13219)]
* Fixed PNGLoader crash with palette containing less than 256 colors. [[#13391](https://github.com/OpenRA/OpenRA/pull/13391)]
* Fixed a crash in `SpreadDamageWarhead` if `Range` or `Spread` is equal to or greater than `32c0`. [[#13645](https://github.com/OpenRA/OpenRA/pull/13645)]
* Fixed a rare game hang related to Aircraft with minimum weapon range of zero. [[#13608](https://github.com/OpenRA/OpenRA/pull/13608)]
* Fixed that starting any mod resulted in a bogus exception in debug.log. [[#13367](https://github.com/OpenRA/OpenRA/pull/13367)]
* Fixed units uncloaking when selfhealing or receiving 0 (rounded down) damage. [[#12969](https://github.com/OpenRA/OpenRA/pull/12969)]
* Fixed unknown setting values being erased from settings.yaml. [[#13226](https://github.com/OpenRA/OpenRA/pull/13226)]
* Fixed `EjectOnDeath` ejecting pilots at ground level when `EjectOnGround` is false. [[#13892](https://github.com/OpenRA/OpenRA/pull/13892), [#14021](https://github.com/OpenRA/OpenRA/pull/14021)]
* Fixed `LaunchSound` and `LaunchSpeechNotification` not functioning on `SpawnActorPower`. [[#13740](https://github.com/OpenRA/OpenRA/pull/13740)]
* Fixed buildings spawned from `SpawnActorOnDeath` not properly occupying `=` footprint cells. [[#13796](https://github.com/OpenRA/OpenRA/pull/13796)]
* Fixed actors attempting to target actors that can only be hit by disabled armaments. [[#13856](https://github.com/OpenRA/OpenRA/pull/13856)]
* Fixed line-damage projectiles not damaging units along the cardinal directions. [[#13894](https://github.com/OpenRA/OpenRA/pull/13894)
* Added support for mod-defined mod package formats. [[#13223](https://github.com/OpenRA/OpenRA/pull/13223), [#13344](https://github.com/OpenRA/OpenRA/pull/13344), [#13345](https://github.com/OpenRA/OpenRA/pull/13345), [#13347](https://github.com/OpenRA/OpenRA/pull/13347), [#13559](https://github.com/OpenRA/OpenRA/pull/13559), [#13613](https://github.com/OpenRA/OpenRA/pull/13613), [#13666](https://github.com/OpenRA/OpenRA/pull/13666)]
* Added `WithTurretedAttackAnimation` trait. [[#13143](https://github.com/OpenRA/OpenRA/pull/13143)]
* Added an `Offset` property to `SpawnActorOnDeath`. [[#13106](https://github.com/OpenRA/OpenRA/pull/13106)]
* Added `ChangesTerrain` trait to allow map overlay actors to change the terrain type. [[#11774](https://github.com/OpenRA/OpenRA/pull/11774)]
* Added `TimeStep` and index properties to `LightPaletteRotator`. [[#13161](https://github.com/OpenRA/OpenRA/pull/13161)]
* Added a `RangeCircleMode` property to `RenderRangeCircle`. [[#13431](https://github.com/OpenRA/OpenRA/pull/13431)]
* Added `RevealOnDeath` trait for revealing shroud after an actor dies. [[#12999](https://github.com/OpenRA/OpenRA/pull/12999)]
* Added `RevealDisguiseOn` field to the `Disguise` trait. [[#13214](https://github.com/OpenRA/OpenRA/pull/13214)]
* Added `LocalOrientation` field to the `WithVoxelBarrel` trait. [[#13293](https://github.com/OpenRA/OpenRA/pull/13293)]
* Added `KillCargo` and `FlashScreen` properties to `PortableChrono`. [[#13354](https://github.com/OpenRA/OpenRA/pull/13354)]
* Added support for granting conditions on different actor stances. [[#13389](https://github.com/OpenRA/OpenRA/pull/13389)]
* Added `EnergyWall` trait for temporary barriers that cause damage when activated. [[#13025](https://github.com/OpenRA/OpenRA/pull/13025)]
* Added support for granting a condition while the make animation plays. [[#13025](https://github.com/OpenRA/OpenRA/pull/13025)]
* Added `Reject` field to `RejectsOrders` for blacklisting orders. [[#13202](https://github.com/OpenRA/OpenRA/pull/13202)]
* Added multiple sprite body support to animation traits. [[#13294](https://github.com/OpenRA/OpenRA/pull/13294), [#13350](https://github.com/OpenRA/OpenRA/pull/13350)]
* Added `AutoTargetPriority` trait to enable smarter `AutoTarget` logic. [[#13383](https://github.com/OpenRA/OpenRA/pull/13383)]
* Added `ForceDisplayAtGroundLevel` boolean to `CreateEffectWarhead`. [[#13456](https://github.com/OpenRA/OpenRA/pull/13456)]
* Added `GrantConditionOnBotOwner` trait to enable logic for AI-owned actors. [[#13382](https://github.com/OpenRA/OpenRA/pull/13382)]
* Added support for untargetable building cells. [[#13553](https://github.com/OpenRA/OpenRA/pull/13553)]
* Added weapon strafing support. [[#13522](https://github.com/OpenRA/OpenRA/pull/13522)]
* Added airburst support to `Bullet`. [[#12634](https://github.com/OpenRA/OpenRA/pull/12634)]
* Added `TerrainHeightAware` toggle to `Missile` for performance on non-heightmap-aware mods. [[#13628](https://github.com/OpenRA/OpenRA/pull/13628)]
* Added `TrackTarget` and `DamageDuration` properties to `TeslaZap`. [[#13475](https://github.com/OpenRA/OpenRA/pull/13475)]
* Added forward movement support to `GravityBomb`. [[#12606](https://github.com/OpenRA/OpenRA/pull/12606)]
* Added `StartBurstReport`, `AfterFireSound` and `AfterFireSoundDelay` to weapons. [[#13204](https://github.com/OpenRA/OpenRA/pull/13204), [#13292](https://github.com/OpenRA/OpenRA/pull/13292)]
* Added condition support to `SpawnActorOnDeath`. [[#13576](https://github.com/OpenRA/OpenRA/pull/13576)]
* Added condition support to `Explodes`. [[#13342](https://github.com/OpenRA/OpenRA/pull/13342)]
* Added `ReloadArmamentsBar` trait to display armament reload progress. [[#13432](https://github.com/OpenRA/OpenRA/pull/13432)]
* Added `SkipMakeAnimation` flag to `GrantConditionOnDeploy` and `Sellable` traits. [[#13822](https://github.com/OpenRA/OpenRA/pull/13822)] 
* Added 64/32 bit OpenRA process check to sysinfo. [[#13859](https://github.com/OpenRA/OpenRA/pull/13859)]
* Improved logging of yaml ruleset exceptions. [[#13372](https://github.com/OpenRA/OpenRA/pull/13372)]
* Improved error messages when creating invalid frozen actors. [[#13155](https://github.com/OpenRA/OpenRA/pull/13155)]
* Improved line build logic with condition granting and segment features (see `LineBuild`, `GrantConditionOnLineBuildDirection`, `LineBuildSegmentExternalCondition`). [[#13025](https://github.com/OpenRA/OpenRA/pull/13025)]
* Improved the exception message when a Bridge's DemolishWeapon cannot be found. [[#13691](https://github.com/OpenRA/OpenRA/pull/13691)]
* Changed RectangularIsometric coordinates to measure 1024 world units along the cell axes instead of the screen axis. [[#13253](https://github.com/OpenRA/OpenRA/pull/13253)]
* Changed projectile/warhead victim scan radius auto-calculation to trigger on negative values, to allow disabling them with `0`. [[#13544](https://github.com/OpenRA/OpenRA/pull/13544)]
* Changed default `Scale` of `RenderVoxels` from 10 to 12 to give Westwood voxels their correct size. [[#13210](https://github.com/OpenRA/OpenRA/pull/13210)]
* Changed the `GrantConditionOnDeploy.IsValidTerrain` method to be more flexible. [[#13519](https://github.com/OpenRA/OpenRA/pull/13519)]
* Changed condition statement parser to require whitespace between variable names and tokens. [[#13134](https://github.com/OpenRA/OpenRA/pull/13134)]
* Changed `SupplyTruck` and `AcceptsSupplies` traits to `DeliversCash` and `AcceptsDeliveredCash`, respectively, while adding stance and type support. [[#13000](https://github.com/OpenRA/OpenRA/pull/13000)]
* Changed and partially refactored `Bib` to `WithBuildingBib`. [[#13561](https://github.com/OpenRA/OpenRA/pull/13561), [#14006](https://github.com/OpenRA/OpenRA/pull/14006)]
* Removed obsolete `TargetWhenIdle` and `TargetWhenDamaged` from `AutoTarget` (use stances instead). [[#13695](https://github.com/OpenRA/OpenRA/pull/13695)]
* Refactored some logic to remove `IDisable` in favor of condition-based solutions (work in progress). [[#12955](https://github.com/OpenRA/OpenRA/pull/12955), [#12996](https://github.com/OpenRA/OpenRA/pull/12996)]
* Refactored `CreateEffectWarhead`s `ImpactTypes`. [[#13543](https://github.com/OpenRA/OpenRA/pull/13543)]

**Map Editor**
-------------
* Fixed incorrect reporting of the total resource display. [[#13318](https://github.com/OpenRA/OpenRA/pull/13318)]
* Added error dialogue when saving a map fails. [[#13150](https://github.com/OpenRA/OpenRA/pull/13150)]
* Added support for multiple terrain categories per template. [[#13339](https://github.com/OpenRA/OpenRA/pull/13339)]
* Added Actor Categories and Categories dropdown filter. [[#13353](https://github.com/OpenRA/OpenRA/pull/13353)]
* Added search fields to the template and actor lists. [[#13596](https://github.com/OpenRA/OpenRA/pull/13596), [#13965](https://github.com/OpenRA/OpenRA/pull/13965)]

**Packaging / Utilities / Mod Support**
-------------
* Fixed unit tests failing in some development environments. [[#13517](https://github.com/OpenRA/OpenRA/pull/13517)]
* Fixed a crash when using a local/portable Support directory. [[#13525](https://github.com/OpenRA/OpenRA/pull/13525)]
* Fixed lint crash when a sprite image is `null`. [[#13466](https://github.com/OpenRA/OpenRA/pull/13466)]
* Added a `VERSION` file to explicitly declare the engine version of the game. [[#13443](https://github.com/OpenRA/OpenRA/pull/13443)]
* Added a utility command pre-register mod metadata during Windows / .deb installation. [[#13539](https://github.com/OpenRA/OpenRA/pull/13539), [#14075](https://github.com/OpenRA/OpenRA/pull/14075), [#14152](https://github.com/OpenRA/OpenRA/pull/14152)]
* Added lint check and exception for when no player owns the world of a map. [[#13270](https://github.com/OpenRA/OpenRA/pull/13270)]
* Added mod selection to the Windows game launcher script. [[#13033](https://github.com/OpenRA/OpenRA/pull/13033)]
* Added support for mods to customize the URLs used for ingame news, master server and map repository access. [[#13141](https://github.com/OpenRA/OpenRA/pull/13141)]
* Added ability to run Dune 2000, Tiberian Dawn, and Tiberian Sun from MonoDevelop / Xamarin Studio as alternate run configurations with Red Alert as the default run configuration. [[#12906](https://github.com/OpenRA/OpenRA/pull/12906)]
* Added support for generating weapon documentation. [[#11913](https://github.com/OpenRA/OpenRA/pull/11913), [#13933](https://github.com/OpenRA/OpenRA/pull/13933)]
* Changed packaging and launch scripts to support OS-level mod launchers and the mod SDK. [[#12828](https://github.com/OpenRA/OpenRA/pull/12828), [#12966](https://github.com/OpenRA/OpenRA/pull/12966), [#12992](https://github.com/OpenRA/OpenRA/pull/12992), [#13116](https://github.com/OpenRA/OpenRA/pull/13116), [#13215](https://github.com/OpenRA/OpenRA/pull/13215), [#13612](https://github.com/OpenRA/OpenRA/pull/13612), [#13914](https://github.com/OpenRA/OpenRA/pull/13914)]
* Changed the minimum required Mono version on macOS to 4.6. [[#13838](https://github.com/OpenRA/OpenRA/pull/13838)]
* Changed dependency fetching to use curl instead of wget. [[#13897](https://github.com/OpenRA/OpenRA/pull/13897)]
* Moved code style checking to its own executable. [[#13611](https://github.com/OpenRA/OpenRA/pull/13611)]
* Improved the windows make and launcher scripts. [[#13359](https://github.com/OpenRA/OpenRA/pull/13359), [#13833](https://github.com/OpenRA/OpenRA/pull/13833)]
* Improved compatibility with 3rd-party mod dlls on Windows. [[#13190](https://github.com/OpenRA/OpenRA/pull/13190)]
* Improved robustness of dependency fetching. [[#14005](https://github.com/OpenRA/OpenRA/pull/14005)]
* Removed support for loading .oramod files, and loading mods from the support directory. [[#13049](https://github.com/OpenRA/OpenRA/pull/13049)]
* Removed `.oramod` and `.orarep` file type handlers from Windows and Linux. [[#12909](https://github.com/OpenRA/OpenRA/pull/12909)]

Notes for downstream Linux packagers:
* The files generated by our `install-linux-*` Makefile targets have changed, including the launch scripts, application icons, and mime metadata.  If you modify or otherwise rely on the specific installed files then you will need to update your scripts.
* All OpenRA-based mods (including our default distribution) are expected to register themselves for in-game mod switching by writing a metadata file to `/var/games/openra/ModMetadata/` during installation.  Please note that this directory should not be writeable by regular users for security reasons (the metadata files define paths that are executed during mod-switches).  See our Debian [postinst](https://github.com/OpenRA/OpenRA/blob/eba930293a476f28273fe2b6ead90f89b8036fd0/packaging/linux/deb/DEBIAN/postinst) and [prerm](https://github.com/OpenRA/OpenRA/blob/eba930293a476f28273fe2b6ead90f89b8036fd0/packaging/linux/deb/DEBIAN/prerm) scripts for example usage.


**Release 20170527 (hotfix release)**
-------

**General Improvements**
-------------------------
* Fixed an issue with cursors not working on the Mono 5.0 runtime. [[#13317](https://github.com/OpenRA/OpenRA/pull/13317)]
* Fixed a potential crash while loading map previews. [[#13362](https://github.com/OpenRA/OpenRA/pull/13362)]
* Fixed defeated players being able to pause the game. [[#13050](https://github.com/OpenRA/OpenRA/pull/13050)]
* Fixed a performance issue caused by repeatedly toggling the observer view selector. [[#13248](https://github.com/OpenRA/OpenRA/pull/13248)]
* Fixed a graphical issue when switching maps in the lobby with an empty first slot and an AI. [[#13290](https://github.com/OpenRA/OpenRA/pull/13290)]
* Fixed cloaked actors (including submarines) announcing themselves to the battlefield when first built. [[#13338](https://github.com/OpenRA/OpenRA/pull/13338)]
* Fixed a bug that allowed units to be repaired remotely under certain circumstances. [[#13358](https://github.com/OpenRA/OpenRA/pull/13358)]
* Fixed a graphical issue with pre-damaged bridges. [[#13089](https://github.com/OpenRA/OpenRA/pull/13089)]
* Fixed an issue that significantly reduced the randomness of AI between games. [[#13273](https://github.com/OpenRA/OpenRA/pull/13273)]
* Fixed/worked around resolution issues in (legacy) Fullscreen mode on OSX. [[#13282](https://github.com/OpenRA/OpenRA/pull/13282)]
* Changed DPI scaling on Windows to be disabled by default. [[#13278](https://github.com/OpenRA/OpenRA/pull/13278)]
* Added a "Fast" game speed to all mods. [[#12987](https://github.com/OpenRA/OpenRA/pull/12987)]
* Improved error messages when the master server rejects advertised games. [[#13205](https://github.com/OpenRA/OpenRA/pull/13205), [#13366](https://github.com/OpenRA/OpenRA/pull/13366)]
* Improved debug logging when downloaded content extraction fails. [[#13119](https://github.com/OpenRA/OpenRA/pull/13119)]

**Red Alert**
-------------------------
* Fixed 'Real tough guy' difficulty not fitting in the mission browser UI. [[#12982](https://github.com/OpenRA/OpenRA/pull/12982)]
* Updated maps 'Behind the Veil', 'Tandem' and 'Winterstorm'. [[#13083](https://github.com/OpenRA/OpenRA/pull/13083), [#13085](https://github.com/OpenRA/OpenRA/pull/13085), [#13086](https://github.com/OpenRA/OpenRA/pull/13086)]
* Changed Turkish Flag outline to blue. [[#12887](https://github.com/OpenRA/OpenRA/pull/12887)]

**Tiberian Dawn**
-------------------------
* Fixed an issue that caused spurious messages to be written to debug.log. [[#13176](https://github.com/OpenRA/OpenRA/pull/13176)]

**Dune 2000**
-------------------------
* Removed Sonic Tanks' immunity to other friendly Sonic Tanks. [[#13024](https://github.com/OpenRA/OpenRA/pull/13024)]

**Engine / Modding**
---------------------
* Fixed stack traces not resolving debug symbols. [[#12888](https://github.com/OpenRA/OpenRA/pull/12888)]

**Release 20170421**
-------

**General Improvements**
-------------------------
* Fixed an exploit that allowed players to make servers unusable. [[#12459](https://github.com/OpenRA/OpenRA/pull/12459)]
* Fixed an exploit that allowed any passenger type to enter any transport. [[#12275](https://github.com/OpenRA/OpenRA/pull/12275)]
* Fixed an exploit that allowed MCVs to be deployed in invalid locations. [[#12558](https://github.com/OpenRA/OpenRA/pull/12886)]
* Fixed graphical issues when starting MP games with with explored map enabled. [[#12148](https://github.com/OpenRA/OpenRA/pull/12148)]
* Fixed graphical issues with passengers inside a captured transport. [[#12292](https://github.com/OpenRA/OpenRA/pull/12292)]
* Fixed a graphical issue when infantry are ordered to move via a building placement order. [[#12712](https://github.com/OpenRA/OpenRA/pull/12712)]
* Fixed a crash when loading invalid replays. They are now ignored by the replay browser. [[#12357](https://github.com/OpenRA/OpenRA/pull/12357)]
* Fixed a rare crash when disconnecting from a server. [[#12694](https://github.com/OpenRA/OpenRA/pull/12694)]
* Fixed a rare crash when starting a game while connected to the global chat. [[#12318](https://github.com/OpenRA/OpenRA/pull/12318)]
* Fixed engineers continuing to repair a now-enemy building after it has been captured. [[#12535](https://github.com/OpenRA/OpenRA/pull/12535)]
* Fixed team messages not being displayed in replays. [[#12457](https://github.com/OpenRA/OpenRA/pull/12457)]
* Fixed aircraft not being targetable at the north edge of the map. [[#12458](https://github.com/OpenRA/OpenRA/pull/12458)]
* Fixed air bursts leaving smudges on the ground. [[#12553](https://github.com/OpenRA/OpenRA/pull/12533)]
* Fixed stored resources being lost when a refinery is sold. [[#12624](https://github.com/OpenRA/OpenRA/pull/12624)]
* Fixed weather particle positions when scrolling while paused. [[#12713](https://github.com/OpenRA/OpenRA/pull/12713)]
* Fixed a game stall when a player disconnects while another player is experiencing connection issues. [[#12677](https://github.com/OpenRA/OpenRA/pull/12677)]
* Fixed an issue that prevented the AI from placing refineries near resource fields. [[#12941](https://github.com/OpenRA/OpenRA/pull/12941)]
* Fixed crash when master server query returns unexpected data. [[#12946](https://github.com/OpenRA/OpenRA/pull/12946)]
* Fixed a potential crash when aircraft try to return to an airfield/helipad. [[#13148](https://github.com/OpenRA/OpenRA/pull/13148)]
* Added tooltips to map resources. [[#12103](https://github.com/OpenRA/OpenRA/pull/12103)]
* Added support for HiDPI displays, along with a hidden `DisableWindowsDPIScaling` graphics option to disable it on Windows. [[#12501](https://github.com/OpenRA/OpenRA/pull/12501), [#13127](https://github.com/OpenRA/OpenRA/pull/13127)]
* Added checks for 64 bit OS, window size and window scale to optional system information collection. [[#12610](https://github.com/OpenRA/OpenRA/pull/12610), [#12649](https://github.com/OpenRA/OpenRA/pull/12649)]
* Changed replay percentage to show as a tooltip. [[#12096](https://github.com/OpenRA/OpenRA/pull/12096)]
* Changed in-game sounds to be muted when the menu is opened. [[#12465](https://github.com/OpenRA/OpenRA/pull/12465)]
* Changed "Debug" prefix to "Battlefield Control" for gameplay notifications. [[#12643](https://github.com/OpenRA/OpenRA/pull/12643)]
* Changed server list to sort servers with spectators above empty servers. [[#12710](https://github.com/OpenRA/OpenRA/pull/12710)]
* Changed sounds originating from the shellmap menu background to be silenced, and removed option to hide the shellmap. [[#12465](https://github.com/OpenRA/OpenRA/pull/12465)]
* Removed the filename from error messages in the asset browser. [[#12646](https://github.com/OpenRA/OpenRA/pull/12646)]
* Improved in-game performance and memory usage. [[#12499](https://github.com/OpenRA/OpenRA/pull/12499), [#12599](https://github.com/OpenRA/OpenRA/pull/12599)]

**Tiberian Dawn**
------------------
* Fixed tech level on several missions. [[#12818](https://github.com/OpenRA/OpenRA/pull/12818)]
* Fixed obelisks not dropping targets when they move out of range. [[#12947](https://github.com/OpenRA/OpenRA/pull/12947)]
* Added shadows to visible projectiles. [[#12801](https://github.com/OpenRA/OpenRA/pull/12801)]
* Added 1-cell-wide cliff pieces to all tilesets. [[#12945](https://github.com/OpenRA/OpenRA/pull/12945)]
* Changed sprite of Mobile SAM missile back to regular SAM missile. [[#12801](https://github.com/OpenRA/OpenRA/pull/12801)]
* Changed the shellmap to a static background. [[#12465](https://github.com/OpenRA/OpenRA/pull/12465)]
* Overhauled map pool with many new and improved maps. [[#12052](https://github.com/OpenRA/OpenRA/pull/12052), [#12798](https://github.com/OpenRA/OpenRA/pull/12798), [#12908](https://github.com/OpenRA/OpenRA/pull/12908), [#12935](https://github.com/OpenRA/OpenRA/pull/12935), [#13019](https://github.com/OpenRA/OpenRA/pull/13019), [#13166](https://github.com/OpenRA/OpenRA/pull/13166)]
* Balance changes [[#12536](https://github.com/OpenRA/OpenRA/pull/12536), [#12562](https://github.com/OpenRA/OpenRA/pull/12562), [#12217](https://github.com/OpenRA/OpenRA/pull/12217), [#12697](https://github.com/OpenRA/OpenRA/pull/12697), [#12432](https://github.com/OpenRA/OpenRA/pull/12432), [#12838](https://github.com/OpenRA/OpenRA/pull/12838)]:
  * Added stealth detection to Temple of Nod.
  * Destroyed vehicles take longer to disappear.
  * Starting unit composition has been adjusted.
  * Base building HP increased.
  * Airstrip/Weapon Factory power usage increased.
  * Communication Center power usage increased.
  * Refinery power usage reduced by 10 units.
  * Refinery capacity significantly reduced, silo capacity significantly increased.
  * Advanced Guard Tower HP reduced slightly.
  * SAM site range and damage increased significantly, sight radius reduced.
  * Grenadier accuracy reduced.
  * Engineer HP increased slightly.
  * Flamethrower infantry damage vs armor halved, damage vs infantry increased.
  * Chemical warrior damage against infantry reduced, damage against armor increased.
  * Halved probability of infantry mutatating into a visceroid when killed by tiberium or chem troopers.
  * Commando range increased, price increased.
  * Harvester HP increased, build time increased.
  * Bike damage slightly increased, HP slightly reduced.
  * Light Tank price reduced.
  * Mobile SAM HP increase.
  * MCV build time reduced.
  * APC HP increased slightly, cost reduced slightly, damage vs light units reduced slightly.
  * Artillery minimum range increased.
  * Mammoth tank HP increased.
  * APC movement speed increased slightly.
  * MRLS range reduced, damage vs infantry reduced.
  * Obelisk power usage reduced, improved targeting logic.
  * Chinook speed increased, fixed sight radius of crashing wreck.
  * Apache mobile speed reduced slightly, turn speed increased.
  * Orca turn speed increased.
  * Helicopter sight is now centered on the ground directly below them.
  * Ion cannon recharge time increased from 3:00 to 4:30.
  * Nuke recharge timer increased from 5:00 to 6:00 and increased damage radius.
  * Airstrike timer increased from 3:30 to 4:00.
  * Lowered vision range for the MLRS and artillery from 8 cells to 5. [[#13042](https://github.com/OpenRA/OpenRA/pull/13042)]

**Red Alert**
--------------
* Fixed asset installation not working from the original RA CDs or on 32 bit Windows. [[#12484](https://github.com/OpenRA/OpenRA/pull/12484)]
* Fixed a rare crash when using minelayers. [[#12486](https://github.com/OpenRA/OpenRA/pull/12486)]
* Fixed mines being visible through the fog of war when first placed. [[#12171](https://github.com/OpenRA/OpenRA/pull/12171)]
* Fixed Mechanic and Medic unintentionally healing enemy units. [[#12339](https://github.com/OpenRA/OpenRA/pull/12339)]
* Fixed 120mm bullets not harming infantry. [[#12348](https://github.com/OpenRA/OpenRA/pull/12348)]
* Fixed tank trap map props not showing in the map editor sidebar. [[#12675](https://github.com/OpenRA/OpenRA/pull/12675)]
* Fixed the armament offsets of the `Chrono Tank` and the `Phase Transport`. [[#12737](https://github.com/OpenRA/OpenRA/pull/12737)]
* Fixed missing power up/down sound effects for Gap Generator and SAM Site. [[#12778](https://github.com/OpenRA/OpenRA/pull/12778)]
* Fixed missing shadows on weapon projectiles. [[#12737](https://github.com/OpenRA/OpenRA/pull/12737)]
* Fixed Spies having no attack sequence. [[#12920](https://github.com/OpenRA/OpenRA/pull/12920)]
* Added 1-cell-wide cliff pieces to all tilesets. [[#12945](https://github.com/OpenRA/OpenRA/pull/12945)]
* Improved AI build orders. [[#12216](https://github.com/OpenRA/OpenRA/pull/12216), [#12552](https://github.com/OpenRA/OpenRA/pull/12552)]
* Changed names of Shipyard to Naval Yard and Transport Helicopter to Chinook. [[#12469](https://github.com/OpenRA/OpenRA/pull/12469)]
* Changed civilian buildings to spawn civilians when destroyed. [[#12352](https://github.com/OpenRA/OpenRA/pull/12352)]
* Map / Mission changes:
  * Fixed issues with mission scripts. [[#12511](https://github.com/OpenRA/OpenRA/pull/12511), [#12842](https://github.com/OpenRA/OpenRA/pull/12842), [#13069](https://github.com/OpenRA/OpenRA/pull/13069), [#13102](https://github.com/OpenRA/OpenRA/pull/13102)]
  * Added campaign mission "Cripple Iron Curtain Research" (allies06a). [[#12322](https://github.com/OpenRA/OpenRA/pull/12322)]
  * Changed Tanya to be uncrushable in missions. [[#12691](https://github.com/OpenRA/OpenRA/pull/12691)]
  * Changed the Lonestar AI to really sell the walls instead of pretending to. [[#12234](https://github.com/OpenRA/OpenRA/pull/12234)]
  * Overhauled multiplayer map pool. [[#12745](https://github.com/OpenRA/OpenRA/pull/12745), [#12767](https://github.com/OpenRA/OpenRA/pull/12767), [[#12285](https://github.com/OpenRA/OpenRA/pull/12285), [#12745](https://github.com/OpenRA/OpenRA/pull/12745), [#12767](https://github.com/OpenRA/OpenRA/pull/12767), [#12218](https://github.com/OpenRA/OpenRA/pull/12218), [#12767](https://github.com/OpenRA/OpenRA/pull/12767), [#12867](https://github.com/OpenRA/OpenRA/pull/12867), [#12933](https://github.com/OpenRA/OpenRA/pull/12933), [#12942](https://github.com/OpenRA/OpenRA/pull/12942), [#12997](https://github.com/OpenRA/OpenRA/pull/12997), [#13123](https://github.com/OpenRA/OpenRA/pull/13123), [#12933](https://github.com/OpenRA/OpenRA/pull/12933), [#12942](https://github.com/OpenRA/OpenRA/pull/12942), [#12968](https://github.com/OpenRA/OpenRA/pull/12968), [#12191](https://github.com/OpenRA/OpenRA/pull/12191), [#12249](https://github.com/OpenRA/OpenRA/pull/12249), [#12291](https://github.com/OpenRA/OpenRA/pull/12291), [#12331](https://github.com/OpenRA/OpenRA/pull/12331), [#12332](https://github.com/OpenRA/OpenRA/pull/12332)]
* Balance changes [[#12376](https://github.com/OpenRA/OpenRA/pull/12376), [#12739](https://github.com/OpenRA/OpenRA/pull/12739), [#12470](https://github.com/OpenRA/OpenRA/pull/12470)]:
  * Increased cost for allied static defenses (except the AA gun).
  * Increased HP of the Allied Tech Center.
  * Increased Flame Tower projectile speed.
  * Increased Light Tank damage and reload time.
  * Increased Mobile Radar Jammer sight, jamming range, cost, and build time.
  * Increased Yak and Mig vision range.
  * Increased MCV build time.
  * Reduced Mobile Gap Generator build time.
  * Reduced Destroyer Missile range.
  * Reduced Barracks health.
  * Paratroopers now drops infantry with one veteran rank.
  * Rocket soldier minimum range increased, and follow enemies less aggressively.
  * Merged the two mine-layer variants. [[#12540](https://github.com/OpenRA/OpenRA/pull/12540)]
  * Fixed reveal range of chinook husks. [[#12217](https://github.com/OpenRA/OpenRA/pull/12217)]
  * Fixed Spys not detecting other spies. [[#12565](https://github.com/OpenRA/OpenRA/pull/12565)]
  * Gap Generators now actively reduce enemy sight ranges. [[#12690](https://github.com/OpenRA/OpenRA/pull/12690), [#12951](https://github.com/OpenRA/OpenRA/pull/12951), [#13031](https://github.com/OpenRA/OpenRA/pull/13031)]
  * Nuclear explosions burn down trees in a larger radius. [[#12467](https://github.com/OpenRA/OpenRA/pull/12467)]
  * Civilians that appear when selling a structure replaced with Technicians. [[#12174](https://github.com/OpenRA/OpenRA/pull/12174)]
  * Aircraft sight is now centered on the ground directly below them. [[#12432](https://github.com/OpenRA/OpenRA/pull/12432)]
  * Doubled the price and production duration of sandbags, fences and walls. [[#12970](https://github.com/OpenRA/OpenRA/pull/12970)]

**Dune 2000**
--------------

* Fixed a crash when maps used actors owned by the mercenary faction. [[#12647](https://github.com/OpenRA/OpenRA/pull/12647)]
* Fixed artwork issues. [[#12548](https://github.com/OpenRA/OpenRA/pull/12548), [#12746](https://github.com/OpenRA/OpenRA/pull/12746), [#12751](https://github.com/OpenRA/OpenRA/pull/12751), [#12461](https://github.com/OpenRA/OpenRA/pull/12641), [#12848](https://github.com/OpenRA/OpenRA/pull/12848), [#12841](https://github.com/OpenRA/OpenRA/pull/12841)]
* Fixed misaligned UI symbols. [[#12172](https://github.com/OpenRA/OpenRA/pull/12172)]
* Fixed Carryalls not being able to land on concrete. [[#12607](https://github.com/OpenRA/OpenRA/pull/12607)]
* Fixed Carryalls picking up units that were captured by other players. [[#12826](https://github.com/OpenRA/OpenRA/pull/12826)]
* Fixed the AIs not using the Fremen super weapon. [[#12618](https://github.com/OpenRA/OpenRA/pull/12618)]
* Fixed the AIs not building all intended structures. [[#12622](https://github.com/OpenRA/OpenRA/pull/12622)]
* Fixed incorrect Thumper voice set. [[#12655](https://github.com/OpenRA/OpenRA/pull/12655)]
* Fixed several issues with spice blooms. [[#12350](https://github.com/OpenRA/OpenRA/pull/12350), [#12593](https://github.com/OpenRA/OpenRA/pull/12593), [#12709](https://github.com/OpenRA/OpenRA/pull/12709)]
* Fixed crates not spawning on spice, or concrete. [[#12608](https://github.com/OpenRA/OpenRA/pull/12608)]
* Fixed a crash when a harvester died at the same moment it was being picked up by a carryall. [[#13079](https://github.com/OpenRA/OpenRA/pull/13079)]
* Improved building explosion effects. [[#12621](https://github.com/OpenRA/OpenRA/pull/12621), [#12770](https://github.com/OpenRA/OpenRA/pull/12770)]
* Improved drop position and other aspects of Ornithopter strikes. [[#12816](https://github.com/OpenRA/OpenRA/pull/12816)]
* Improved and extended several unit tooltips. [[#12547](https://github.com/OpenRA/OpenRA/pull/12547), [#12644](https://github.com/OpenRA/OpenRA/pull/12644)]
* Improved and extended faction descriptions. [[#12658](https://github.com/OpenRA/OpenRA/pull/12658), [#12660](https://github.com/OpenRA/OpenRA/pull/12660)]
* Changed unit spawn crates to spawn a wider selection of actors and fixed some prerequisites. [[#12581](https://github.com/OpenRA/OpenRA/pull/12581)]
* Changed building build menu icon order to be more logical. [[#12534](https://github.com/OpenRA/OpenRA/pull/12534)]
* Map / Mission changes:
  * Fixed several terrain tile passability types to match the original game. [[#12593](https://github.com/OpenRA/OpenRA/pull/12593), [#12653](https://github.com/OpenRA/OpenRA/pull/12653), [#12688](https://github.com/OpenRA/OpenRA/pull/12688), [#12781](https://github.com/OpenRA/OpenRA/pull/12781), [#12783](https://github.com/OpenRA/OpenRA/pull/12783)]
  * Added missions Ordos 1a and 1b, Harkonnen 1a, 1b, 2a and 2b, and Atreides 4. [[#12664](https://github.com/OpenRA/OpenRA/pull/12664), [#12755](https://github.com/OpenRA/OpenRA/pull/12755), [#12779](https://github.com/OpenRA/OpenRA/pull/12779), [#12811](https://github.com/OpenRA/OpenRA/pull/12811), [#12832](https://github.com/OpenRA/OpenRA/pull/12832), [#12743](https://github.com/OpenRA/OpenRA/pull/12743)]
  * Added new Shellmap. [[#12001](https://github.com/OpenRA/OpenRA/pull/12001)]
  * Added new maps from the original game, Habbanya Ridge, Habbanya Erg, Sietch Tabr and Tsimpo. [[#12588](https://github.com/OpenRA/OpenRA/pull/12588), [#12589](https://github.com/OpenRA/OpenRA/pull/12589), [#12590](https://github.com/OpenRA/OpenRA/pull/12590), [#12591](https://github.com/OpenRA/OpenRA/pull/12591)]
  * Added some previously disabled terrain tiles. [[#12749](https://github.com/OpenRA/OpenRA/pull/12749)]
  * Improved the AI on Atreides mission 2a and 2b. [[#12750](https://github.com/OpenRA/OpenRA/pull/12750)]
  * Improved order of actors in the map editor. [[#12623](https://github.com/OpenRA/OpenRA/pull/12623)]
* Balancing:
  * Fixed machine guns being blocked by walls. [[#12758](https://github.com/OpenRA/OpenRA/pull/12758)]
  * Changed Saboteurs, Fremen and Stealth Raiders to uncloak when receiving damage. [[#12290](https://github.com/OpenRA/OpenRA/pull/12290)]
  * Changed Sardaukar tech level to medium. [[#12583](https://github.com/OpenRA/OpenRA/pull/12583)]
  * Changed building repair and terrain damage to resemble the original. [[#12598](https://github.com/OpenRA/OpenRA/pull/12598)]
  * Changed Starport so it doesn't require power and cannot be powered down. [[#12568](https://github.com/OpenRA/OpenRA/pull/12568)]
  * Added shroud/fog reveal when an enemy unit shoots at a player. [[#12808](https://github.com/OpenRA/OpenRA/pull/12808)]
  * Added cloak detection to defenses. [[#12953](https://github.com/OpenRA/OpenRA/pull/12953)]
  * Increased the cloak detection range of infantry. [[#12953](https://github.com/OpenRA/OpenRA/pull/12953)]
  * Turrets can no longer be captured by engineers. [[#12561](https://github.com/OpenRA/OpenRA/pull/12561)]

**Engine / Modding**
---------------------
* Fixed AI being unable to activate support powers with `AllowMultiple: true`. [[#12452](https://github.com/OpenRA/OpenRA/pull/12452)]
* Fixed AI support power targeting on `RectangularIsometric` maps. [[#12452](https://github.com/OpenRA/OpenRA/pull/12452)]
* Fixed cloaked units uncloaking on damage instead of only on `DamageState` change. [[#12161](https://github.com/OpenRA/OpenRA/pull/12161)]
* Fixed crashing on bogus projectile angles (modders are still advised to use values between -255 and 255). [[#11821](https://github.com/OpenRA/OpenRA/pull/11821)]
* Fixed the asset browser crashing instead of displaying an error. [[#12098](https://github.com/OpenRA/OpenRA/pull/12098)]
* Fixed sprite barrels ignoring turret/actor orientation in previews. [[#12155](https://github.com/OpenRA/OpenRA/pull/12155)]
* Fixed some aspects of the carryall logic. [[#12396](https://github.com/OpenRA/OpenRA/pull/12396)]
* Fixed another bug in the yaml merger. [[#12615](https://github.com/OpenRA/OpenRA/pull/12615)]
* Fixed various issues with the `AmbientSound` trait. [[#12672](https://github.com/OpenRA/OpenRA/pull/12672)]
* Fixed misleading exception message when an asset package cannot be loaded. [[#12790](https://github.com/OpenRA/OpenRA/pull/12790)]
* Fixed misleading crash messages when explicitly referenced files are missing. [[#12693](https://github.com/OpenRA/OpenRA/pull/12693)]
* Added support for switching to mods from other engine installations. [[#12600](https://github.com/OpenRA/OpenRA/pull/12600), [#12765](https://github.com/OpenRA/OpenRA/pull/12765), [#12795](https://github.com/OpenRA/OpenRA/pull/12795)]
* Fixed inconsistent `DisguiseToolTip` trait name (now `DisguiseTooltip`). [[#12875](https://github.com/OpenRA/OpenRA/pull/12875)]
* Added support for loading .mix files from .oramod archives. [[#12007](https://github.com/OpenRA/OpenRA/pull/12007)]
* Added support for customizing the initial facing of starting units. [[12434](https://github.com/OpenRA/OpenRA/pull/12434)]
* Added a new `InstantHit` projectile. [[#12548](https://github.com/OpenRA/OpenRA/pull/12548)]
* Added additional configuration options to `LaserZap` projectile. [[#11912](https://github.com/OpenRA/OpenRA/pull/11912), [#12068](https://github.com/OpenRA/OpenRA/pull/12068), [#12158](https://github.com/OpenRA/OpenRA/pull/12158)]
* Added support for target tracking to the `AreaBeam` projectile. [[#12158](https://github.com/OpenRA/OpenRA/pull/12158)]
* Added support for bouncing to the `Bullet` projectile. [[#12571](https://github.com/OpenRA/OpenRA/pull/12571), [#12684](https://github.com/OpenRA/OpenRA/pull/12684)]
* Added an `AllowSnapping` property to missile projectiles. [[#12377](https://github.com/OpenRA/OpenRA/pull/12377)]
* Added a `TargetDamageWarhead`. [[#12605](https://github.com/OpenRA/OpenRA/pull/12605)]
* Added support for disabling shadows to the `WithVoxel*` traits. [[#12062](https://github.com/OpenRA/OpenRA/pull/12062)]
* Added support for multiple fire animations in `WithInfantryBody`. [[#11974](https://github.com/OpenRA/OpenRA/pull/11974)]
* Added a new `RevealOnFire` trait to reveal actors that fire on another player. [[#12557](https://github.com/OpenRA/OpenRA/pull/12557)]
* Added a new `GrantConditionOnMovement` trait. [[#11886](https://github.com/OpenRA/OpenRA/pull/11886)]
* Added condition support to `AutoTargetIgnore`, `CashTrickler`, `Infiltrates`, and `Tooltip`. [[#11984](https://github.com/OpenRA/OpenRA/pull/11984), [#12358](https://github.com/OpenRA/OpenRA/pull/12358), [#12863](https://github.com/OpenRA/OpenRA/pull/12863), [#12681](https://github.com/OpenRA/OpenRA/pull/12681)]
* Added experience multipliers. [[#12572](https://github.com/OpenRA/OpenRA/pull/12572)]
* Added `MaxUnloadQueue` and `UnloadQueueCostModifier` to `Harvester`. [[#12645](https://github.com/OpenRA/OpenRA/pull/12645)]
* Added support for multiple cloak types on cargo-carrying actors. [[#12711](https://github.com/OpenRA/OpenRA/pull/12711)]
* Added support for tunnels, elevated bridges, jumpjet and subterranean units. [[#12577](https://github.com/OpenRA/OpenRA/pull/12577)]
* Added support for aircraft spawning from give-unit crates. [[#12730](https://github.com/OpenRA/OpenRA/pull/12730)]
* Added additional logging to improve debugging of out-of-memory crashes. [[#12014](https://github.com/OpenRA/OpenRA/pull/12014)]
* Moved the production icon and tooltip description from `Tooltip` to `Buildable`. [[#12141](https://github.com/OpenRA/OpenRA/pull/12141), [#12258](https://github.com/OpenRA/OpenRA/pull/12258)]
* Changed the actor vision system to improve support for several mod specific features. [[#12307](https://github.com/OpenRA/OpenRA/pull/12307), [#12308](https://github.com/OpenRA/OpenRA/pull/12308), [#12354](https://github.com/OpenRA/OpenRA/pull/12354), [#12355](https://github.com/OpenRA/OpenRA/pull/12355), [#12398](https://github.com/OpenRA/OpenRA/pull/12398), [#12411](https://github.com/OpenRA/OpenRA/pull/12411)]
* Changed the "upgrades" system to a more comprehensive and flexible "conditions" system. [[#12381](https://github.com/OpenRA/OpenRA/pull/12381), [#12396](https://github.com/OpenRA/OpenRA/pull/12396), [#12406](https://github.com/OpenRA/OpenRA/pull/12406), [#12448](https://github.com/OpenRA/OpenRA/pull/12448), [#12449](https://github.com/OpenRA/OpenRA/pull/12449), [#12451](https://github.com/OpenRA/OpenRA/pull/12451), [#12462](https://github.com/OpenRA/OpenRA/pull/12462), [#12477](https://github.com/OpenRA/OpenRA/pull/12477), [#12497](https://github.com/OpenRA/OpenRA/pull/12497), [#12625](https://github.com/OpenRA/OpenRA/pull/12625), [#12657](https://github.com/OpenRA/OpenRA/pull/12657), [#12671](https://github.com/OpenRA/OpenRA/pull/12671), [#12796](https://github.com/OpenRA/OpenRA/pull/12796), [#12719](https://github.com/OpenRA/OpenRA/pull/12719), [#12837](https://github.com/OpenRA/OpenRA/pull/12837)]
* Changed the locations of shared mod yaml/code/dlls in preparation for seperate mod runtimes in a future release. [[#11975](https://github.com/OpenRA/OpenRA/pull/11975), [#12268](https://github.com/OpenRA/OpenRA/pull/12268), [#12762](https://github.com/OpenRA/OpenRA/pull/12762), [#12175](https://github.com/OpenRA/OpenRA/pull/12175), [#12284](https://github.com/OpenRA/OpenRA/pull/12284), [#12287](https://github.com/OpenRA/OpenRA/pull/12287), [#12678](https://github.com/OpenRA/OpenRA/pull/12678), [#12757](https://github.com/OpenRA/OpenRA/pull/12757)]
* Changed several aspects of the underlying activity code in preparation for future fixes. [[#12315](https://github.com/OpenRA/OpenRA/pull/12315), [#12461](https://github.com/OpenRA/OpenRA/pull/12461)]
* Changed `SupportPower` target designation sequences' defaults to 'null'. [[#12751](https://github.com/OpenRA/OpenRA/pull/12751), [#12782](https://github.com/OpenRA/OpenRA/pull/12782)]
* Changed `Bullet.Angle` field to `LaunchAngle`. [[#12004](https://github.com/OpenRA/OpenRA/pull/12004)]
* Changed `Cloak` to not force-disable itself when the actor is critically damaged. Use `GrantConditionOnDamageState` if you want to reenable this behaviour. [[#12759](https://github.com/OpenRA/OpenRA/pull/12759), [#12885](https://github.com/OpenRA/OpenRA/pull/12885)]
* Replaced an exception with a debug log message when the game is unable to place a starting unit on a map. [[#12179](https://github.com/OpenRA/OpenRA/pull/12179)]
* Replaced `WithBuildingExplosion` with footprint support on `Explodes`. Be aware that there is no automatic update rule for this change and it will require manual intervention. [[#12338](https://github.com/OpenRA/OpenRA/pull/12338)]
* Replaced the `CaptureAmount` setting from `CashTrickler` with a new `GivesCashOnCapture` trait. [[#12358](https://github.com/OpenRA/OpenRA/pull/12358)]
* Replaced the `JamsRadar` trait with support for conditions on `ProvidesRadar`. Please be aware that the upgrade rule cannot fully do the migration itself, some manual intervention is required. [[#12503](https://github.com/OpenRA/OpenRA/pull/12503)]
* Removed the non-functional `AllowPortForward` and `Server.Timeout` parameters from the dedicated server. [[#12323](https://github.com/OpenRA/OpenRA/pull/12323), [#12460](https://github.com/OpenRA/OpenRA/pull/12460)]
* Removed deprecated upgrade rules. [[#12804](https://github.com/OpenRA/OpenRA/pull/12804)]

**Lua API**
-------------------------
* Fixed helicopters ignoring the specified helipad when ordered to return to base via Lua. [[#12162](https://github.com/OpenRA/OpenRA/pull/12162)]
* Fixed aircraft not being able to perform the `Hunt` activity. [[#13020](https://github.com/OpenRA/OpenRA/pull/13020)]
* Added support for subtraction of two CPos in Lua. [[#12156](https://github.com/OpenRA/OpenRA/pull/12156)]
* Added support for applying a target flash to actors through lua. [[#12112](https://github.com/OpenRA/OpenRA/pull/12112)]
* Added support for querying the terrain type of a cell. [[#12769](https://github.com/OpenRA/OpenRA/pull/12769)]
* Removed deprecated Lua APIs. [[#12804](https://github.com/OpenRA/OpenRA/pull/12804)]

**Packaging & Utility**
-------------------------
* Fixed the Dune 2000 map importer generating the wrong spicebloom actors. [[#12584](https://github.com/OpenRA/OpenRA/pull/12584)]
* Fixed various quality issues with the .deb packaging. [[#12524#](https://github.com/OpenRA/OpenRA/pull/12524)]
* Fixed the Windows installer allowing installation when .NET 4.5 is not available. [[#12491](https://github.com/OpenRA/OpenRA/pull/12491)]
* Fixed unnecessary dependencies on the `Maxmind.GeoIP` and `Newtonsoft.Json` libraries. [[#12702](https://github.com/OpenRA/OpenRA/pull/12702)]
* Added Open Age Ratings Service metadata to Linux packages. [[#12044](https://github.com/OpenRA/OpenRA/pull/12044)]
* Added support for `liblua` installations in `/opt/local/` and `/usr/lib/mipsel-linux-gnu`. [[#12631](https://github.com/OpenRA/OpenRA/pull/12631), [#12441](https://github.com/OpenRA/OpenRA/pull/12441)]
* Added Lint checks for invalid map rules and projectile launch angles. [[#12136](https://github.com/OpenRA/OpenRA/pull/12136), [#12004](https://github.com/OpenRA/OpenRA/pull/12004)]
* Added new utility commands `--resolved-rules`, `--resolved-sequences`, and `--resolved-weapons`. [[#12377](https://github.com/OpenRA/OpenRA/pull/12377)].
* Added a Lua API and auto-complete description generator for ZeroBrane Studio. [[#11686](https://github.com/OpenRA/OpenRA/pull/11686)]
* Changed `fixheader.exe` to set the `LargeAddressAware` on binaries built using the Makefile. [[#12138](https://github.com/OpenRA/OpenRA/pull/12138)]
* Updated the bundled `SharpFont` library to version 4.0.1. [[#11932](https://github.com/OpenRA/OpenRA/pull/11932)]
* Updated the bundled `SDL2` library to version 2.0.5 on Windows and OSX. [[#12546](https://github.com/OpenRA/OpenRA/pull/12546), [#12501](https://github.com/OpenRA/OpenRA/pull/12501)]

20161019
------------------

* Fixed the game speed option not working correctly in multiplayer. [[#12261](https://github.com/OpenRA/OpenRA/pull/12261)]
* Fixed a desync caused by GPS in Red Alert. [[#12260](https://github.com/OpenRA/OpenRA/pull/12260)]


20161015
------------------

**General Improvements**

* Fixed a persistent crash-on-start after selecting the "Output disabled" audio device option. [[11757](https://github.com/OpenRA/OpenRA/pull/11757), [#11878](https://github.com/OpenRA/OpenRA/pull/11878)]
* Fixed a crash when opening the in-game menu (hitting `ESC` very often). [[#11404](https://github.com/OpenRA/OpenRA/pull/11404)]
* Fixed a crash when opening the settings menu on systems that have audio devices containing special characters. [[#11183](https://github.com/OpenRA/OpenRA/pull/11183), [#12167](https://github.com/OpenRA/OpenRA/pull/12167)]
* Fixed a crash in the replay browser when a player manually installs replays from a different mod. [[#11241](https://github.com/OpenRA/OpenRA/pull/11241)]
* Fixed a crash when hovering over a players name in the score screen after the player has disconnected. [[#11447](https://github.com/OpenRA/OpenRA/pull/11447)]
* Fixed the screen border and other UI disappearing prematurely when starting a mission or replay. [[#11370](https://github.com/OpenRA/OpenRA/pull/11370)]
* Fixed an exploit that allowed C4 demolition to be cancelled by undeploying a construction yard. [[#11257](https://github.com/OpenRA/OpenRA/pull/11257)]
* Fixed an issue that could make active service depots unsellable and uncapturable. [[#11619](https://github.com/OpenRA/OpenRA/pull/11619)]
* Fixed aircraft remaining on the ground after their airfield has been sold. [[#11620](https://github.com/OpenRA/OpenRA/pull/11620)]
* Fixed civilian actors triggering give-unit crates. [[#11574](https://github.com/OpenRA/OpenRA/pull/11574)]
* Fixed incorrect production timer display in replays. [[#11905](https://github.com/OpenRA/OpenRA/pull/11905)]
* Fixed overlapping unit command audio. [[#11781](https://github.com/OpenRA/OpenRA/pull/11781)]
* Fixed screen-grab scrolling with the right mouse button ordering units or deleting actors in the map editor. [[#11879](https://github.com/OpenRA/OpenRA/pull/11879), [#11941](https://github.com/OpenRA/OpenRA/pull/11941)]
* Fixed the "Silos needed" warning triggering too often. [[#11923](https://github.com/OpenRA/OpenRA/pull/11923)]
* Fixed repaired MCV husks losing their faction history. [[#11918](https://github.com/OpenRA/OpenRA/pull/11918)]
* Fixed being able to write in the non-functional text input field when viewing replays [[#11957](https://github.com/OpenRA/OpenRA/pull/11957)]
* Fixed being able to activate the Attack-move and Guard cursors when no selected units accept these commands. [[#11637](https://github.com/OpenRA/OpenRA/pull/11637)]
* Fixed external capturing being able to cancel production queues. [[#11951](https://github.com/OpenRA/OpenRA/pull/11951)]
* Fixed transformed MCVs being unable to undeploy in situations with multiple construction yards. [[#11951](https://github.com/OpenRA/OpenRA/pull/11951)]
* Fixed an issue with the income graph display in the observer stats window. [[#11970](https://github.com/OpenRA/OpenRA/pull/11970)]
* Fixed hotkeys for closing the chat window in replays. [[#12036](https://github.com/OpenRA/OpenRA/pull/12036)]
* Fixed an issue that could make helipads and service depots un-sellable. [[#12051](https://github.com/OpenRA/OpenRA/pull/12051)]
* Fixed an issue that could cause music tracks to stop/skip. [[#12041](https://github.com/OpenRA/OpenRA/pull/12041)]
* Fixed a number of issues affecting game servers. [[#12026](https://github.com/OpenRA/OpenRA/pull/12026), [#12066](https://github.com/OpenRA/OpenRA/pull/12066), [#12074](https://github.com/OpenRA/OpenRA/pull/12074), [#12075](https://github.com/OpenRA/OpenRA/pull/12075), [#12076](https://github.com/OpenRA/OpenRA/pull/12076)]
* Fixed crash when attempting to load a replay with incorrect permissions. [[#12038](https://github.com/OpenRA/OpenRA/pull/12038)]
* Fixed being able to repair stuck units from long distance. [[#12085](https://github.com/OpenRA/OpenRA/pull/12085)]
* Fixed an integer overflow during 3D coordinate calculations. [[#12107](https://github.com/OpenRA/OpenRA/pull/12107)]
* Fixed a crash when the client receives an unknown order. [[#12116](https://github.com/OpenRA/OpenRA/pull/12116)]
* Added a new game content installer, with support for FMVs, expansion disks, and the Origin digital installs. [[#11375](https://github.com/OpenRA/OpenRA/pull/11375), [#11458](https://github.com/OpenRA/OpenRA/pull/11458), [#11461](https://github.com/OpenRA/OpenRA/pull/11461), [#11462](https://github.com/OpenRA/OpenRA/pull/11462), [#11467](https://github.com/OpenRA/OpenRA/pull/11467), [#11475](https://github.com/OpenRA/OpenRA/pull/11475), [#11522](https://github.com/OpenRA/OpenRA/pull/11522), [#11536](https://github.com/OpenRA/OpenRA/pull/11536), [#11545](https://github.com/OpenRA/OpenRA/pull/11545), [#11623](https://github.com/OpenRA/OpenRA/pull/11623), [#11654](https://github.com/OpenRA/OpenRA/pull/11654), [#11745](https://github.com/OpenRA/OpenRA/pull/11745), [#11771](https://github.com/OpenRA/OpenRA/pull/11771), [#11842](https://github.com/OpenRA/OpenRA/pull/11842), [#11890](https://github.com/OpenRA/OpenRA/pull/11890), [#11961](https://github.com/OpenRA/OpenRA/pull/11961), [#12219](https://github.com/OpenRA/OpenRA/pull/12219), [#12029](https://github.com/OpenRA/OpenRA/pull/12029), [#12027](https://github.com/OpenRA/OpenRA/pull/12027)]
* Added hotkeys for the music player, map-position bookmarks, moving to map edges, and queuing five units at once. [[#11118](https://github.com/OpenRA/OpenRA/pull/11118), [#11136](https://github.com/OpenRA/OpenRA/pull/11136), [#11130](https://github.com/OpenRA/OpenRA/pull/11130), [#11298](https://github.com/OpenRA/OpenRA/pull/11298), [#11604](https://github.com/OpenRA/OpenRA/pull/11604), [#12030](https://github.com/OpenRA/OpenRA/pull/12030)]
* Added support for configuring the scroll behavior for middle- and right-mouse buttons. [[#11148](https://github.com/OpenRA/OpenRA/pull/11148)]
* Added timestamps to exception logs. [[#11589](https://github.com/OpenRA/OpenRA/pull/11589)]
* Added a ready checkbox for spectating admins in the lobby. [[#11559](https://github.com/OpenRA/OpenRA/pull/11559)]
* Added support for player experience ("score" based on more than just kills/deaths) tracking. [[#11627](https://github.com/OpenRA/OpenRA/pull/11627/), [#11723](https://github.com/OpenRA/OpenRA/pull/11723), [#11902](https://github.com/OpenRA/OpenRA/pull/11902), [#12037](https://github.com/OpenRA/OpenRA/pull/12037), [#11990](https://github.com/OpenRA/OpenRA/pull/11990)]
* Added spectators to the player list. [[#11952](https://github.com/OpenRA/OpenRA/pull/11952)]
* Added a chat notification reporting (co-op) mission briefings to the multiplayer lobby. [[#11993](https://github.com/OpenRA/OpenRA/pull/11993)]
* Added timestamps to the filenames of exception and syncreport logfiles. [[#11985](https://github.com/OpenRA/OpenRA/pull/11985), [#12056](https://github.com/OpenRA/OpenRA/pull/12056), [#12077](https://github.com/OpenRA/OpenRA/pull/12077)]
* Improved behaviour of the lobby options: improved notifications and customizations persist between map changes. [[#11152](https://github.com/OpenRA/OpenRA/pull/11152), [#11176](https://github.com/OpenRA/OpenRA/pull/11176), [#11364](https://github.com/OpenRA/OpenRA/pull/11364), [#11451](https://github.com/OpenRA/OpenRA/pull/11451), [#11556](https://github.com/OpenRA/OpenRA/pull/11556), [#11705](https://github.com/OpenRA/OpenRA/pull/11705), [#11838](https://github.com/OpenRA/OpenRA/pull/11838)]
* Improved behaviour of the server password dialog. [[#11533](https://github.com/OpenRA/OpenRA/pull/11533)]
* Improved unit pathfinding and movement behaviour. [[#11470](https://github.com/OpenRA/OpenRA/pull/11470), [#11776](https://github.com/OpenRA/OpenRA/pull/11776), [#11788](https://github.com/OpenRA/OpenRA/pull/11788), [#11889](https://github.com/OpenRA/OpenRA/pull/11889)]
* Improved behaviour of civilians and other wandering units. [[#11515](https://github.com/OpenRA/OpenRA/pull/11515)]
* Improved aircraft reloading behaviour. [[#11393](https://github.com/OpenRA/OpenRA/pull/11393), [#11956](https://github.com/OpenRA/OpenRA/pull/11956), [#11982](https://github.com/OpenRA/OpenRA/pull/11982), [#12102](https://github.com/OpenRA/OpenRA/pull/12102)]
* Improved AI behaviour of MCVs and production. [[#11463](https://github.com/OpenRA/OpenRA/pull/11463), [#11807](https://github.com/OpenRA/OpenRA/pull/11807), [#12214](https://github.com/OpenRA/OpenRA/pull/12214)]
* Improved UPnP support for hosting local servers. [[#11286](https://github.com/OpenRA/OpenRA/pull/11286), [#11535](https://github.com/OpenRA/OpenRA/pull/11535), [#11580](https://github.com/OpenRA/OpenRA/pull/11580), [#11602](https://github.com/OpenRA/OpenRA/pull/11602), [#11694](https://github.com/OpenRA/OpenRA/pull/11694), [#11783](https://github.com/OpenRA/OpenRA/pull/11783), [#11832](https://github.com/OpenRA/OpenRA/pull/11832)]
* Improved shading around player-colored text to improve contrast. [[#11693](https://github.com/OpenRA/OpenRA/pull/11693)]
* Changed smudges/craters to not spawn under structures or vehicles. [[#11592](https://github.com/OpenRA/OpenRA/pull/11592), [#11207](https://github.com/OpenRA/OpenRA/pull/11207), [#11721](https://github.com/OpenRA/OpenRA/pull/11721), [#11924](https://github.com/OpenRA/OpenRA/pull/11924), [#12094](https://github.com/OpenRA/OpenRA/pull/12094)]
* Changed tactical overlays (beacons, rallypoints etc.) to draw above the fog and shroud when spawned on a revealed cell. [[#11862](https://github.com/OpenRA/OpenRA/pull/11862), [#11888](https://github.com/OpenRA/OpenRA/pull/11888), [#11901](https://github.com/OpenRA/OpenRA/pull/11901), [#12144](https://github.com/OpenRA/OpenRA/pull/12144), [#12169](https://github.com/OpenRA/OpenRA/pull/12169), [#12168](https://github.com/OpenRA/OpenRA/pull/12168), [#12070](https://github.com/OpenRA/OpenRA/pull/12070), [#12071](https://github.com/OpenRA/OpenRA/pull/12071)]
* Changed the hide map crate to not be available when explored map is enabled. [[#11473](https://github.com/OpenRA/OpenRA/pull/11473)]
* Changed `Basic` and `Combat` observer stats to include `Assets Destroyed/Lost` instead of the `K/D` ratio. [[#11645](https://github.com/OpenRA/OpenRA/pull/11645)]
* Changed screenshot filenames to include milliseconds. [[#11790](https://github.com/OpenRA/OpenRA/pull/11790)]
* Changed the names of the two fullscreen modes to clarify their purpose. [[#12050](https://github.com/OpenRA/OpenRA/pull/12050)]

**Tiberian Dawn**

* Fixed the AI not building repair pads, preventing it from building replacement MCVs. [[#11059](https://github.com/OpenRA/OpenRA/pull/11059)]
* Fixed incorrect player color in the guard tower make animation. [[#11245](https://github.com/OpenRA/OpenRA/pull/11245)]
* Fixed a collection of mission script and polish issues. [[#11302](https://github.com/OpenRA/OpenRA/pull/11302), [#11303](https://github.com/OpenRA/OpenRA/pull/11303), [#11328](https://github.com/OpenRA/OpenRA/pull/11328), [#11329](https://github.com/OpenRA/OpenRA/pull/11329), [#11399](https://github.com/OpenRA/OpenRA/pull/11399), [#11634](https://github.com/OpenRA/OpenRA/pull/11634), [#11680](https://github.com/OpenRA/OpenRA/pull/11680)]
* Fixed Nod delivery aircraft circling at the edge of the map. [[#11871](https://github.com/OpenRA/OpenRA/pull/11871)]
* Fixed the artillery explosion sound. [[#11592](https://github.com/OpenRA/OpenRA/pull/11592)]
* Fixed incorrect position of the "sound muted" label in the music player. [[#11906](https://github.com/OpenRA/OpenRA/pull/11906)]
* Fixed "Jump to last radar event" hotkey not working for spectators. [[#12021](https://github.com/OpenRA/OpenRA/pull/12021)]
* Added missions GDI 7 and Nod 7a, 7b, 7c, 8a, 8b and 9 [[#11090](https://github.com/OpenRA/OpenRA/pull/11090), [#11094](https://github.com/OpenRA/OpenRA/pull/11094), [#11235](https://github.com/OpenRA/OpenRA/pull/11235), [#11368](https://github.com/OpenRA/OpenRA/pull/11368) [#11281](https://github.com/OpenRA/OpenRA/pull/11281), [#11280](https://github.com/OpenRA/OpenRA/pull/11280), [#11283](https://github.com/OpenRA/OpenRA/pull/11283), [#11306](https://github.com/OpenRA/OpenRA/pull/11306), [#11347](https://github.com/OpenRA/OpenRA/pull/11347), [#11471](https://github.com/OpenRA/OpenRA/pull/11471), [#11994](https://github.com/OpenRA/OpenRA/pull/11994), [#12084](https://github.com/OpenRA/OpenRA/pull/12084)]
* Added support for flame weapons igniting trees. [[#11180](https://github.com/OpenRA/OpenRA/pull/11180)]
* Added civilian actors Moebius, Chan and Delphi for use in missions. [[#11397](https://github.com/OpenRA/OpenRA/pull/11397)]
* Changed infantry death animations to match the original game. [[#11328](https://github.com/OpenRA/OpenRA/pull/11328)]
* Changed civilians to slowly wander around the map. [[#11520](https://github.com/OpenRA/OpenRA/pull/11520)]
* Changed footprints of several tall structures. [[#11373](https://github.com/OpenRA/OpenRA/pull/11373)]
* Changed balancing. [[#11550](https://github.com/OpenRA/OpenRA/pull/11550), [#11758](https://github.com/OpenRA/OpenRA/pull/11758)]
  * APC AA Gun projectile speed increase from 1c6 to 2c0.
  * Flame Tank damage vs light increase from 67 to 100.
  * Flame Tank explosion damage increase from 100 to 115.
  * Flame Tank damage spread increase from 341 to 400.
  * Repair Pad HP increase from 600 to 700.
  * Artillery Turn Speed increased from 2 to 4.
  * MCV HP increase from 950 to 1200.
  * Concrete Wall price increase from 100 to 150.
  * Concrete Wall build time increase from 3 to 8 seconds.
  * Hummvee/Buggy damage vs wood reduced from 20 to 10.
  * Hummvee/Buggy damage vs armor reduced from 15 to 10.
  * SAM site cost reduced from 700 to 650.
  * SAM site construction time reduced from 32 to 28.
  * Oil Derrick HP increased from 500 to 1000.
  * Hospital HP increased from 1000 to 2500.
  * Bio Lab HP Increased from 1000 to 2500.
* Removed unused `Paradrop` trait from the C17 cargo plane. [[#11992](https://github.com/OpenRA/OpenRA/pull/11992)]

**Red Alert**

* Fixed a crash when loading/unloading pillboxes while they force fire. [[#11577](https://github.com/OpenRA/OpenRA/pull/11577)]
* Fixed the prerequisite of the supply truck being displayed. [[#11231](https://github.com/OpenRA/OpenRA/pull/11231/)]
* Fixed minelayer reloading sound being heard by everyone. [[#11236](https://github.com/OpenRA/OpenRA/issues/11236)]
* Fixed sound of exploding V2 rocket launchers. [[#11292](https://github.com/OpenRA/OpenRA/pull/11292)]
* Fixed giant ants and zombies being able to be trained from kennel. [[#11944](https://github.com/OpenRA/OpenRA/pull/11944)]
* Fixed dogs being able to instantly kill giant ants. [[#11945](https://github.com/OpenRA/OpenRA/pull/11945)]
* Fixed footprints of several tall structures. [[#11373](https://github.com/OpenRA/OpenRA/pull/11373)]
* Fixed a collection of mission script and polish issues. [[#11361](https://github.com/OpenRA/OpenRA/pull/11361), [#11666](https://github.com/OpenRA/OpenRA/pull/11666), [#11800](https://github.com/OpenRA/OpenRA/pull/11800), [#11930](https://github.com/OpenRA/OpenRA/pull/11930), [#11636](https://github.com/OpenRA/OpenRA/pull/11636), [#11704](https://github.com/OpenRA/OpenRA/pull/11704)]
* Fixed incorrect GPS icon positions for units inside transports. [[#11867](https://github.com/OpenRA/OpenRA/pull/11867)]
* Fixed incorrectly displayed bounty values for units inside transports. [[#11868](https://github.com/OpenRA/OpenRA/pull/11868)]
* Added support for flame weapons igniting trees. [[#11377](https://github.com/OpenRA/OpenRA/pull/11377), [#11408](https://github.com/OpenRA/OpenRA/pull/11408), [#11696](https://github.com/OpenRA/OpenRA/pull/11696)]
* Added a "Lonestar AI" to Fort Lonestar. [[#10946](https://github.com/OpenRA/OpenRA/pull/10946/)]
* Added gate actors for mappers. [[#10613](https://github.com/OpenRA/OpenRA/pull/10613), [#11369](https://github.com/OpenRA/OpenRA/pull/11369)]
* Added the co-op missions "Evacuation", "Exodus" and "Infiltration" (ported to Lua). [[#11316](https://github.com/OpenRA/OpenRA/pull/11316), [#11679](https://github.com/OpenRA/OpenRA/pull/11679), [#11702](https://github.com/OpenRA/OpenRA/pull/11702), [#1298](https://github.com/OpenRA/OpenRA/pull/12198), [#12046](https://github.com/OpenRA/OpenRA/pull/12046), [#12160](https://github.com/OpenRA/OpenRA/pull/12160), [#12220](https://github.com/OpenRA/OpenRA/pull/12220)]
* Added new singleplayer mission Allies 04. [[#11658](https://github.com/OpenRA/OpenRA/pull/11658)]
* Added group order support to mine layers. [[#11801](https://github.com/OpenRA/OpenRA/pull/11801)]
* Added new GPS icons for the oil derrick, hospital and biolab tech buildings. [[#11883](https://github.com/OpenRA/OpenRA/pull/11883)]
* Added showing the accumulated bounty for transports carrying passengers. [[#11868](https://github.com/OpenRA/OpenRA/pull/11868)]
* Improved smoothness of keyboard and screen-edge scrolling. [[#11605](https://github.com/OpenRA/OpenRA/pull/11605)]
* Changed shroud to get explored on first GPS launch, ignoring power/radar. [[#11968](https://github.com/OpenRA/OpenRA/pull/11968)]
* Changed the order of fake buildings in the build palette to match their real counterparts. [[#11379](https://github.com/OpenRA/OpenRA/pull/11379)]
* Changed RA grenadier UI ordering. [[#11330](https://github.com/OpenRA/OpenRA/pull/11330/)]
* Changed the 'Training' sound to 'Building' for all queues except Infantry. [[#11635](https://github.com/OpenRA/OpenRA/pull/11635)]
* Changed the flak truck's weapon to use the flak explosion animation against ground targets. [[#11411](https://github.com/OpenRA/OpenRA/pull/11411)]
* Changed civilians to slowly wander around the map. [[#11520](https://github.com/OpenRA/OpenRA/pull/11520)]
* Improved visibility of support power timers for dark player colors. [[#11647](https://github.com/OpenRA/OpenRA/pull/11647)]
* Removed some unused sprite sequence definitions. [[#11680](https://github.com/OpenRA/OpenRA/pull/11680)]
* Changed maps:
  * Fixed tiling errors and resource placement on `Cold Front`. [[#11272](https://github.com/OpenRA/OpenRA/pull/11272/)]
  * Changed spawn point ordering and other aesthentic and balance changes on several maps. [[#11876](https://github.com/OpenRA/OpenRA/pull/11876)]
  * Added 4 player map [Operation: Goldmine](http://resource.openra.net/maps/14344/) by Madness. [[#11372](https://github.com/OpenRA/OpenRA/pull/11372)]
  * Added `Barren Land`, `Desert Rats`, `Tandem`, `Crossfire`, `Pie of Animosity`, `Hypothermia`, `Nine Lives` and `Imminent Destruction`. [[#11893](https://github.com/OpenRA/OpenRA/pull/11893), [#11931](https://github.com/OpenRA/OpenRA/pull/11931)]
  * Replaced `Snowy Ridge` with `Icy Ridge`. [[#11893](https://github.com/OpenRA/OpenRA/pull/11893)]
  * Replaced `Calm before the storm` with `X-Lake`. [[#11893](https://github.com/OpenRA/OpenRA/pull/11893)]
  * Replaced `Great Sahara` with `Great Sahara 2`. [[#11893](https://github.com/OpenRA/OpenRA/pull/11893)]
  * Removed `Equal Opportunity`, `First come, First served`, `Marooned II` and `Suffrage`. [[#11893](https://github.com/OpenRA/OpenRA/pull/11893)]
* Changed balancing:
  * Reduced the range of the Artillery from 14 to 12 cells. [[#11249](https://github.com/OpenRA/OpenRA/pull/11249)]
  * Added slow self-healing to the harvester. [[#11254](https://github.com/OpenRA/OpenRA/pull/11254)]
  * Added a fake service depot to France. [[#11379](https://github.com/OpenRA/OpenRA/pull/11379)]
  * Reduced effectiveness of demo truck against air targets. [[#11253](https://github.com/OpenRA/OpenRA/pull/11253), [#11734](https://github.com/OpenRA/OpenRA/pull/11734)]
  * Reduced flamethrower and flame tower damage effectiveness against concrete walls and bridges from 50% down to 20%. [[#11910](https://github.com/OpenRA/OpenRA/pull/11910)]
  * Increased rocket soldier damage effectiveness against concrete walls and bridges from 20% up to 50%. [[#11910](https://github.com/OpenRA/OpenRA/pull/11910)]
  * Increased range limit and effectiveness of MiG missiles. [[#11337](https://github.com/OpenRA/OpenRA/pull/11337)]
  * Increased range, range limit, effectiveness and salvo size of Longbow ground missiles. [[#11337](https://github.com/OpenRA/OpenRA/pull/11337)]
  * Increased effectiveness of grenadiers against heavy armor from 5 to 25%. [[#11549](https://github.com/OpenRA/OpenRA/pull/11549)]
  * Increased range and range limit of Longbow air missiles. [[#11337](https://github.com/OpenRA/OpenRA/pull/11337)]
  * Ants are now uncrushable. [[#11542](https://github.com/OpenRA/OpenRA/pull/11542)]
  * Landing Craft can now travel on beach tiles for improved loading and unloading. [[#11594](https://github.com/OpenRA/OpenRA/pull/11594)]
  * GPS power is now disabled when the Tech Center is powered down. [[#11018](https://github.com/OpenRA/OpenRA/pull/11018/)]
  * Reduced Camo pillbox health from 600 to 450. [[#12040](https://github.com/OpenRA/OpenRA/pull/12040)]
  * Increased mammoth tank speed from 42 to 50. [[#12040](https://github.com/OpenRA/OpenRA/pull/12040)]
  * Reduced Missile Sub price from 2400 to 2000. [[#12106](https://github.com/OpenRA/OpenRA/pull/12106)]
  * Reduced Missile Sub ground missile damage from 30 to 25. [[#12106](https://github.com/OpenRA/OpenRA/pull/12106)]
  * Increased Missile Sub ground missile speed and lowered angle. [[#12106](https://github.com/OpenRA/OpenRA/pull/12106)]
  * Added AA missile to Missile Sub. [[#12106](https://github.com/OpenRA/OpenRA/pull/12106)]
  * Added ability for spies to infiltrate and reveal fake buildings. [[#12086](https://github.com/OpenRA/OpenRA/pull/12086)]

**Dune 2000**

* Fixed the grenadier's attack and stand animations. [[#11965](https://github.com/OpenRA/OpenRA/pull/11965/)]
* Fixed the creeps base on the Dune 2000 shellmap being in low power mode. [[#11342](https://github.com/OpenRA/OpenRA/pull/11342/)]
* Fixed a crash when loading the shellmap in the map editor. [[#11290](https://github.com/OpenRA/OpenRA/pull/11290)]
* Fixed craters not appearing on top of concrete slabs. [[#11207](https://github.com/OpenRA/OpenRA/pull/11207)]
* Fixed tiling errors in the map "Desert Twister". [[#11780](https://github.com/OpenRA/OpenRA/pull/11780)]
* Fixed Starport dropship circling at the edge of the map. [[#11871](https://github.com/OpenRA/OpenRA/pull/11871)]
* Fixed errors in the infantry sprite sequences. [[#11949](https://github.com/OpenRA/OpenRA/pull/11949)]
* Fixed the admin indicator in the lobby being cut off. [[#12080](https://github.com/OpenRA/OpenRA/pull/12080)]
* Added the new maps "Lynch Pass" and "Cliffmaze". [[#11390](https://github.com/OpenRA/OpenRA/pull/11390), [#11511](https://github.com/OpenRA/OpenRA/pull/11511)]
* Added support for using a Gruntmods installation as a source for asset installation on Windows. [[#11587](https://github.com/OpenRA/OpenRA/pull/11587)]
* Added new mission Atreides 03b. [[#11706](https://github.com/OpenRA/OpenRA/pull/11706)]
* Improved the "Primary Building" tag rendering. [[#11565](https://github.com/OpenRA/OpenRA/pull/11565/)]
* Changed assets to require data from the v1.06 patch. [[#11587](https://github.com/OpenRA/OpenRA/pull/11587), [#11872](https://github.com/OpenRA/OpenRA/pull/11872)]
* Changed the trajectory of large missiles to be more ballistic. [[#11293](https://github.com/OpenRA/OpenRA/pull/11293/)]
* Changed balancing:
  * Increased elite unit healing rate [[#11586](https://github.com/OpenRA/OpenRA/pull/11586)]
  * Fixed the `Sardaukar`'s prerequisites. [[#12003](https://github.com/OpenRA/OpenRA/pull/12003)]

**Engine / Modding**

* Fixed a crash when a single-turreted actor with multiple `SpawnActorOnDeath` traits is killed. [[#11578](https://github.com/OpenRA/OpenRA/pull/11578)]
* Fixed a crash in `FrozenUnderFog` in when a building has no unpathable tiles. [[#11270](https://github.com/OpenRA/OpenRA/pull/11270)]
* Fixed a crash when support powers were granted by actors that don't occupy space. [[#11514](https://github.com/OpenRA/OpenRA/pull/11514)]
* Fixed a crash when flipped sprites are added to the world. [[#11206](https://github.com/OpenRA/OpenRA/pull/11206)]
* Fixed an infinite loop in the d2k sandworm code. [[#11670](https://github.com/OpenRA/OpenRA/pull/11670)]
* Fixed incorrect filenames and line numbers reported in some yaml errors. [[#11395](https://github.com/OpenRA/OpenRA/pull/11395), [#11464](https://github.com/OpenRA/OpenRA/pull/11464)]
* Fixed sound.log warnings about non-existent sound notifications in the mod chooser. [[#11182](https://github.com/OpenRA/OpenRA/pull/11182)]
* Fixed a collection of code issues discovered by Coverity. [[#11137](https://github.com/OpenRA/OpenRA/pull/11137), [#11138](https://github.com/OpenRA/OpenRA/pull/11138), [#11139](https://github.com/OpenRA/OpenRA/pull/11139), [#11140](https://github.com/OpenRA/OpenRA/pull/11140), [#11141](https://github.com/OpenRA/OpenRA/pull/11141), [#11223](https://github.com/OpenRA/OpenRA/pull/11223)]
* Fixed barrel recoil ignoring fire delays. [[#11120](https://github.com/OpenRA/OpenRA/pull/11120)]
* Fixed incorrect direct hit checks in `CreateEffectWarhead`. [[#11192](https://github.com/OpenRA/OpenRA/pull/11192)]
* Fixed OpenAL sound devices not being closed when exiting the game. [[#11744](https://github.com/OpenRA/OpenRA/pull/11744)]
* Fixed the asset browser rendering when the shellmap is disabled. [[#11630](https://github.com/OpenRA/OpenRA/pull/11630)]
* Fixed `WithParachute` shadow rendering in heightmap-enabled mods. [[#11291](https://github.com/OpenRA/OpenRA/pull/11291), [#11356](https://github.com/OpenRA/OpenRA/pull/11356)]
* Fixed crate parachuting behaviour in heightmap-enabled mods [[#11899](https://github.com/OpenRA/OpenRA/pull/11899)]
* Fixed `ProvidesPrerequisite` not refreshing the tech tree on owner change. [[#11194](https://github.com/OpenRA/OpenRA/pull/11194), [#11374](https://github.com/OpenRA/OpenRA/pull/11374)]
* Fixed an off-by-one error in `Utils.NormalizeFacing`. [[#11948](https://github.com/OpenRA/OpenRA/pull/11948)]
* Fix `LaserZap` effects not being removed if `HitAnim` is not defined. [[#12110](https://github.com/OpenRA/OpenRA/pull/12110)]
* Moved the resource tick logic from `PlayerResources` to `IngameCashCounterLogic`. [[#11907](https://github.com/OpenRA/OpenRA/pull/11907)]
* Added support for per-pixel depth metadata and rendering. [[#11058](https://github.com/OpenRA/OpenRA/pull/11058), [#11091](https://github.com/OpenRA/OpenRA/pull/11091), [#11124](https://github.com/OpenRA/OpenRA/pull/11124), [#11791](https://github.com/OpenRA/OpenRA/pull/11791), [#11862](https://github.com/OpenRA/OpenRA/pull/11862), [#11864](https://github.com/OpenRA/OpenRA/pull/11864)]
* Added support for customizing TeslaZap effect duration. [[#11422](https://github.com/OpenRA/OpenRA/pull/11422)]
* Added support for custom vertical HitShape offsets. [[#11168](https://github.com/OpenRA/OpenRA/pull/11168)]
* Added support for overriding chat commands. [[#11543](https://github.com/OpenRA/OpenRA/pull/11543)](https://github.com/OpenRA/OpenRA/pull/11578)]
* Added support for random sequences to the `Missile` and `GravityBomb` projectiles. [[#11382](https://github.com/OpenRA/OpenRA/pull/11382)]
* Added support for attack animations and overlays to start playing before a weapon fires. [[#11428](https://github.com/OpenRA/OpenRA/pull/11428)]
* Added support for randomized death animations. [[#11772](https://github.com/OpenRA/OpenRA/pull/11772)]
* Added a flag allowing to display empty selection bars to the `ISelectionBar` interface, to be used in custom classes in third-party mods. [[#11881](https://github.com/OpenRA/OpenRA/pull/11881)]
* Improved error message when mod loading failed. [[#11563](https://github.com/OpenRA/OpenRA/pull/11563)]
* Improved in-game performance and memory usage. [[#11179](https://github.com/OpenRA/OpenRA/pull/11179), [#11376](https://github.com/OpenRA/OpenRA/pull/11376), [#11396](https://github.com/OpenRA/OpenRA/pull/11396)]
* Improved weapon min/max range and validity checks. [[#11459](https://github.com/OpenRA/OpenRA/pull/11459)]
* Improved exception message when loading an invalid map file. [[#11354](https://github.com/OpenRA/OpenRA/pull/11354)]
* Improved customization options for the beacon effect. [[#11216](https://github.com/OpenRA/OpenRA/pull/11216)]
* Improved customization options for support power speech notifications. [[#11483](https://github.com/OpenRA/OpenRA/pull/11483), [#11560](https://github.com/OpenRA/OpenRA/pull/11560), [#11989](https://github.com/OpenRA/OpenRA/pull/11989)]
* Removed update rules for versions older than `release-20160508`. [[#11381](https://github.com/OpenRA/OpenRA/pull/11381)]
* Trait changes (use OpenRA.Utility to automatically update your mod rules):
  * Split `WithSpriteControlGroup` from `SelectionDecorations` and added a new `WithTextControlGroup` trait. [[#11621](https://github.com/OpenRA/OpenRA/pull/11621), [#12079](https://github.com/OpenRA/OpenRA/pull/12079)]
  * Added a `WithTextDecoration` trait. [[#11565](https://github.com/OpenRA/OpenRA/pull/11565), [#11583](https://github.com/OpenRA/OpenRA/pull/11583)]
  * Added stance customizability to `SupportPowerChargeBar` and `SupportPowerTimer`. [[#11177](https://github.com/OpenRA/OpenRA/pull/11177), [#11946](https://github.com/OpenRA/OpenRA/pull/11946)]
  * Added `RestrictMCVDeploymentFallbackToBase` property to `HackyAI` to give some control over where MCVs deploy. [[#11463](https://github.com/OpenRA/OpenRA/pull/11463)]
  * Added squad exclusion to `HackyAI`. [[#11512](https://github.com/OpenRA/OpenRA/pull/11512)]
  * Added a CustomTerrainDebugOverlay. [[#11211](https://github.com/OpenRA/OpenRA/pull/11211)]
  * Added `UpgradeOnDamageState` trait for granting upgrades at specified DamageStates. [[#11299](https://github.com/OpenRA/OpenRA/pull/11299), [#11802](https://github.com/OpenRA/OpenRA/pull/11802), [#11816](https://github.com/OpenRA/OpenRA/pull/11816)]
  * Added a maximum limit to `InfiltrateForCash`. [[#11423](https://github.com/OpenRA/OpenRA/pull/11423)]
  * Added a `CanUndeploy` property to `DeployToUpgrade`. [[#11014](https://github.com/OpenRA/OpenRA/pull/11014)]
  * Added a `DummyAI` for Lua scripted skirmish bots. [[#10946](https://github.com/OpenRA/OpenRA/pull/10946/)]
  * Added a `DeathTypes` filter to `GivesBounty` and made showing the cash ticks optional. [[#11497](https://github.com/OpenRA/OpenRA/pull/11497)]
  * Added a `PlayerExperience` trait that works in conjunction with `PlayerExperienceModifier` from `GivesExperience` for player scoring. [[#11474](https://github.com/OpenRA/OpenRA/pull/11474), [#11629](https://github.com/OpenRA/OpenRA/pull/11629)]
  * Added a `WaterTerrainTypes` field to the `HackyAI`, `Parachutable` and `WithCrateBody` traits, in preparation of deprecating the `IsWater` flag on `TerrainType`. [[#11638](https://github.com/OpenRA/OpenRA/pull/11638), [#11960](https://github.com/OpenRA/OpenRA/pull/11960)]
  * Added an `UpgradeOnTerrain` trait for granting upgrades on specified terrain. [[#11380](https://github.com/OpenRA/OpenRA/pull/11380)]
  * Added an `ExitsDebugOverlay` and accompanying `ExitsDebugOverlayManager` trait to help visualize the exits used by structures. [[#11544](https://github.com/OpenRA/OpenRA/pull/11544)]
  * Added an `AttackOrderPower` support power. [[#11445](https://github.com/OpenRA/OpenRA/pull/11445)]
  * Added support for `TargetTypes` and `InvalidTargets` to the `LeaveSmudge` warhead. [[#11592](https://github.com/OpenRA/OpenRA/pull/11592)]
  * Added support for customizing the cursors used by `Captures` and `ExternalCaptures`. [[#11699](https://github.com/OpenRA/OpenRA/pull/11699)]
  * Added support for customizing the cursors used by `PortableChrono`. [[#11558](https://github.com/OpenRA/OpenRA/pull/11558)]
  * Added support for upgradeable / multiple Attack* traits using `AutoTarget`. [[#11276](https://github.com/OpenRA/OpenRA/pull/11276)]
  * Added support for playing a `LoseNotification` to old or new owner through `CaptureNotification` [[#11142](https://github.com/OpenRA/OpenRA/pull/11142)]
  * Added support for custom offsets in `WithShadow` and made the trait upgradeable. [[#11479](https://github.com/OpenRA/OpenRA/pull/11479)]
  * Added support for customizable vertical range in `UpgradeActorsNear`. [[#10630](https://github.com/OpenRA/OpenRA/pull/10630)]
  * Added support for custom facings to `LeavesTrails`. [[#11112](https://github.com/OpenRA/OpenRA/pull/11112), [#11596](https://github.com/OpenRA/OpenRA/pull/11596)]
  * Added upgrade support to `RejectsOrders`. [[#11497](https://github.com/OpenRA/OpenRA/pull/11497)]
  * Changed `Missile.RangeLimit` from duration (ticks) to distance (`WDist`). [[#11205](https://github.com/OpenRA/OpenRA/pull/11205)]
  * Changed the `ParticleDensityFactor` property of the `WeatherOverlay` trait from a floating-point number to an integer. [[#11641](https://github.com/OpenRA/OpenRA/pull/11641)]
  * Changed `AttackBomber` to be heightmap-aware. [[#11916](https://github.com/OpenRA/OpenRA/pull/11916)]
  * Renamed `C4Demolition` to `Demolition` and made the cursor configurable. [[#11294](https://github.com/OpenRA/OpenRA/pull/11294)]
  * Renamed `WithSmoke` to `WithDamageOverlay` and made the sequence not play in reverse. [[#11180](https://github.com/OpenRA/OpenRA/pull/11180)]
  * Renamed `FriendlyFire` on `GivesExperience` and `Stances` on `GivesBounty` to `ValidStances` [[#11561](https://github.com/OpenRA/OpenRA/pull/11561)]
  * Replaced `PoisonedByTiberium` and `DamagedWithoutFoundations` with a more general `DamagedByTerrain` trait. [[#11499](https://github.com/OpenRA/OpenRA/pull/11499), [#11653](https://github.com/OpenRA/OpenRA/pull/11653), [#11634](https://github.com/OpenRA/OpenRA/pull/11634)]
  * Replaced the `CustomBuildTimeValue` trait with `BuildDuration` and `BuildDurationModifier` fields on the `Buildable` trait. [[#11311](https://github.com/OpenRA/OpenRA/pull/11311)]
  * Replaced the `AlliedMissiles` boolean on `JamsMissiles` by a Stances field (`DeflectionStances`). [[#11900](https://github.com/OpenRA/OpenRA/pull/11900), [#11983](https://github.com/OpenRA/OpenRA/pull/11983)]
  * Removed the `WithSpriteRotorOverlay` trait. `WithIdleOverlay` in conjunction with upgrades can be used to do the same thing.  There is no full upgrade rule, please have a look at the PR to see the necessary changes. [[#11435](https://github.com/OpenRA/OpenRA/pull/11435)]
  * Removed the legacy `PathfinderDebugOverlay` trait. [[#11882](https://github.com/OpenRA/OpenRA/pull/11882)]
  * Generalized the `Carryall`-related traits and moved from d2k to the common dll. [[#11426](https://github.com/OpenRA/OpenRA/pull/11426), [#11498](https://github.com/OpenRA/OpenRA/pull/11498), [#11501](https://github.com/OpenRA/OpenRA/pull/11501)]
* Improved the Lua API:
 * Fixed cooperative victory conditions triggering defeat instead of victory when an enemy team is defeated. [[#11316](https://github.com/OpenRA/OpenRA/pull/11316)]
 * Fixed sometimes returning wrong values for the `Player.Team` and `Player.Faction` properties. [[#11809](https://github.com/OpenRA/OpenRA/pull/11809), [#11903](https://github.com/OpenRA/OpenRA/pull/11903)]
 * Added `Map.ActorsInWorld`. Use it instead of `Map.ActorsInBox(Map.TopLeft, Map.BottomRight)`. [[#11065](https://github.com/OpenRA/OpenRA/pull/11065)]
 * Added `Utils.Where` for filtering collections. [[#11065](https://github.com/OpenRA/OpenRA/pull/11065)]
 * Added `Utils.Shuffle` to randomize a collection. [[#11316](https://github.com/OpenRA/OpenRA/pull/11316)]
 * Added methods to retrieve player stats. [[#11316](https://github.com/OpenRA/OpenRA/pull/11316), [#11474](https://github.com/OpenRA/OpenRA/pull/11474)]
 * Added functions for aircraft and ammo pools. [[#11361](https://github.com/OpenRA/OpenRA/pull/11361)]
 * Added support for using the `HealthInit` in Lua scripts. [[#11651](https://github.com/OpenRA/OpenRA/pull/11651)]
 * Added a method to get the cost of actor types. [[#11819](https://github.com/OpenRA/OpenRA/pull/11819)]
 * Added `Player.GetActors` to query all actors owned by a player. [[#11095](https://github.com/OpenRA/OpenRA/pull/11095)]
 * Added a `CanTarget` method to actors. [[#12160](https://github.com/OpenRA/OpenRA/pull/12160)]

**Packaging & Utility**

* Fixed issues with the legacy map importer. [[#11186](https://github.com/OpenRA/OpenRA/pull/11186), [#11519](https://github.com/OpenRA/OpenRA/pull/11519)]
* Fixed issues with zip file / map updating. [[#11482](https://github.com/OpenRA/OpenRA/pull/11482), [#11564](https://github.com/OpenRA/OpenRA/pull/11564), [#11603](https://github.com/OpenRA/OpenRA/pull/11603), [#11622](https://github.com/OpenRA/OpenRA/pull/11622)]
* Added libmono-i18n4.0-all to the list of Debian package dependencies. [[#11275](https://github.com/OpenRA/OpenRA/pull/11275)]
* Added a lint check for `mpspawn` ownership. [[#11336](https://github.com/OpenRA/OpenRA/pull/11336)]
* Added documentation and lint testing to control group sprites. [[#11567](https://github.com/OpenRA/OpenRA/pull/11567)]
* Added a Lint error message when setting up upgrades without UpgradeManager. [[#11406](https://github.com/OpenRA/OpenRA/pull/11406)]
* Added a lint check for invalid building footprint definitions. [[#11180](https://github.com/OpenRA/OpenRA/pull/11180)]
* Added lint checks to `PlaceBeacon`. [[#10918](https://github.com/OpenRA/OpenRA/pull/10918)]
* Added sequence reference checks to `WithDeliveryAnimation`, `WithRoof` and `IonCannonPower`. [[#11639](https://github.com/OpenRA/OpenRA/pull/11639)]
* Added an `--actor-yaml` utility command that shows the merged yaml tree of a single actor. [[#11031](https://github.com/OpenRA/OpenRA/pull/11031)]
* Added an `--settings-docs` utility command to generate a markdown file with the settings' documentation. [[#11571](https://github.com/OpenRA/OpenRA/pull/11571)]
* Add `.oramod` file association for Windows, Linux, and OSX. [[#11870](https://github.com/OpenRA/OpenRA/pull/11870)]
* Changed the legacy map importer to be smarter for single-player missions. [[#11402](https://github.com/OpenRA/OpenRA/pull/11402)]
* Updated OpenRA to require .NET version 4.5. [[#11284](https://github.com/OpenRA/OpenRA/pull/11284)]
* Updated the MaxMind GeoIP2 library to 2.6.0 and its DB component to 2.0.0. [[#11285](https://github.com/OpenRA/OpenRA/pull/11285)]

**Dedicated Server**

* Fixed the Windows example launch script pointing to the wrong executable. [[#11450](https://github.com/OpenRA/OpenRA/pull/11450)]
* Fixed the default map not being randomly selected. [[#11469](https://github.com/OpenRA/OpenRA/pull/11469)]
* Changed the "disable single player" flag to be enabled enabled by default. [[#11456](https://github.com/OpenRA/OpenRA/pull/11456), [#11854](https://github.com/OpenRA/OpenRA/pull/11854)]

20160508
--------

**General Improvements**

* Fixed color validator issues and increased color picker palette size. [[#10507](https://github.com/OpenRA/OpenRA/pull/10507), [#10624](https://github.com/OpenRA/OpenRA/pull/10624)]
* Fixed the "select all units" hotkey not working properly. [[#9585](https://github.com/OpenRA/OpenRA/pull/9585)]
* Fixed units attacking buildings in progress of being captured by allied units. [[#9854](https://github.com/openra/openra/pull/9854)]
* Fixed minimap orders not adhering to the left click control scheme option. [[#9970](https://github.com/OpenRA/OpenRA/pull/9970)]
* Fixed crashes when hovering over the player latency indicator. [[#10068](https://github.com/OpenRA/OpenRA/pull/10068)]
* Fixed collision detection for missiles and bullets. [[#10243](https://github.com/OpenRA/OpenRA/pull/10243)]
* Fixed a crash in the aircraft reservation code. [[#9786](https://github.com/OpenRA/OpenRA/pull/9786)]
* Fixed aircraft repulsing even when not being repulsable. [[#9619](https://github.com/OpenRA/OpenRA/pull/9619)]
* Fixed units sometimes not being able to properly move out of minimum weapon range when attacking targets. [[#9802](https://github.com/OpenRA/OpenRA/pull/9802)]
* Fixed some actors not entering the idle mode visually. [[#10141](https://github.com/OpenRA/OpenRA/pull/10141), [#10211](https://github.com/OpenRA/OpenRA/pull/10211), [#10234](https://github.com/OpenRA/OpenRA/pull/10234)]
* Fixed shaders not loading when starting the game with a different working directory. [[#10269](https://github.com/OpenRA/OpenRA/pull/10269)]
* Fixed sprite turrets showing up before the build animation finished. [[#10225](https://github.com/OpenRA/OpenRA/pull/10225)]
* Fixed selection priorities for overlapping actors. [[#10011](https://github.com/OpenRA/OpenRA/pull/10011)]
* Fixed counting IRC notifications as unread messages [[#10334](https://github.com/OpenRA/OpenRA/pull/10334)]
* Fixed corpses being drawn on top of crushing actors. [[#10119](https://github.com/OpenRA/OpenRA/pull/10119)]
* Fixed content download failing on some locales. [[#10375](https://github.com/OpenRA/OpenRA/pull/10375)]
* Fixed missiles not triggering splashes reliably when hitting water. [[#10365](https://github.com/OpenRA/OpenRA/pull/10365)]
* Fixed crashes caused by the global chat. [[#10409](https://github.com/OpenRA/OpenRA/pull/10409)]
* Fixed a rare crash when entering the multiplayer lobby. [[#10457](https://github.com/OpenRA/OpenRA/pull/10457)]
* Fixed range circles being drawn off-center when placing defense buildings. [[#10447](https://github.com/OpenRA/OpenRA/pull/10477)]
* Fixed rank chevrons being cloaked along with cloaked units. [[#10480](https://github.com/OpenRA/OpenRA/pull/10480)]
* Fixed showing an empty slot dropdown in a lobby without any players. [[#10511](https://github.com/OpenRA/OpenRA/pull/10511)]
* Fixed showing the building placement cursor when the menu is open. [[#10509](https://github.com/OpenRA/OpenRA/pull/10509), [#10523](https://github.com/OpenRA/OpenRA/pull/10523)]
* Fixed some overflowing labels in the UI. [[#10476](https://github.com/OpenRA/OpenRA/pull/10476), [#10491](https://github.com/OpenRA/OpenRA/pull/10491)]
* Fixed the `place-building` cursor staying after the conyard / prerequisites were destroyed. [[#10510](https://github.com/OpenRA/OpenRA/pull/10510)]
* Fixed button mouse-over when switching main menus. [[#10493](https://github.com/OpenRA/OpenRA/pull/10493)]
* Fixed shroud not being updated properly when the visibility debug option was in effect. [[#10468](https://github.com/OpenRA/OpenRA/pull/10468)]
* Fixed in-game tooltip staying on screen when opening the menu. [[#10508](https://github.com/OpenRA/OpenRA/pull/10508)]
* Fixed installation from original CDs if the content folder wasn't already existing. [[#10555](https://github.com/OpenRA/OpenRA/pull/10555)]
* Fixed timer displays showing the wrong time when using the replay speed controls. [[#10478](https://github.com/OpenRA/OpenRA/pull/10478), [#11161](https://github.com/OpenRA/OpenRA/pull/11161)]
* Fixed turreted units being unable to target buildings under the fog of war. [[#10420](https://github.com/OpenRA/OpenRA/pull/10420)]
* Fixed pre-placed crates not showing water animations. [[#10568](https://github.com/OpenRA/OpenRA/pull/10568)]
* Fixed global chat nickname defaults not acknowledging player settings. [[#10610](https://github.com/OpenRA/OpenRA/pull/10610)]
* Fixed a bug that could cause units to get stuck on bridges. [[#10728](https://github.com/OpenRA/OpenRA/pull/10728)]
* Fixed not dropping targets that are out of range if the attacker cannot move. [[#10750](https://github.com/OpenRA/OpenRA/pull/10750), [#11029](https://github.com/OpenRA/OpenRA/pull/11029)]
* Fixed planes doing an unnecessary loop when returning to their base. [[#10695](https://github.com/OpenRA/OpenRA/pull/10695)]
* Fixed issues related to repairing units. [[#10891](https://github.com/OpenRA/OpenRA/pull/10891), [#10893](https://github.com/OpenRA/OpenRA/pull/10893), [#11232](https://github.com/OpenRA/OpenRA/pull/11232)]
* Fixed AI stopping production after losing its last refinery and construction yard. [[#10940](https://github.com/OpenRA/OpenRA/pull/10940)]
* Fixed servers kicking players who just downloaded a new map. [[#10939](https://github.com/OpenRA/OpenRA/pull/10939)]
* Fixed units not moving their turrets in advance before being able to fire again. [[#10910](https://github.com/OpenRA/OpenRA/pull/10910), [#11033](https://github.com/OpenRA/OpenRA/pull/11033)]
* Fixed potential floating point math induced desyncs. [[#10972](https://github.com/OpenRA/OpenRA/pull/10972), [#10973](https://github.com/OpenRA/OpenRA/pull/10973), [#11053](https://github.com/OpenRA/OpenRA/pull/11053)]
* Fixed issues with left-click orders. [[#11008](https://github.com/OpenRA/OpenRA/pull/11008), [#11081](https://github.com/OpenRA/OpenRA/pull/11081)]
* Fixed some console output of dedicated servers not having timestamps. [[#11025](https://github.com/OpenRA/OpenRA/pull/11025)]
* Fixed missiles sometimes crashing for no reason when flying straight north. [[#11165](https://github.com/OpenRA/OpenRA/pull/11165), [#11170](https://github.com/OpenRA/OpenRA/pull/11170)]
* Fixed walls not being visible when _Explored Map_ was enabled. [[#11144](https://github.com/OpenRA/OpenRA/pull/11144)]
* Fixed a seldom crash when joining the global IRC chat. [[#11238](https://github.com/OpenRA/OpenRA/pull/11238)]
* Added standard hotkeys for manipulating text in input fields. [[#9582](https://github.com/OpenRA/OpenRA/pull/9582)]
* Added optional target lines for rally points visible to team mates. [[#9994](https://github.com/OpenRA/OpenRA/pull/9994)]
* Added team chat for spectators. [[#9639](https://github.com/OpenRA/OpenRA/pull/9639), [#11084](https://github.com/OpenRA/OpenRA/pull/11084)]
* Added support for canceling the entire queue with `ctrl` + `cancel`. [[#9595](https://github.com/OpenRA/OpenRA/pull/9595)]
* Added a `Show on Damage` option for health bars. [[#9650](https://github.com/OpenRA/OpenRA/pull/9650)]
* Added an actor name overlay debug option. [[#10078](https://github.com/OpenRA/OpenRA/pull/10078)]
* Added tooltips to the player names in the score screen, showing their location and IP addresses. [[10067](https://github.com/OpenRA/OpenRA/pull/10067), [#11079](https://github.com/OpenRA/OpenRA/pull/11079)]
* Added a `Mute Audio` checkbox to the audio settings and a corresponding hotkey (`m` by default) for in-game use. [[#10003](https://github.com/OpenRA/OpenRA/pull/10003)]
* Added support for disabling line-building of walls by holding the Shift key while placing the structure. [[#10512](https://github.com/OpenRA/OpenRA/pull/10512)]
* Added a notification (blinking button) in the lobby when the selected map is not installed. [[#10514](https://github.com/OpenRA/OpenRA/pull/10514)]
* Added a warning when bots have been disabled. [[#10536](https://github.com/OpenRA/OpenRA/pull/10536)]
* Added a restart button for missions, single-player skirmishes and replays. [[#10264](https://github.com/OpenRA/OpenRA/pull/10264), [#10543](https://github.com/OpenRA/OpenRA/pull/10543), [#10733](https://github.com/OpenRA/OpenRA/pull/10733), [#11013](https://github.com/OpenRA/OpenRA/pull/11013)]
* Added an option to show team colors on radar map. [[#10649](https://github.com/OpenRA/OpenRA/pull/10649)]
* Added an "All Packages" selection to the drop down in the asset viewer. [[#10716](https://github.com/OpenRA/OpenRA/pull/10716)].
* Added mousewheel zooming using a customizable modifier key (CTRL by default). [[#10559](https://github.com/OpenRA/OpenRA/pull/10559), [#10821](https://github.com/OpenRA/OpenRA/pull/10821), [#11135](https://github.com/OpenRA/OpenRA/pull/11135)]
* Added hotkeys for the replay speed selection as well as pausing the replay (bound to F5-F8 and the Pause key by default). [[#10933](https://github.com/OpenRA/OpenRA/pull/10933)]
* Added the in-game menu score screen to observer views and replays. [[#10934](https://github.com/OpenRA/OpenRA/pull/10934)]
* Added ability to order empty harvesters to refineries. [[#10995](https://github.com/OpenRA/OpenRA/pull/10995)]
* Added persistent filter options in the multiplayer server browser. [[#11006](https://github.com/OpenRA/OpenRA/pull/11006)]
* Improved UI behaviour when issuing orders to units. [[#10118](https://github.com/OpenRA/OpenRA/pull/10118)]
* Improved in-game performance and memory usage. [[#9627](https://github.com/OpenRA/OpenRA/pull/9627), [#9734](https://github.com/OpenRA/OpenRA/pull/9734), [#9759](https://github.com/openra/openra/pull/9759), [#9763](https://github.com/OpenRA/OpenRA/pull/9763), [#9977](https://github.com/OpenRA/OpenRA/pull/9977), [#10089](https://github.com/OpenRA/OpenRA/pull/10089), [#10126](https://github.com/OpenRA/OpenRA/pull/10126), [#10189](https://github.com/OpenRA/OpenRA/pull/10189), [#10271](https://github.com/OpenRA/OpenRA/pull/10271), [#10256](https://github.com/OpenRA/OpenRA/pull/10256), [#10272](https://github.com/OpenRA/OpenRA/pull/10272), [#10352](https://github.com/OpenRA/OpenRA/pull/10352), [#10376](https://github.com/OpenRA/OpenRA/pull/10376), [#10388](https://github.com/OpenRA/OpenRA/pull/10388), [#10462](https://github.com/OpenRA/OpenRA/pull/10462), [#10557](https://github.com/OpenRA/OpenRA/pull/10557), [#10461](https://github.com/OpenRA/OpenRA/pull/10461), [#10594](https://github.com/OpenRA/OpenRA/pull/10594), [#10657](https://github.com/OpenRA/OpenRA/pull/10657), [#10731](https://github.com/OpenRA/OpenRA/pull/10731), [#10751](https://github.com/OpenRA/OpenRA/pull/10751), [#10795](https://github.com/OpenRA/OpenRA/pull/10795), [#10836](https://github.com/OpenRA/OpenRA/pull/10836)]
* Improved Lua scripting API performance. [[#9978](https://github.com/OpenRA/OpenRA/pull/9978)]
* Improved game load and startup speed. [[#10765](https://github.com/OpenRA/OpenRA/pull/10765), [#10768](https://github.com/OpenRA/OpenRA/pull/10768)]
* Improved the load time of the mission browser. [[#10901](https://github.com/OpenRA/OpenRA/pull/10901)]
* Improved the map load time in occasions where not the full map needs to be parsed. [[#10942](https://github.com/OpenRA/OpenRA/pull/10942)]
* Changed the order of options in the observer shroud selector drop down. [[#10297](https://github.com/OpenRA/OpenRA/pull/10297)]
* Changed the title of the "Connection Failed" dialog when a wrong password was entered. [[#10551](https://github.com/OpenRA/OpenRA/pull/10551)]
* Changed the title of the game lobby's chat tab button from "Lobby" to "Game". [[#10873](https://github.com/OpenRA/OpenRA/pull/10873)]
* Changed started games to be shown before empty games in the multiplayer server browser. [[#11006](https://github.com/OpenRA/OpenRA/pull/11006)]
* Removed some unneeded performance sampling. [[#10270](https://github.com/OpenRA/OpenRA/pull/10270)]
* Removed fragile diplomacy. [[#10650](https://github.com/OpenRA/OpenRA/pull/10650)]

**Tiberian Dawn**

* Fixed bad bridge art for TD snow template. [[#10971](https://github.com/OpenRA/OpenRA/pull/10971)]
* Fixed a number of mission issues. [[#10061](https://github.com/OpenRA/OpenRA/pull/10061), [#10947](https://github.com/OpenRA/OpenRA/pull/10947), [#11145](https://github.com/OpenRA/OpenRA/pull/11145)]
* Fixed inconsistencies in the naming of music tracks. [[#10161](https://github.com/OpenRA/OpenRA/pull/10161)]
* Fixed Nod units in campaign missions having the wrong color. [[#10255](https://github.com/OpenRA/OpenRA/pull/10255)]
* Fixed the build palette ordering to match tech tree requirements. [[#10443](https://github.com/OpenRA/OpenRA/pull/10443)]
* Fixed aircraft being visible beneath the fog of war. [[#10602](https://github.com/OpenRA/OpenRA/pull/10602)]
* Fixed inconsistent `[X]` symbols in the lobby when kicking spectators. [[#10600](https://github.com/OpenRA/OpenRA/pull/10600)]
* Fixed inconsistent button positions in the connection failed dialog. [[#10601](https://github.com/OpenRA/OpenRA/pull/10601)]
* Fixed selection box height for a number of structures. [[#10820](https://github.com/OpenRA/OpenRA/pull/10820)]
* Fixed cosmetic issues with flares. [[#11036](https://github.com/OpenRA/OpenRA/pull/11036), [#11038](https://github.com/OpenRA/OpenRA/pull/11038)]
* Fixed Visceroids not being aggressive in certain maps. [[#11163](https://github.com/OpenRA/OpenRA/pull/11163)]
* Fixed tooltips of map props showing an owner row. [[#11174](https://github.com/OpenRA/OpenRA/pull/11174), [#11225](https://github.com/OpenRA/OpenRA/pull/11225)]
* Fixed infantry not self-healing when being veteran or when the player has a hospital captured. [[#11217](https://github.com/OpenRA/OpenRA/pull/11217)]
* Added more variation to building explosions. [[#10099](https://github.com/OpenRA/OpenRA/pull/10099)]
* Added giving Tiberium immunity to infantry when the Biolab tech building is captured. [[#10616](https://github.com/OpenRA/OpenRA/pull/10616)]
* Added tooltips for civilian buildings. [[#10372](https://github.com/OpenRA/OpenRA/pull/10372)]
* Added artwork for the hospital healing power-up. [[#10680](https://github.com/OpenRA/OpenRA/pull/10680)]
* Enabled classic facing fudge for actors with 32 facings. [[#10562](https://github.com/OpenRA/OpenRA/pull/10562)]
* Changed balancing:
 * Increased reload speed of MSAM from 100 to 45. [[#10552](https://github.com/OpenRA/OpenRA/pull/10552)]
 * Increased APC damage vs light targets from 100 to 105. [[#10552](https://github.com/OpenRA/OpenRA/pull/10552)]
 * Increased MLRS attack speed from 140 to 100. [[#10552](https://github.com/OpenRA/OpenRA/pull/10552)]
 * Increased Rocket infantry damage from 30 to 35. [[#10552](https://github.com/OpenRA/OpenRA/pull/10552)]
 * Increased MCV cost from 2000 to 4000. [[#10552](https://github.com/OpenRA/OpenRA/pull/10552)]
 * Increased MCV build time from 0:48 to 1:36. [[#10552](https://github.com/OpenRA/OpenRA/pull/10552)]
 * Increased MCV HP from 750 to 950. [[#10552](https://github.com/OpenRA/OpenRA/pull/10552)]
 * Changed MCV's armor type from Light to Heavy. [[#10552](https://github.com/OpenRA/OpenRA/pull/10552)]
 * MCV now requires both Command Center and Repair Pad to produce. [[#10552](https://github.com/OpenRA/OpenRA/pull/10552)]
 * Increased Construction yard HP from 1400 to 2000. [[#10552](https://github.com/OpenRA/OpenRA/pull/10552)]
 * Increased Repair pad HP from 400 to 600. [[#10552](https://github.com/OpenRA/OpenRA/pull/10552)]
 * Increased AGT's power usage from 40 to 50. [[#10552](https://github.com/OpenRA/OpenRA/pull/10552)]
 * Decreased MSAM trajectory from 341 to 300. [[#10553](https://github.com/OpenRA/OpenRA/pull/10553)]
 * Increased Grenadier damage versus light armor from 75 to 80. [[#10770](https://github.com/OpenRA/OpenRA/pull/10770)]
 * Increased APC HP from 200 to 210. [[#10770](https://github.com/OpenRA/OpenRA/pull/10770)]
 * Increased SAM damage from 30 to 35. [[#10770](https://github.com/OpenRA/OpenRA/pull/10770)]
 * Increased Light Tank cost from 600 to 700 (Build time increase from 15 to 17 seconds). [[#10770](https://github.com/OpenRA/OpenRA/pull/10770)]
 * Decreased Guard Tower damage versus heavy armor from 35 to 30. [[#10770](https://github.com/OpenRA/OpenRA/pull/10770)]
 * Decreased Light Tank movement speed from 113 to 110. [[#10770](https://github.com/OpenRA/OpenRA/pull/10770)]
 * Decreased Light Tank HP from 350 to 340. [[#10770](https://github.com/OpenRA/OpenRA/pull/10770)]
 * Decreased Rocket Infantry damage versus no armor from 50 to 30. [[#10770](https://github.com/OpenRA/OpenRA/pull/10770)]
* Removed bogus reveal ranges from `The Hot Box` minigame map. [[#10460](https://github.com/OpenRA/OpenRA/pull/10640)]

**Red Alert**

* Fixed Giant Ants and Zombies not being able to attack diagonally. [[#9809](https://github.com/OpenRA/OpenRA/pull/9809)]
* Fixed vehicle husks not chronoshifting back to their original location. [[#9415](https://github.com/OpenRA/OpenRA/pull/9415)]
* Fixed location of second exit on both allied and soviet barracks. [[#9967](https://github.com/OpenRA/OpenRA/pull/9967)]
* Fixed the tooltips of some actor types. [[#10045](https://github.com/OpenRA/OpenRA/pull/10045), [#11131](https://github.com/OpenRA/OpenRA/pull/11131), [#9985](https://github.com/OpenRA/OpenRA/pull/9985)]
* Fixed inconsistencies in the naming of music tracks. [[#10161](https://github.com/OpenRA/OpenRA/pull/10161)]
* Fixed a collection of mission issues. [[#10072](https://github.com/OpenRA/OpenRA/pull/10072), [#10439](https://github.com/OpenRA/OpenRA/pull/10439), [#10440](https://github.com/OpenRA/OpenRA/pull/10440), [#10441](https://github.com/OpenRA/OpenRA/pull/10441), [#10442](https://github.com/OpenRA/OpenRA/pull/10442), [#10561](https://github.com/OpenRA/OpenRA/pull/10561), [#11035](https://github.com/OpenRA/OpenRA/pull/11035), [#11226](https://github.com/OpenRA/OpenRA/pull/11226)]
* Fixed captured frozen actors not showing the correct owner when GPS is available. [[#10324](https://github.com/OpenRA/OpenRA/pull/10324)]
* Fixed target type of Mad Tanks. [[#10546](https://github.com/OpenRA/OpenRA/pull/10546)]
* Fixed `Pillbox` and `Camo Pillbox` having a blind spot. [[#11002](https://github.com/OpenRA/OpenRA/pull/11002)]
* Fixed Tanya's idle sequence being a frame too long. [[#11151](https://github.com/OpenRA/OpenRA/pull/11151)]
* Fixed GPS tooltips revealing type of enemy structure. [[#11166](https://github.com/OpenRA/OpenRA/pull/11166)]
* Fixed tooltips of map props showing an owner row. [[#11174](https://github.com/OpenRA/OpenRA/pull/11174)]
* Fixed GPS satellite rocket not using the player's color. [[#11167](https://github.com/OpenRA/OpenRA/pull/11167)]
* Fixed infantry not self-healing when being veteran or when the player has a hospital captured. [[#11217](https://github.com/OpenRA/OpenRA/pull/11217)]
* Fixed destroyer missiles not doing any damage at maximum range. [[#11196](https://github.com/OpenRA/OpenRA/pull/11196)]
* Fixed Chinooks not being able to land on gems. [[#11222](https://github.com/OpenRA/OpenRA/pull/11222)]
* Fixed a crash when a supply truck is killed as it enters an allied structure. [[#11234](https://github.com/OpenRA/OpenRA/pull/11234)]
* Enabled classic facing fudge for actors with 32 facings. [[#10562](https://github.com/OpenRA/OpenRA/pull/10562)]
* Added a "no superweapons" tech level. [[#10580](https://github.com/openra/openra/pull/10580), [#10608](https://github.com/OpenRA/OpenRA/pull/10608)]
* Added difficulty levels to the missions Soviet 6a and 6b. [[#9745](https://github.com/openra/openra/pull/9745)]
* Added more variation to building explosions. [[#9943](https://github.com/OpenRA/OpenRA/pull/9943)]
* Added the scientist to the list of units emerging from certain high-tech structures when they are sold. [[#10048](https://github.com/OpenRA/OpenRA/pull/10048)]
* Added `Tabula Rasa`, `Behind The Veil`, `Sidestep`, `Dual Cold Front`, `Northwest Passage`, `Warwind`, `Winter Storm`, `Sunstroke`, `Sudden Death` and `Pool Party` to the map pool. [[#11119](https://github.com/OpenRA/OpenRA/pull/11119), [#10320](https://github.com/OpenRA/OpenRA/pull/10320)]
* Added the 'Insufficient funds' warning when running out of money. [[#10570](https://github.com/OpenRA/OpenRA/pull/10570), [#11076](https://github.com/OpenRA/OpenRA/pull/11076)]
* Changed a couple of dirt patch tiles to allow constructing buildings on them to match the original game. [[#9868](https://github.com/openra/openra/pull/9868)]
* Changed the selection priority of engineers for easier handling of infantry groups. [[#10519](https://github.com/OpenRA/OpenRA/pull/10519), [#10767](https://github.com/OpenRA/OpenRA/pull/10767)]
* Changed balancing:
 * Increased vision and rate of turn (from 4 to 5 and 5 to 7, respectively) of the light tank. [[#10328](https://github.com/OpenRA/OpenRA/pull/10328)]
 * Increased minelayer hit points from 100 to 150. [[#10412](https://github.com/OpenRA/OpenRA/pull/10412)]
 * The British Spy now refunds only a minimum of 250 credits. [[#10488](https://github.com/OpenRA/OpenRA/pull/10488)]
 * Mammoth tanks gained the ability to crush concrete walls. [[#10895](https://github.com/OpenRA/OpenRA/pull/10895)]
 * Nukes now damage submerged submarines. [[#10920](https://github.com/OpenRA/OpenRA/pull/10920)]
 * Added fake power plants to the French faction. [[#10968](https://github.com/OpenRA/OpenRA/pull/10968)]
* Changed the `Asymetric Battle`, `Chokepoint`,  `Doubles`, `East vs West`, `Encounter`, `Forest Path`, `High and Low`, `Keep off the Grass 2`, `Man to man`, `Mass Confliction`, `North by Northwest`, `Singles`, `Snowy Ridge` `Temperal` and `Fort Lonestar` multi-player maps to be more balanced. [[#10205](https://github.com/OpenRA/OpenRA/pull/10205), [#10301](https://github.com/OpenRA/OpenRA/pull/10301), [#10303](https://github.com/OpenRA/OpenRA/pull/10303), [#10312](https://github.com/OpenRA/OpenRA/pull/10312), [#10347](https://github.com/OpenRA/OpenRA/pull/10347), [#10986](https://github.com/OpenRA/OpenRA/pull/10986), [#11119](https://github.com/OpenRA/OpenRA/pull/11119)]
* Changed position of the kennel in the build palette. [[#10577](https://github.com/OpenRA/OpenRA/pull/10577)]
* Changed GPS icons to be more visible. [[#10623](https://github.com/OpenRA/OpenRA/pull/10623)]
* Changed the (visual) selection bounds of the Windmill and the Lighthouse. [[#10819](https://github.com/OpenRA/OpenRA/pull/10819)]
* Changed ambient light level in Fort Lonestar. [[#11145](https://github.com/OpenRA/OpenRA/pull/11145)]
* Removed unnecessary `ProximityCaptor` definitions from some actor types. [[#10178](https://github.com/OpenRA/OpenRA/pull/10178)]
* Removed bogus reveal ranges from minigame maps. [[#10460](https://github.com/OpenRA/OpenRA/pull/10640)]
* Removed `Caffeinated`, `Burlesca`, `Styrian Mountains`, `Contact`, `Island Hoppers`, `Pearly Wastelands`, `Breaking Point`, `Central Conflict`, `Raraku`, `Ring of Fire` and `High & Low Extended` from the map pool. [[#10712](https://github.com/OpenRA/OpenRA/pull/10712), [#11119](https://github.com/OpenRA/OpenRA/pull/11119)]

**Dune 2000**

* Fixed inconsistencies in the naming of music tracks. [[#10161](https://github.com/OpenRA/OpenRA/pull/10161)]
* Fixed AI bots not building any Carryalls [[#10392](https://github.com/OpenRA/OpenRA/pull/10392)]
* Fixed the power-up and power-down sounds being reversed. [[#10316](https://github.com/OpenRA/OpenRA/pull/10316)]
* Fixed the map importer not importing some actors properly. [[#10471](https://github.com/OpenRA/OpenRA/pull/10471)]
* Fixed the move order acknowledgement flash being affected by global lighting changes. [[#10479](https://github.com/OpenRA/OpenRA/pull/10479)]
* Fixed worm trails being visible beneath the fog of war. [[#10759](https://github.com/OpenRA/OpenRA/pull/10759)]
* Fixed Deviator missiles not taking effect. [[#10957](https://github.com/OpenRA/OpenRA/pull/10957)]
* Fixed walls spawning too many pieces of debris when being destroyed. [[#11157](https://github.com/OpenRA/OpenRA/pull/11157)]
* Fixed infantry not self-healing when being veteran or when the player has a hospital captured. [[#11217](https://github.com/OpenRA/OpenRA/pull/11217)]
* Added the 7000 credits starting cash option to the lobby options. [[#9913](https://github.com/OpenRA/OpenRA/pull/9913)]
* Added new single-player mission Atreides 03a. [[#9659](https://github.com/openra/openra/pull/9659), [#10047](https://github.com/OpenRA/OpenRA/pull/10047)]
* Added more variation to building explosions. [[#10099](https://github.com/OpenRA/OpenRA/pull/10099)]
* Added line damage to the sonic tank beam. [[#9357](https://github.com/OpenRA/OpenRA/issues/9357)]
* Added sound effects and movement animations to the Sandworm. [[#10385](https://github.com/OpenRA/OpenRA/pull/10385)]
* Added missing speech notifications. [[#10596](https://github.com/OpenRA/OpenRA/pull/10596)]
* Added the Smuggler and Mercenary factions. [[#10517](https://github.com/OpenRA/OpenRA/pull/10517)]
* Added the 'Insufficient funds' warning when running out of money during production. [[#10570](https://github.com/OpenRA/OpenRA/pull/10570)]
* Removed dependency on UI artwork from the Red Alert mod. [[#9743](https://github.com/openra/openra/pull/9743)]

**Engine / Modding**

* Fixed AUD files with sample rates other than 22050 Hz being rejected. [[#10289](https://github.com/OpenRA/OpenRA/pull/10289)]
* Fixed issues with rendering of voxel units. [[#9882](https://github.com/OpenRA/OpenRA/pull/9882), [#10203](https://github.com/OpenRA/OpenRA/pull/10203), [#10520](https://github.com/OpenRA/OpenRA/pull/10520)]
* Fixed a potential integer overflow in `StoresResources`. [[#9862](https://github.com/OpenRA/OpenRA/pull/9862)]
* Fixed `DeathSounds` not working without `DeathTypes` defined. [[#10156](https://github.com/OpenRA/OpenRA/pull/10156)]
* Fixed off-by-one error that prevented the last frame in a resource sprite from being used. [[#10066](https://github.com/OpenRA/OpenRA/pull/10066)]
* Fixed logging not being thread safe. [[#10417](https://github.com/OpenRA/OpenRA/pull/10417)]
* Fixed `Guard` not explicitly requiring a movement trait. [[#10472](https://github.com/OpenRA/OpenRA/pull/10472)]
* Fixed AI bots not deploying air-based construction vehicles. [[#10506](https://github.com/OpenRA/OpenRA/pull/10506)]
* Fixed the AI using armed harvesters for combat. [[#10584](https://github.com/OpenRA/OpenRA/pull/10584)]
* Fixed missing `UpgradeGrantedReference` lint tag on the `GrantUpgrades` property of the `Passenger` trait. [[#10567](https://github.com/OpenRA/OpenRA/pull/10567)]
* Fixed units warping from an exit subcell to cellcenter when produced. [[#10620](https://github.com/OpenRA/OpenRA/pull/10620)]
* Fixed upgrades being granted and immediately revoked to newly built units while the upgrade source is disabled. [[#10628](https://github.com/OpenRA/OpenRA/pull/10628)]
* Fixed wrong check for altitude in the `Mobile` trait. [[#10641](https://github.com/OpenRA/OpenRA/pull/10641)]
* Fixed YAML merging and trait removals. [[#9710](https://github.com/OpenRA/OpenRA/pull/9710), [#10648](https://github.com/OpenRA/OpenRA/pull/10648), [#10804](https://github.com/OpenRA/OpenRA/pull/10804), [#11154](https://github.com/OpenRA/OpenRA/pull/11154)]
* Fixed FlipX/FlipY sequence flags not changing offsets as well. [[#10611](https://github.com/OpenRA/OpenRA/pull/10611)]
* Fixed a crash where the AI could place buildings outside the boundaries of isometric maps. [[#10702](https://github.com/OpenRA/OpenRA/pull/10702)]
* Fixed `OpenRA.exe` ignoring quotes in arguments. [[#10639](https://github.com/OpenRA/OpenRA/pull/10639)]
* Fixed a potential crash in `FallsToEarth` when the `Aircraft` trait is missing. [[#10744](https://github.com/OpenRA/OpenRA/pull/10744)]
* Fixed a crash when missiles do not have an image. [[#10740](https://github.com/OpenRA/OpenRA/pull/10740)]
* Fixed an off-by-one error in `Map.FindTilesInAnnulus`. [[#10742](https://github.com/OpenRA/OpenRA/pull/10742)]
* Fixed locked spawns being selectable by other players. [[#10885](https://github.com/OpenRA/OpenRA/pull/10885)]
* Fixed `GravityBomb` crashing when `Image` is `null`. [[#10886](https://github.com/OpenRA/OpenRA/pull/10886)]
* Fixed `ProductionFromMapEdge` to work properly with ground units. [[#10851](https://github.com/OpenRA/OpenRA/pull/10851)]
* Fixed searching for a sprite in an empty collection causing spam in `debug.log`. [[#10989](https://github.com/OpenRA/OpenRA/pull/10989)]
* Fixed `WithSpriteBody` being rendered even if it is disabled. [[#11016](https://github.com/OpenRA/OpenRA/pull/11016)]
* Fixed not all required trait dependencies being loaded. [[#10965](https://github.com/OpenRA/OpenRA/pull/10965)]
* Fixed missiles not moving to their cruise altitude if launched above it. [[#10777](https://github.com/OpenRA/OpenRA/pull/10777)]
* Fixed a potential crash in the `Parachutable` trait. [[#11199](https://github.com/OpenRA/OpenRA/pull/11199)]
* Fixed a crash when a unit with more than one turret leaves a transport. [[#11172](https://github.com/OpenRA/OpenRA/pull/11172)]
* Fixed actors being imported from legacy maps with the wrong facing. [[#11227](https://github.com/OpenRA/OpenRA/pull/11227)]
* Added the ability to display debug messages to map Lua scripts. [[#9599](https://github.com/OpenRA/OpenRA/pull/9599)]
* Added terrain height support to `WithShadow`, `FallToEarth`, `Parachute`, `AttackPlane` and `ReturnOnIdle`. [[#10151](https://github.com/OpenRA/OpenRA/pull/10151), [#10168](https://github.com/OpenRA/OpenRA/pull/10168), [#10785](https://github.com/OpenRA/OpenRA/pull/10785), [#11015](https://github.com/OpenRA/OpenRA/pull/11015)]
* Added support for classic facing fudge for actors with 32 facings. [[#10562](https://github.com/OpenRA/OpenRA/pull/10562)]
* Added an `ActorInit` called `TurretFacings` to set the facing of multiple turrets on actors. [[#9414](https://github.com/openra/openra/pull/9414)]
* Added support for inter-mod dependencies. [[#9463](https://github.com/OpenRA/OpenRA/pull/9463), [#9853](https://github.com/OpenRA/OpenRA/pull/9853)]
* Added support for mod-defined sound loaders. [[#10069](https://github.com/OpenRA/OpenRA/pull/10069), [#10482](https://github.com/OpenRA/OpenRA/pull/10482)]
* Added support for flipping (mirroring) sprite sequences. [[#9770](https://github.com/OpenRA/OpenRA/pull/9770)]
* Added a Tiberian Sun style radar update line option with configurable color to `RenderDetectionCircle`. [[#9956](https://github.com/OpenRA/OpenRA/pull/9956)]
* Added support for speech variants to `CanPowerDown`. [[#9605](https://github.com/OpenRA/OpenRA/pull/9605)]
* Added target type support for `CreateEffectWarhead` as well as `TargetTerrain` and `TargetHit` impact types. [[#9890](https://github.com/OpenRA/OpenRA/pull/9890)]
* Added a setting to make the return to origin behavior optional in `Chronoshiftable`. [[#9982](https://github.com/OpenRA/OpenRA/pull/9982)]
* Added support for YAML defined properties in chrome logic modules. [[#9980](https://github.com/OpenRA/OpenRA/pull/9980)]
* Added a `DeployStateInit` for pre-deployment. [[#9501](https://github.com/OpenRA/OpenRA/pull/9501)]
* Added `LineImpactProjectile`. [[#9357](https://github.com/OpenRA/OpenRA/issues/9357)]
* Added per-warhead WarheadDebugOverlay colors. [[#9838](https://github.com/OpenRA/OpenRA/issues/9838)]
* Added Z-sorting for effects. [[#10119](https://github.com/OpenRA/OpenRA/pull/10119)]
* Added the property `Shape` to `AreaBeam` and `LaserZap` which can be `Cylindrical` or `Flat`. [[#10148](https://github.com/OpenRA/OpenRA/pull/10148)]
* Added a configurable beam `Width` to `LaserZap`. [[#10148](https://github.com/OpenRA/OpenRA/pull/10148)]
* Added a `Voice` field to `RepairableNear`. [[10153](https://github.com/OpenRA/OpenRA/pull/10153)]
* Added a new dedicated `ResourceStorageWarning` trait for the 'Silos needed' notifications, which was removed from `PlayerResources`. [[#10260](https://github.com/OpenRA/OpenRA/pull/10260)]
* Added lint checking for required traits on actors referenced in trait infos. [[#10302](https://github.com/OpenRA/OpenRA/pull/10302)]
* Added `CruisingUpgrades` to the `Aircraft` trait, which are granted when the cruising altitude is reached. [[#10163](https://github.com/OpenRA/OpenRA/pull/10163)]
* Added a benchmark mode. [[#10133](https://github.com/OpenRA/OpenRA/pull/10133)]
* Added support for rectangular hitboxes. [[#9800](https://github.com/OpenRA/OpenRA/pull/9800)]
* Added support for discarding resources when the silo capacity is reached. [[#10201](https://github.com/OpenRA/OpenRA/pull/10201)]
* Added configurable enter behavior (Exit, Suicide, Dispose) to `Infiltrates`, `EngineerRepair` and `RepairsBridges`. [[#10210](https://github.com/OpenRA/OpenRA/pull/10210)]
* Added a configurable free fall gravity to `Missile`. [[#10365](https://github.com/OpenRA/OpenRA/pull/10365)]
* Added support for the Dune II .VOC sound file format. [[#10032](https://github.com/OpenRA/OpenRA/pull/10032)]
* Added `PowerTooltip` to display energy consumption. [[#10112](https://github.com/OpenRA/OpenRA/pull/10112)]
* Added `EjectOnDeath` to `Cargo`. [[#10041](https://github.com/OpenRA/OpenRA/pull/10041)]
* Added support for loading mods from the support directory. [[#10232](https://github.com/OpenRA/OpenRA/pull/10232), [#10486](https://github.com/OpenRA/OpenRA/pull/10486)]
* Added support for per-template palettes in tileset definitions. [[#10246](https://github.com/OpenRA/OpenRA/pull/10246)]
* Added an `IsPlayerPalette` trait property to `WithParachute` to allow for player-remapped parachutes. [[#10505](https://github.com/OpenRA/OpenRA/pull/10505)]
* Added support for changing the palettes, sequences and cursors used by `ChronoshiftPower`. [[#10541](https://github.com/OpenRA/OpenRA/pull/10541), [#10558](https://github.com/OpenRA/OpenRA/pull/10558)]
* Added support for customizing `ProximityCapturable`. [[#10526](https://github.com/OpenRA/OpenRA/pull/10526)]
* Added support for customizing `InfiltrateForCash` even more. [[#10488](https://github.com/OpenRA/OpenRA/pull/10488)]
* Added `Gate` and `WithGateSpriteBody`. [[#9981](https://github.com/OpenRA/OpenRA/pull/9981)]
* Added support for playing a notification when an ally's base is being attacked. [[#10564](https://github.com/OpenRA/OpenRA/pull/10564)]
* Added support for playing a `BridgeRepaired` notification. [[#10576](https://github.com/OpenRA/OpenRA/pull/10576)]
* Added support for playing a random sound and explosion effect to `CreateEffectWarhead`. [[#10381](https://github.com/OpenRA/OpenRA/pull/10381)]
* Added versioned user map folders to avoid clashes. [[#10701](https://github.com/OpenRA/OpenRA/pull/10701)]
* Added a more descriptive crash message when an non-existent weapon name was encountered in the YAML rules. [[#10746](https://github.com/OpenRA/OpenRA/pull/10746)]
* Added missing documentation to the `NukePower` trait and made the sequence and palette used for the nuke missile configurable. [[#10723](https://github.com/OpenRA/OpenRA/pull/10723), [#10778](https://github.com/OpenRA/OpenRA/pull/10778), [#10923](https://github.com/OpenRA/OpenRA/pull/10923)]
* Added support for a `FallbackSequence` in `WithDeathAnimation`. [[#10191](https://github.com/OpenRA/OpenRA/pull/10191)]
* Added support for multiple `Attack*` traits per actor. [[#9509](https://github.com/OpenRA/OpenRA/pull/9509)]
* Added support for loading mods from ".oramod" packages. [[#10841](https://github.com/OpenRA/OpenRA/pull/10841)]
* Added facings and custom sequences support to smoke trails. [[#10856](https://github.com/OpenRA/OpenRA/pull/10856), [#10911](https://github.com/OpenRA/OpenRA/pull/10911)]
* Added an optional and anonymous system profiling mechanism. [[#10803](https://github.com/OpenRA/OpenRA/pull/10803), [#11197](https://github.com/OpenRA/OpenRA/pull/11197)]
* Added support for defining a custom `ShadowPalette` on `GravityBomb`. [[#10886](https://github.com/OpenRA/OpenRA/pull/10886)]
* Added support for map-defined bot types. [[#10916](https://github.com/OpenRA/OpenRA/pull/10916)]
* Added the previously hard-coded `MaximumTileSearchRange` (default: 50) to the `MapGrid` configuration in `mod.yaml`. [[#10943](https://github.com/OpenRA/OpenRA/pull/10943)]
* Added support for customizing the name of the image used for explosion effects (previously hard-coded to `explosion`). [[#10938](https://github.com/OpenRA/OpenRA/pull/10938)]
* Added support for uncloaking harvesters while docking. [[#11001](https://github.com/OpenRA/OpenRA/pull/11001)]
* Added `Trigger.OnPassengerExited/Entered` functions to the Lua API. [[#10959](https://github.com/OpenRA/OpenRA/pull/10959)]
* Added methods to find a map's closest edge cell to the Lua API. [[#10917](https://github.com/OpenRA/OpenRA/pull/10917)]
* Added support for `ScriptTags`. [[#10975](https://github.com/OpenRA/OpenRA/pull/10975)]
* Added support for "Paradrop Production". [[#11004](https://github.com/OpenRA/OpenRA/pull/11004)]
* Added support for a custom `EffectSequence` on `SpawnActorPower`. [[#11019](https://github.com/OpenRA/OpenRA/pull/11019)]
* Added support for actors with multiple `Cloak` traits to `Targetable`. [[#11162](https://github.com/OpenRA/OpenRA/pull/11162)]
* Added `HiddenUnderFogInit`. [[#11144](https://github.com/OpenRA/OpenRA/pull/11144)]
* Improved validation of server configuration commands. [[#10800](https://github.com/OpenRA/OpenRA/pull/10800)]
* Improved documentation of the `Explodes` trait. [[#9942](https://github.com/OpenRA/OpenRA/pull/9942)]
* Improved customization for `LeavesTrails`. [[#10380](https://github.com/OpenRA/OpenRA/pull/10380)]
* Improved low-level filesystem, map, and initialization code. [[#10239](https://github.com/OpenRA/OpenRA/pull/10239), [#10530](https://github.com/OpenRA/OpenRA/pull/10530), [#10525](https://github.com/OpenRA/OpenRA/pull/10525), [#10538](https://github.com/OpenRA/OpenRA/pull/10538), [#10555](https://github.com/OpenRA/OpenRA/pull/10555), [#10687](https://github.com/OpenRA/OpenRA/pull/10687), [#10697](https://github.com/OpenRA/OpenRA/pull/10697), [#10704](https://github.com/OpenRA/OpenRA/pull/10704), [#10705](https://github.com/OpenRA/OpenRA/pull/10705), [#10706](https://github.com/OpenRA/OpenRA/pull/10706), [#10713](https://github.com/OpenRA/OpenRA/pull/10713), [#10719](https://github.com/OpenRA/OpenRA/pull/10719), [#10721](https://github.com/OpenRA/OpenRA/pull/10721), [#10703](https://github.com/OpenRA/OpenRA/pull/10703), [#10774](https://github.com/OpenRA/OpenRA/pull/10774), [#10786](https://github.com/OpenRA/OpenRA/pull/10786), [#10788](https://github.com/OpenRA/OpenRA/pull/10788), [#10838](https://github.com/OpenRA/OpenRA/pull/10838), [#10839](https://github.com/OpenRA/OpenRA/pull/10839), [#10875](https://github.com/OpenRA/OpenRA/pull/10875), [#10897](https://github.com/OpenRA/OpenRA/pull/10897), [#10902](https://github.com/OpenRA/OpenRA/pull/10902), [#10909](https://github.com/OpenRA/OpenRA/pull/10909), [#10901](https://github.com/OpenRA/OpenRA/pull/10901) [#10922](https://github.com/OpenRA/OpenRA/pull/10922), [#10963](https://github.com/OpenRA/OpenRA/pull/10963), [#11082](https://github.com/OpenRA/OpenRA/pull/11082), [#11104](https://github.com/OpenRA/OpenRA/pull/11104)]
* Improved the parsing of sound files. [[#10912](https://github.com/OpenRA/OpenRA/pull/10912)]
* Improved error message when calling SendParatroopers with an invalid unit. [[#10960](https://github.com/OpenRA/OpenRA/pull/10960)]
* Changed low-level OpenGL bindings. [[#10288](https://github.com/OpenRA/OpenRA/pull/10288), [#10299](https://github.com/OpenRA/OpenRA/pull/10299), [#10310](https://github.com/OpenRA/OpenRA/pull/10310)]
* Changed voxel turrets to hide while an actor is deploying or undeploying. [#10222](https://github.com/OpenRA/OpenRA/pull/10222)]
* Changed the ordering of the singleplayer missions to automatically reflect their order in `missions.yaml`. [[#10492](https://github.com/OpenRA/OpenRA/pull/10492)]
* Changed the default values of `MinimumLaunchSpeed` and `MaximumLaunchSpeed` of missiles. [[#10636](https://github.com/OpenRA/OpenRA/pull/10636)]
* Renamed the `DeathType` property of the `Explodes` trait to `DeathTypes`. [[#9942](https://github.com/OpenRA/OpenRA/pull/9942)]
* Changed the map format to support splitting out rules, weapons, sequences, sounds and music into separate YAML files and added support for different map categories on the same map. [[#10839](https://github.com/OpenRA/OpenRA/pull/10839), [#10902](https://github.com/OpenRA/OpenRA/pull/10902), [#10898](https://github.com/OpenRA/OpenRA/pull/10898)]
* Changed `SubCellDefaultIndex` on the `MapGrid` entry in `mod.yaml` to `DefaultSubCell`. [[#10915](https://github.com/OpenRA/OpenRA/pull/10915)]
* Renamed `WithTurret`, `WithBarrel` and `WithReloadingTurret` to include `Sprite` in the trait name. [[#9541](https://github.com/OpenRA/OpenRA/pull/9541)]
* Renamed `WithDockingOverlay` to `WithDockedOverlay`. [[#10364](https://github.com/OpenRA/OpenRA/pull/10364)]
* Renamed `DemoTruck` to `AttackSuicides`, moved it to the `Common` namespace and changed it to work with aircraft. [[#10371](https://github.com/OpenRA/OpenRA/pull/10371)]
* Renamed `MaximumSpeed` to `Speed` on missiles. [[#10636](https://github.com/OpenRA/OpenRA/pull/10636)]
* Renamed `ROT` to `TurnSpeed`. [[#10863](https://github.com/OpenRA/OpenRA/pull/10863)]
* Renamed a few trait properties that measure ticks to use either `Delay` or `Duration` in their name, for consistency. [[#10711](https://github.com/OpenRA/OpenRA/pull/10711)]
* Renamed `EffectSequence` to `EffectImage` on `SpawnActorPower`. [[#11019](https://github.com/OpenRA/OpenRA/pull/11019)]
* Replaced RGBA and HSL colour definitions in YAML files with HTML-style hex notation. [[#9324](https://github.com/openra/openra/pull/9324), [#9961](https://github.com/openra/openra/pull/9961), [#10337](https://github.com/OpenRA/OpenRA/pull/10337)]
* Replaced the tags from the `Fake` and `PrimaryBuilding` traits with `WithDecoration`. [[#10216](https://github.com/OpenRA/OpenRA/pull/10216)]
* Refactored the `Cloak` trait to use `UncloakType`s. [[#9808](https://github.com/OpenRA/OpenRA/pull/9808), [#11105](https://github.com/OpenRA/OpenRA/pull/11105)]
* Refactored the hardcoded map options and videos into different traits. [[#10857](https://github.com/OpenRA/OpenRA/pull/10857)]
* Removed the `Fake` trait. [[#10216](https://github.com/OpenRA/OpenRA/pull/10216)]
* Removed `DisableMovementOnUpgrade`. Disable `Mobile` instead. [[#9438](https://github.com/OpenRA/OpenRA/pull/9438)]
* Removed the default values of the `RepairBuildings` and `RearmBuildings` properties of the `Airplane` trait. If your mod depends on the previous defaults, be sure to update your YAML rules manually since there is no upgrade rule for this change. [[#10233](https://github.com/OpenRA/OpenRA/pull/10233)]
* Removed deprecated OpenGL rendering features. [[#10249](https://github.com/OpenRA/OpenRA/pull/10249)]
* Removed `TransformOnPassenger`. Use [actor upgrades](https://github.com/OpenRA/OpenRA/wiki/Actor-Upgrades) instead. [[#10252](https://github.com/OpenRA/OpenRA/pull/10252), [#10386](https://github.com/OpenRA/OpenRA/pull/10386)]
* Removed the `Folders` node in `mod.yaml`. List directory paths in `Packages` instead. [[#10554](https://github.com/OpenRA/OpenRA/pull/10554/)]
* Removed package contents being prioritized over files in folders. Resort the `Packages` list to compensate. [[#10554](https://github.com/OpenRA/OpenRA/pull/10554/)]
* Removed the `Player.SetStance` function from the Lua API. Use a standby player and owner assignment instead. [[#10650](https://github.com/OpenRA/OpenRA/pull/10650)]
* Removed automatic map format upgrades. Use `OpenRA.Utility.exe --upgrade-map` instead. [[#10701](https://github.com/OpenRA/OpenRA/pull/10701)]
* Removed legacy mod upgrade rules. Use release 20151224 to upgrade if your mod is older. [[#10797](https://github.com/OpenRA/OpenRA/pull/10797)]
* Removed the `StartsRevealed` property from the `FrozenUnderFog` trait. [[#11144](https://github.com/OpenRA/OpenRA/pull/11144)]

**Map Editor**

* Fixed crash when saving into a folder containing a `.` char. [[#10344](https://github.com/OpenRA/OpenRA/pull/10344), [#10362](https://github.com/OpenRA/OpenRA/pull/10362)]
* Fixed not being able to select actors hiding behind larger actors. [[#9927](https://github.com/OpenRA/OpenRA/pull/9927)]
* Fixed tooltip margins in the map editor. [[#10913](https://github.com/OpenRA/OpenRA/pull/10913)]
* Fixed randomly re-ordering the actors with every save of a map. [[#11146](https://github.com/OpenRA/OpenRA/pull/11146)]
* Added tooltips for helper actors. [[#10015](https://github.com/OpenRA/OpenRA/pull/10015)]
* Added Shift + click flood fill for terrain tiles. [[#10642](https://github.com/OpenRA/OpenRA/pull/10642)]
* Changed the grid color to darker red. [[#10929](https://github.com/OpenRA/OpenRA/pull/10929)]

**Dedicated Server**

* Fixed `settings.yaml` conflicting when running multiple instances. [[#11005](https://github.com/OpenRA/OpenRA/pull/11005)]
* Added `OpenRA.Server.exe` while removing `Server.Dedicated=True` and `Server.DedicatedLoop=True` from `OpenRA.Game.exe`. [[#11005](https://github.com/OpenRA/OpenRA/pull/11005)]
* Added dedicated servers being able to query map info from the [Resource Center](http://resource.openra.net). [[#10992](https://github.com/OpenRA/OpenRA/pull/10992), [#11005](https://github.com/OpenRA/OpenRA/pull/11005)]
* Replaced the `Server.AllowBots` flag with `Server.DisableSinglePlayer`, which allows bots on servers, but prevents people from hogging dedicated servers by themselves. [[#10670](https://github.com/OpenRA/OpenRA/pull/10670)]

**Packaging & Utility**

* Fixed `OpenRA.Utility.exe --shp` complaining about the next PNG file when errors in the previous image occurred. [[#10877](https://github.com/OpenRA/OpenRA/pull/10877)]
* Fixed issues with the Linux appdata metadata file. [[#10931](https://github.com/OpenRA/OpenRA/pull/10931), [#11228](https://github.com/OpenRA/OpenRA/pull/11228)]
* Added `make nunit` to the Unix Makefile to run unit tests on the command line. [[#8861](https://github.com/OpenRA/OpenRA/pull/8861), [#10110](https://github.com/OpenRA/OpenRA/pull/10110), [#10326](https://github.com/OpenRA/OpenRA/pull/10326)]
* Added a utility command to check for explicit interface implementation violations. [[#10143](https://github.com/OpenRA/OpenRA/pull/10143)]
* Added a utility command to resize existing maps. [[#10353](https://github.com/OpenRA/OpenRA/pull/10353)]
* Added a utility command to print all custom rules of a specified map. [[#10948](https://github.com/OpenRA/OpenRA/pull/10948)]
* Changed map import commands to include the name of the mod. [[#10404](https://github.com/OpenRA/OpenRA/pull/10404)]
* Changed the preferred NUnit version to 3.0.1 (from 2.6.4). [[#10309](https://github.com/OpenRA/OpenRA/pull/10309), [#10333](https://github.com/OpenRA/OpenRA/pull/10333)]
* Updated the Eluant library to version 20160124. [[#10588](https://github.com/OpenRA/OpenRA/pull/10588)]
* Updated the SharpFont library to version 3.1.0. [[#10666](https://github.com/OpenRA/OpenRA/pull/10666)]
* Updated the Mono.NAT library to version 1.2.24. [[#10666](https://github.com/OpenRA/OpenRA/pull/10666)]
* Updated the SDL library to version 2.0.4 on Windows. [[#10599](https://github.com/OpenRA/OpenRA/pull/10599), [#10847](https://github.com/OpenRA/OpenRA/pull/10847)]
* Recompressed a number of SHP files. [[#10516](https://github.com/OpenRA/OpenRA/pull/10516)]

20151224
--------

**General Improvements**

* Fixed a crash when checking the player IP in the lobby. [[#9215](https://github.com/OpenRA/OpenRA/pull/9215)]
* Fixed a crash in the map browser caused by maps with missing Author. [[#9425](https://github.com/OpenRA/OpenRA/pull/9425)]
* Fixed a long-standing memory-corruption issue that caused sporadic crashes on Windows systems. [[#9437](https://github.com/openra/openra/pull/9437)]
* Fixed a crash when using the "Select units by type" hotkey just when a selected unit died. [[#9545](https://github.com/openra/openra/pull/9545)]
* Fixed missing turret recoil. [[#9588](https://github.com/OpenRA/OpenRA/pull/9588)]
* Fixed attack move not working properly in certain situations. [[#9581](https://github.com/OpenRA/OpenRA/pull/9581), [#10213](https://github.com/OpenRA/OpenRA/pull/10213)]
* Fixed replay playback freezing after a player disconnects. [[#9389](https://github.com/openra/openra/pull/9389), [#9769](https://github.com/OpenRA/OpenRA/pull/9769)]
* Fixed a collection of targeting and visibility issues. [[#9090](https://github.com/openra/openra/pull/9090), [#9672](https://github.com/openra/openra/pull/9672), [#10007](https://github.com/OpenRA/OpenRA/pull/10007), [#10042](https://github.com/OpenRA/OpenRA/pull/10242)]
* Fixed a collection of AI bugs and limitations. [[#9222](https://github.com/OpenRA/OpenRA/pull/9222), [#9256](https://github.com/OpenRA/OpenRA/pull/9256), [#9442](https://github.com/OpenRA/OpenRA/pull/9442)]
* Fixed a collection of issues with aircraft behaviour. [[#8886](https://github.com/OpenRA/OpenRA/pull/8886), [#8938](https://github.com/OpenRA/OpenRA/pull/8938), [#9036](https://github.com/OpenRA/OpenRA/pull/9036), [#9054](https://github.com/OpenRA/OpenRA/pull/9054), [#9777](https://github.com/openra/openra/pull/9777), [#9782](https://github.com/openra/openra/pull/9782)]
* Fixed issues with decorations on production buildings after capture. [[#9812](https://github.com/openra/openra/pull/9812), [#9813](https://github.com/openra/openra/pull/9813)]
* Fixed rallypoints not being reset after capture. [[#9828](https://github.com/openra/openra/pull/9828)]
* Fixed long strings overlapping other elements in the UI. [[#9920](https://github.com/OpenRA/OpenRA/pull/9920), [#9949](https://github.com/openra/openra/pull/9949)]
* Fixed observer statistics window showing disabled support powers. [[#9950](https://github.com/openra/openra/pull/9950)]
* Fixed a crash related to capturing enemy production structures in missions. [[#9919](https://github.com/OpenRA/OpenRA/pull/9919)]
* Fixed an exploit that allowed the color validator to be bypassed. [[#9922](https://github.com/OpenRA/OpenRA/pull/9922)]
* Fixed queued deployment exploit. [[#9987](https://github.com/OpenRA/OpenRA/pull/9987)]
* Fixed a crash when spawning resources outside the map borders. [[#10062](https://github.com/OpenRA/OpenRA/pull/10062)]
* Added a new server browser and lobby designed around a new global chat channel. [[#8636](https://github.com/OpenRA/OpenRA/pull/8636), [#8792](https://github.com/OpenRA/OpenRA/pull/8792), [#9355](https://github.com/OpenRA/OpenRA/pull/9355), [#9491](https://github.com/OpenRA/OpenRA/pull/9491), [#9546](https://github.com/openra/openra/pull/9546), [#9586](https://github.com/openra/openra/pull/9586), [#9682](https://github.com/openra/openra/pull/9682), [#9692](https://github.com/openra/openra/pull/9692), [#9744](https://github.com/OpenRA/OpenRA/pull/9744), [#9772](https://github.com/openra/openra/pull/9772), [#9884](https://github.com/openra/openra/pull/9884), [#9855](https://github.com/openra/openra/pull/9855), [#9915](https://github.com/openra/openra/pull/9915), [#9877](https://github.com/openra/openra/pull/9877), [#10008](https://github.com/OpenRA/OpenRA/pull/10008), [#10063](https://github.com/OpenRA/OpenRA/pull/10063)]
* Added a game speed selector for both single-player (skirmish/missions) and multi-player games. [[#9255](https://github.com/OpenRA/OpenRA/pull/9255), [#9387](https://github.com/openra/openra/pull/9387), [#9486](https://github.com/OpenRA/OpenRA/pull/9486), [#9628](https://github.com/OpenRA/OpenRA/pull/9628), [#9818](https://github.com/OpenRA/OpenRA/pull/9818)]
* Added filtering by number of players to the map chooser. [[#9361](https://github.com/OpenRA/OpenRA/pull/9361)]
* Added building placement awareness to units.  They will move out of the way if they occupy the location at which a player wants to place a building. [[#9239](https://github.com/OpenRA/OpenRA/pull/9239)]
* Added support for more hotkeys for spectators, and for scrolling the map. [[#9307](https://github.com/OpenRA/OpenRA/pull/9307), [#9520](https://github.com/OpenRA/OpenRA/pull/9520), [#9540](https://github.com/OpenRA/OpenRA/pull/9540)]
* Added support for "joystick" scrolling using the right mouse button as in Tiberian Sun and Red Alert 2. [[#9518](https://github.com/OpenRA/OpenRA/pull/9518), [#9638](https://github.com/OpenRA/OpenRA/pull/9638), [#9873](https://github.com/OpenRA/OpenRA/pull/9873)]
* Added logging of players joining servers to the server.log file. [[#10131](https://github.com/OpenRA/OpenRA/pull/10131)]
* Changed mod asset installation to use the shared mod chooser. [[#8773](https://github.com/OpenRA/OpenRA/pull/8773), [#9263](https://github.com/OpenRA/OpenRA/pull/9263), [#9537](https://github.com/OpenRA/OpenRA/pull/9537)]
* Changed radar notifications to be visible to allies and spectators. [[#9307](https://github.com/OpenRA/OpenRA/pull/9307)]
* Changed the default unit stance to `Defend` for human players. [[#9611](https://github.com/OpenRA/OpenRA/pull/9611)]
* Improved battlefield news updating. [[#9916](https://github.com/OpenRA/OpenRA/pull/9916)]
* Improved logging and fallback behavior when hardware cursors fail. [[#10196](https://github.com/OpenRA/OpenRA/pull/10196)]

**Tiberian Dawn**

* Fixed SAM sites not closing after killing their target or being ordered to stop. [[#9762](https://github.com/OpenRA/OpenRA/pull/9762)]
* Fixed issues in several mission scripts. [[#9280](https://github.com/OpenRA/OpenRA/pull/9280), [#9417](https://github.com/OpenRA/OpenRA/pull/9417), [#9928](https://github.com/OpenRA/OpenRA/pull/9928), [#10058](https://github.com/OpenRA/OpenRA/pull/10058), [#10059](https://github.com/OpenRA/OpenRA/pull/10059)]
* Added several new multi-player maps. [[#9018](https://github.com/OpenRA/OpenRA/pull/9018), [#9534](https://github.com/OpenRA/OpenRA/pull/9534), [#9564](https://github.com/OpenRA/OpenRA/pull/9564)]
* Added more tiles to the DESERT tileset, and fixed some cliff tiles that were incorrectly marked as buildable. [[#9273](https://github.com/OpenRA/OpenRA/pull/9273), [#9284](https://github.com/OpenRA/OpenRA/pull/9284)]
* Added two new single-player missions: Special Ops GDI01 from the Nintendo 64 version of C&C TD, and GDI06 featuring the Commando. [[#9118](https://github.com/openra/openra/pull/9118), [#9485](https://github.com/openra/openra/pull/9485), [#9550](https://github.com/OpenRA/OpenRA/pull/9550), [#9887](https://github.com/OpenRA/OpenRA/pull/9887), [#10060](https://github.com/OpenRA/OpenRA/pull/10060)]
* Changed name of the "Defence" production queue to "Support". [[#9062](https://github.com/OpenRA/OpenRA/pull/9062)]
* Changed balance: [[#9506](https://github.com/openra/openra/pull/9506)]
  * Reduced price of SAM sites from 750 to 700.
  * Reduced price for the MLRS from 1200 to 1000.
  * Reduced value of blue Tiberium.
  * Increased repair speed of the repair pad.
  * Increased chance of infantry evading being crushed.
  * Increased delay between air strikes from 3:00min to 3:30min.
  * Reduced veterancy bonuses. [[#9017](https://github.com/OpenRA/OpenRA/pull/9017)]
  * Sandbags and chain link barriers no longer block projectiles. [[#9339](https://github.com/OpenRA/OpenRA/pull/9339)]
  * Crates are now hidden under the fog, and spawn only after one minute. [[#9096](https://github.com/OpenRA/OpenRA/pull/9096), [#9060](https://github.com/openra/openra/pull/9060), [#9637](https://github.com/OpenRA/OpenRA/pull/9637), [#10229](https://github.com/OpenRA/OpenRA/pull/10229)]
* Changed airplane's cruise altitude to twice its former value. [[#9618](https://github.com/OpenRA/OpenRA/pull/9618), [#9886](https://github.com/OpenRA/OpenRA/pull/9886)]

**Red Alert**

* Fixed smudges being displayed on interior clear tiles. [[#9133](https://github.com/OpenRA/OpenRA/pull/9133)]
* Fixed buildings remaining visible under fog after being destroyed if the player has a GPS. [[#8797](https://github.com/OpenRA/OpenRA/pull/8797)]
* Fixed a couple of issues related to the identity of spies. [[#8699](https://github.com/OpenRA/OpenRA/pull/8699), [#10018](https://github.com/OpenRA/OpenRA/pull/10018)]
* Fixed water palette rotation effects in the DESERT tileset. [[#9103](https://github.com/OpenRA/OpenRA/pull/9103)]
* Fixed units automatically attacking oil derricks in `Arctic Triangle Affair`. [[#9563](https://github.com/OpenRA/OpenRA/pull/9563)]
* Fixed the chinook selection box size. [[#9568](https://github.com/OpenRA/OpenRA/pull/9568)]
* Fixed a collection of mission issues. [[#8727](https://github.com/OpenRA/OpenRA/pull/8727), [#9314](https://github.com/OpenRA/OpenRA/pull/9314), [#9412](https://github.com/OpenRA/OpenRA/pull/9412), [#9417](https://github.com/OpenRA/OpenRA/pull/9417), [#9448](https://github.com/OpenRA/OpenRA/pull/9448), [#9462](https://github.com/openra/openra/pull/9462), [#9563](https://github.com/OpenRA/OpenRA/pull/9563), [#9567](https://github.com/OpenRA/OpenRA/pull/9567), [#9600](https://github.com/OpenRA/OpenRA/pull/9600), [#9972](https://github.com/OpenRA/OpenRA/pull/9972), [#9969](https://github.com/OpenRA/OpenRA/pull/9969), [#10206](https://github.com/OpenRA/OpenRA/pull/10206), [#10267](https://github.com/OpenRA/OpenRA/pull/10267)]
* Fixed the health bars of explosive barrels being visible. [[#9758](https://github.com/OpenRA/OpenRA/pull/9758)]
* Fixed MAD tanks destroying trees. [[#9842](https://github.com/openra/openra/pull/9842)]
* Fixed a number of GPS-related bugs and inconsistencies with respect to targeting and vision. [[#9958](https://github.com/openra/openra/pull/9958), [#10023](https://github.com/OpenRA/OpenRA/pull/10023), [#10120](https://github.com/OpenRA/OpenRA/pull/10120), [#10242](https://github.com/OpenRA/OpenRA/pull/10242)]
* Fixed crash when trying to load "Bomber John" minigame. [[#10009](https://github.com/OpenRA/OpenRA/pull/10009), [#10013](https://github.com/OpenRA/OpenRA/pull/10013)]
* Fixed the "RushAI" building naval structures despite never producing naval units. [[#10056](https://github.com/OpenRA/OpenRA/pull/10056)]
* Added new single-player missions: Soviet 02b, 03, 06a, 06b and 07. [[#9515](https://github.com/OpenRA/OpenRA/pull/9515), [#9034](https://github.com/OpenRA/OpenRA/pull/9034), [#9562](https://github.com/openra/openra/pull/9562), [#9655](https://github.com/openra/openra/pull/9655), [#9656](https://github.com/OpenRA/OpenRA/pull/9656), [#9657](https://github.com/OpenRA/OpenRA/pull/9657), [#9846](https://github.com/OpenRA/OpenRA/pull/9846), [#10247](https://github.com/OpenRA/OpenRA/pull/10247)]
* Added GPS icons to badger planes. [[#9218](https://github.com/OpenRA/OpenRA/pull/9218)]
* Added weather effects to Fort Lonestar & Snow Town. [[#8766](https://github.com/OpenRA/OpenRA/pull/8766)]
* Added two new skirmish maps: ["Tabula Rasa"](http://resource.openra.net/maps/5470/) and ["Sidestep"](http://resource.openra.net/maps/6421/). [[#10019](https://github.com/OpenRA/OpenRA/pull/10019)]
* Added difficulty levels to the Fort Lonestar mini-game. [[#10244](https://github.com/OpenRA/OpenRA/pull/10244)]
* Changed balance:
   * Gap generators remain functional when shroud is disabled in the lobby. [[#8792](https://github.com/OpenRA/OpenRA/pull/8792)]
   * Shock trooper health reduced from `100` to `60`. [[#9248](https://github.com/OpenRA/OpenRA/pull/9248)]
   * Sonar pulse no longer reveals shroud. [[#9084](https://github.com/OpenRA/OpenRA/pull/9084)]
   * Sandbags and chain link barriers no longer block projectiles. [[#9339](https://github.com/OpenRA/OpenRA/pull/9339)]
   * Destroyed planes crash at a steeper angle. [[#9469](https://github.com/OpenRA/OpenRA/pull/9469)]
   * MCVs can only be found in crates if the player has lost their last one. [[#9649](https://github.com/OpenRA/OpenRA/pull/9649)]
   * Hijackers now cloak when stationary, are faster and less likely to be crushed. [[#9668](https://github.com/openra/openra/pull/9668), [#9821](https://github.com/openra/openra/pull/9821)]
   * Reduced chinook vision range from 12 to 10 cells. [[#9668](https://github.com/openra/openra/pull/9668)]
   * Reduced flak truck weapon range against ground targets from 8 to 6 cells. [[#9668](https://github.com/openra/openra/pull/9668), [#9992](https://github.com/OpenRA/OpenRA/pull/9992)]
   * Reduced veterancy bonuses. [[#9017](https://github.com/OpenRA/OpenRA/pull/9017)]
   * Fake structures are no longer revealed by their health bar. [[#9730](https://github.com/OpenRA/OpenRA/pull/9730)]
   * Changed Spy power plant infiltration power to 20 seconds, down from 30. [[#9984](https://github.com/OpenRA/OpenRA/pull/9984)]
   * Chrono Tank teleport charge delay reduced from 20 seconds to 12. [[#9992](https://github.com/OpenRA/OpenRA/pull/9992)]
   * Tesla Tank no longer needs to turn towards the enemy to shoot at targets. [[#9992](https://github.com/OpenRA/OpenRA/pull/9992)]
   * Phase Transport passenger count increased from 3 to 4. [[#9992](https://github.com/OpenRA/OpenRA/pull/9992)]
   * Phase Transport movement speed increased to match APC. [[#9992](https://github.com/OpenRA/OpenRA/pull/9992)]
   * Phase Transport vision range increased from 6 cells to 7 cells. [[#9992](https://github.com/OpenRA/OpenRA/pull/9992)]
   * Crates are now hidden under the fog, and spawn only after one minute. [[#9096](https://github.com/OpenRA/OpenRA/pull/9096), [#9060](https://github.com/openra/openra/pull/9060), [#9637](https://github.com/OpenRA/OpenRA/pull/9637), [#10229](https://github.com/OpenRA/OpenRA/pull/10229)]
   * Supply & Demo Truck vision range increased from 3 to 4 cells. [[#10020](https://github.com/OpenRA/OpenRA/pull/10020)]
   * Added a secondary exit to the Kennel to reduce chances of unintentionally blocking production. [[#10095](https://github.com/OpenRA/OpenRA/pull/10095)]
* Changed chrono tanks to use a support-power-like charge bar instead of pips. [[#9700](https://github.com/OpenRA/OpenRA/pull/9700), [#9708](https://github.com/OpenRA/OpenRA/pull/9708)]
* Changed the cloak effect to use tranlucency instead of shadow. [[#8996](https://github.com/OpenRA/OpenRA/pull/8996)]
* Changed ammo box map prop to not be selectable. [[#10038](https://github.com/OpenRA/OpenRA/pull/10038)]

**Dune 2000**

* Fixed some cliffs and rocks in the `ARAKIS` tileset not blocking paths. [[#9185](https://github.com/OpenRA/OpenRA/pull/9185), [#9323](https://github.com/OpenRA/OpenRA/pull/9323)]
* Fixed Fremen sietches being damaged without concrete foundations. [[#9527](https://github.com/OpenRA/OpenRA/pull/9527)]
* Fixed missing Fremen selection voice. [[#9674](https://github.com/OpenRA/OpenRA/pull/9674)]
* Fixed missing observer clock. [[#9719](https://github.com/OpenRA/OpenRA/pull/9719)]
* Fixed semi-transparent shroud overlay. [[#10001](https://github.com/OpenRA/OpenRA/pull/10001)]
* Fixed spice growing on unsuitable terrain. [[#10037](https://github.com/OpenRA/OpenRA/pull/10037), [#10074](https://github.com/OpenRA/OpenRA/pull/10074)]
* Fixed Outpost artwork offsets. [[#10105](https://github.com/OpenRA/OpenRA/pull/10105)]
* Fixed a crash when placing concrete slabs outside the map borders. [[#10214](https://github.com/OpenRA/OpenRA/pull/10214)]
* Fixed buildings built on rock shortly showing their damaged frames when repairing. [[#10238](https://github.com/OpenRA/OpenRA/pull/10238)]
* Added spice blooms. [[#8987](https://github.com/OpenRA/OpenRA/pull/8987), [#9888](https://github.com/OpenRA/OpenRA/pull/9888), [#9974](https://github.com/openra/openra/pull/9974), [#9888](https://github.com/OpenRA/OpenRA/pull/9888), [#9926](https://github.com/OpenRA/OpenRA/pull/9926)]
* Added the Thumper infantry. [[#9771](https://github.com/OpenRA/OpenRA/pull/9771), [#9948](https://github.com/OpenRA/OpenRA/pull/9948), [#10014](https://github.com/OpenRA/OpenRA/pull/10014)]
* Added new missions Atreides02a and Atreides02b. [[#9402](https://github.com/openra/openra/pull/9402), [#9512](https://github.com/openra/openra/pull/9512)]
* Added upgrade indicator to production structures. [[#10104](https://github.com/OpenRA/OpenRA/pull/10104)]
* Added suicide bombing behaviour to the Saboteur. [[#10092](https://github.com/OpenRA/OpenRA/pull/10092)]
* Added production speedup from multiple factories. [[#9997](https://github.com/OpenRA/OpenRA/pull/9997)]
* Changed internal actor and weapon names to match the original game. Use the utility to upgrade your maps automatically. [[#9278](https://github.com/OpenRA/OpenRA/pull/9278), [#9283](https://github.com/OpenRA/OpenRA/pull/9283)]
* Changed game balance to match the original game. [[#9282](https://github.com/OpenRA/OpenRA/pull/9282), [#9338](https://github.com/OpenRA/OpenRA/pull/9338), [#9340](https://github.com/OpenRA/OpenRA/pull/9340),[#9341](https://github.com/OpenRA/OpenRA/pull/9341), [#9407](https://github.com/OpenRA/OpenRA/pull/9407), [#9406](https://github.com/OpenRA/OpenRA/pull/9406), [#9408](https://github.com/OpenRA/OpenRA/pull/9408), [#9418](https://github.com/OpenRA/OpenRA/pull/9418), [#9453](https://github.com/OpenRA/OpenRA/pull/9453), [#9521](https://github.com/openra/openra/pull/9521), [#9458](https://github.com/openra/openra/pull/9458), [#9459](https://github.com/OpenRA/OpenRA/pull/9459), [#9615](https://github.com/openra/openra/pull/9615), [#9676](https://github.com/openra/openra/pull/9676), [#9702](https://github.com/OpenRA/OpenRA/pull/9702), [#9785](https://github.com/openra/openra/pull/9785), [#9825](https://github.com/OpenRA/OpenRA/pull/9825), [#9898](https://github.com/openra/openra/pull/9898), [#9917](https://github.com/OpenRA/OpenRA/pull/9917), [#9947](https://github.com/openra/openra/pull/9947), [#9934](https://github.com/OpenRA/OpenRA/pull/9934), [#9898](https://github.com/openra/openra/pull/9898), [#9941](https://github.com/openra/openra/pull/9941), [#10085](https://github.com/OpenRA/OpenRA/pull/10085), [#10082](https://github.com/OpenRA/OpenRA/pull/10082)]

**Engine / Modding / Scripting**

* Fixed move animations freezing after an actor attacks. [[#8988](https://github.com/OpenRA/OpenRA/pull/8988)]
* Fixed some minor Lua API and trait documentation errors. [[#9134](https://github.com/OpenRA/OpenRA/pull/9134)]
* Fixed a potential crash in `Attack*` if no armaments are enabled. [[#9304](https://github.com/OpenRA/OpenRA/pull/9304)]
* Fixed overlay traits being visible when they are not active. [[#9377](https://github.com/OpenRA/OpenRA/pull/9377), [#9681](https://github.com/OpenRA/OpenRA/pull/9681)]
* Fixed queued actions running in a different order to which they were queued. [[#9288](https://github.com/OpenRA/OpenRA/pull/9288), [#9749](https://github.com/openra/openra/pull/9749)]
* Fixed actors with large health radii not receiving damage from some warhead impacts. [[#9174](https://github.com/OpenRA/OpenRA/pull/9174)]
* Fixed map `StartingMusic` overriding `BackgroundMusic`. [[#9666](https://github.com/OpenRA/OpenRA/pull/9666)]
* Fixed a crash when spawning resources near the edges on maps with bogus cordons. [[#9528](https://github.com/OpenRA/OpenRA/pull/9528)]
* Fixed a bug with newly produced units teleporting outside their factory. [[#9760](https://github.com/OpenRA/OpenRA/pull/9760)]
* Fixed an issue with some upgrade rules not being run when upgrading a mod or a map from an older engine version. [[#9909](https://github.com/OpenRA/OpenRA/pull/9909)]
* Fixed a potential crash due to a race condition in `UpgradeActorsNear`. [[#10010](https://github.com/OpenRA/OpenRA/pull/10010)]
* Fixed a crash when producing an actor without any `IOccupySpace` traits in conjunction with `UpgradeActorsNear`. [[#10170](https://github.com/OpenRA/OpenRA/pull/10170)]
* Fixed `DamagedWithoutFoundation` causing more initial damage than it should. [[#10238](https://github.com/OpenRA/OpenRA/pull/10238)]
* Added support for weather particle effects for maps and missions. [[#8766](https://github.com/OpenRA/OpenRA/pull/8766), [#9921](https://github.com/OpenRA/OpenRA/pull/9921)]
* Added support for sequences that combine art from multiple sprites. [[#9547](https://github.com/OpenRA/OpenRA/pull/9547)]
* Added new lint checks for validating mod and map rules. [[#8749](https://github.com/OpenRA/OpenRA/pull/8749), [#9701](https://github.com/OpenRA/OpenRA/pull/9701), [#9384](https://github.com/OpenRA/OpenRA/pull/9384), [#9748](https://github.com/openra/openra/pull/9748), [#9720](https://github.com/OpenRA/OpenRA/pull/9720)]
* Added support for random sprite sequences in the `Bullet` projectile. [[#8952](https://github.com/OpenRA/OpenRA/pull/8952), [#9186](https://github.com/OpenRA/OpenRA/pull/9186)]
* Added support for map-placed actors with plug upgrades. [#9159](https://github.com/OpenRA/OpenRA/pull/9159)]
* Added upgrade support to several traits. [[#8727](https://github.com/OpenRA/OpenRA/pull/8727), [#8838](https://github.com/OpenRA/OpenRA/pull/8838), [#9200](https://github.com/OpenRA/OpenRA/pull/9200), [#9270](https://github.com/OpenRA/OpenRA/pull/9270)]
* Added `RangeMultiplier` trait to apply a range modifier via an upgrade. [[#8760](https://github.com/OpenRA/OpenRA/pull/8760)]
* Added a `DisableMovementOnUpgrade` trait to disable an actors movement via an upgrade. [[#9435](https://github.com/OpenRA/OpenRA/pull/9435)]
* Added `IRulesetLoaded` interface for TraitInfos that need to query information during initialization. [[#8760](https://github.com/OpenRA/OpenRA/pull/8760), [#9447](https://github.com/openra/openra/pull/9447), [#9450](https://github.com/openra/openra/pull/9450), [#9532](https://github.com/OpenRA/OpenRA/pull/9532)]
* Added support for custom icon overlay palettes. [[#9129](https://github.com/OpenRA/OpenRA/pull/9129), [#9220](https://github.com/OpenRA/OpenRA/pull/9220)]
* Added the ability to include allies to the `HideMapCrateAction` trait. [[#9219](https://github.com/OpenRA/OpenRA/pull/9219)]
* Added a visualisation for warhead spreads to the combat debug overlay. [[#9465](https://github.com/OpenRA/OpenRA/pull/9465)]
* Added support for defining music tracks in `map.yaml`. [[#9488](https://github.com/OpenRA/OpenRA/pull/9488)]
* Added a function to check for prerequisites to the Lua API. [[#9471](https://github.com/openra/openra/pull/9471)]
* Added a function for changing background audio to the Lua API. [[#9494](https://github.com/OpenRA/OpenRA/pull/9494)]
* Added `Height` property to `BlocksProjectiles` for limiting blockage. [[#9706](https://github.com/OpenRA/OpenRA/pull/9706)]
* Added support for actor-producing support powers. [[#9521](https://github.com/openra/openra/pull/9521)]
* Added cursor and stances definitions to the `Armament` trait. [[#8768](https://github.com/openra/openra/pull/8768)]
* Added support for configuring the cruise altitude, delayed homing activation, and airbursts to missiles. [[#8717](https://github.com/openra/openra/pull/8717), [#9646](https://github.com/openra/openra/pull/9646), [#9746](https://github.com/openra/openra/pull/9746), [#10035](https://github.com/OpenRA/OpenRA/pull/10035), [#10114](https://github.com/OpenRA/OpenRA/pull/10144)]
* Added initial support for tileset depth sprites. [[#9476](https://github.com/OpenRA/OpenRA/pull/9476)]
* Added information about movement classes to the debug output of the domain calculation. [[#9633](https://github.com/openra/openra/pull/9633)]
* Added checks for invalid HVA files. [[#9718](https://github.com/OpenRA/OpenRA/pull/9718)]
* Added an `ActorInit` for unit stances. [[#9611](https://github.com/OpenRA/OpenRA/pull/9611)]
* Added the Lua player API properties `InternalName`, `IsNonCombantant` and `IsLocalPlayer`. [[#9924](https://github.com/OpenRA/OpenRA/pull/9924)]
* Improved logging for OpenGL errors that occur at game start. [[#9474](https://github.com/openra/openra/pull/9474)]
* Improved in-game performance and memory usage. [[#9022](https://github.com/OpenRA/OpenRA/pull/9022), [#9023](https://github.com/OpenRA/OpenRA/pull/9023), [#9058](https://github.com/OpenRA/OpenRA/pull/9058), [#9105](https://github.com/OpenRA/OpenRA/pull/9105), [#9140](https://github.com/OpenRA/OpenRA/pull/9140), [#9141](https://github.com/OpenRA/OpenRA/pull/9141), [#9144](https://github.com/OpenRA/OpenRA/pull/9144), [#9246](https://github.com/OpenRA/OpenRA/pull/9246), [#9250](https://github.com/OpenRA/OpenRA/pull/9250), [#9264](https://github.com/OpenRA/OpenRA/pull/9264), [#9279](https://github.com/OpenRA/OpenRA/pull/9279), [#9293](https://github.com/OpenRA/OpenRA/pull/9293), [#9295](https://github.com/OpenRA/OpenRA/pull/9295), [#9296](https://github.com/OpenRA/OpenRA/pull/9296), [#9302](https://github.com/OpenRA/OpenRA/pull/9302), [#9356](https://github.com/OpenRA/OpenRA/pull/9356), [#9359](https://github.com/OpenRA/OpenRA/pull/9359), [#9332](https://github.com/OpenRA/OpenRA/pull/9332), [#9313](https://github.com/OpenRA/OpenRA/pull/9313), [#9262](https://github.com/OpenRA/OpenRA/pull/9262), [#9400](https://github.com/OpenRA/OpenRA/pull/9400), [#9445](https://github.com/OpenRA/OpenRA/pull/9445), [#9635](https://github.com/OpenRA/OpenRA/pull/9635), [#9636](https://github.com/OpenRA/OpenRA/pull/9636), [#9753](https://github.com/OpenRA/OpenRA/pull/9753), [#9852](https://github.com/openra/openra/pull/9852)]
* Improved support for custom player palettes remap ranges. [[#9654](https://github.com/OpenRA/OpenRA/pull/9654)]
* Improved `DeployToUpgrade` trait with various new options. [[#9124](https://github.com/OpenRA/OpenRA/pull/9124), [#9578](https://github.com/OpenRA/OpenRA/pull/9578), [#10014](https://github.com/OpenRA/OpenRA/pull/10014)]
* Changed several trait properties from cell ranges to world ranges. [[#9301](https://github.com/OpenRA/OpenRA/pull/9301)]
* Changed the way that the map grid type is defined in mod.yaml. Modders will have to manually adjust their mods for this change. [[#9342](https://github.com/OpenRA/OpenRA/pull/9342), [#9526](https://github.com/OpenRA/OpenRA/pull/9526)]
* Changed the names of several other render traits to follow existing conventions. [[#9390](https://github.com/OpenRA/OpenRA/pull/9390), [#9542](https://github.com/OpenRA/OpenRA/pull/9542)]
* Changed the output logging format for dedicated servers. [[#9026](https://github.com/OpenRA/OpenRA/pull/9026)]
* Replaced the type-specific `Targetable*` traits with a new, unified `Targetable` trait. [[#8727](https://github.com/OpenRA/OpenRA/pull/8727)]
* Replaced the `SpawnViceroid` and `LeavesHusk` traits with the new `SpawnActorOnDeath` trait. [[#8744](https://github.com/OpenRA/OpenRA/pull/8744), [#9051](https://github.com/OpenRA/OpenRA/pull/9051), [#9870](https://github.com/OpenRA/OpenRA/pull/9870)]
* Replaced the `Plane` and `Helicopter` traits with a new, unified `Aircraft` trait. [[#9054](https://github.com/OpenRA/OpenRA/pull/9054)]
* Removed engine assumption that 0% versus an armor type means actors with that armor are not targetable. Use `ValidTargets`/`InvalidTargets` instead. [[#9006](https://github.com/OpenRA/OpenRA/pull/9006)]
* Removed the specific `Render*` traits. Use `RenderSprites` + `WithSpriteBody` and its derivatives instead. [[#9004](https://github.com/OpenRA/OpenRA/pull/9004), [#9189](https://github.com/OpenRA/OpenRA/pull/9189), [#9231](https://github.com/OpenRA/OpenRA/pull/9231)]
* Removed `WaterPaletteRotation`. Use `RotationPaletteEffect` instead. [[#9103](https://github.com/OpenRA/OpenRA/pull/9103)]
* Removed the `Heal` and `AutoHeal` traits. Use the regular `Attack*` traits instead. [[#8768](https://github.com/openra/openra/pull/8768)]

**Map Editor**

* Fixed maps appearing multiple times in the map chooser after saving. [[#9661](https://github.com/OpenRA/OpenRA/pull/9661)]
* Fixed spawn point, camera, waypoint and wormspawner symbols not being shown in the player's colour. [[#10022](https://github.com/OpenRA/OpenRA/pull/10022)]
* Fixed player Creeps having no enemies defined. [[#10145](https://github.com/OpenRA/OpenRA/pull/10145)]
* Added a cell coordinate display. [[#9089](https://github.com/OpenRA/OpenRA/pull/9089)]
* Added a map cash counter. [[#9139](https://github.com/OpenRA/OpenRA/pull/9139), [#9711](https://github.com/openra/openra/pull/9711)]
* Added more information to actor tooltips. [[#9715](https://github.com/OpenRA/OpenRA/pull/9715), [#9925](https://github.com/openra/openra/pull/9925), [#9971](https://github.com/OpenRA/OpenRA/pull/9971)]
* Added a copy & paste function. [[#9885](https://github.com/OpenRA/OpenRA/pull/9885)]
* Changed actor rotation to use the mouse scrollwheel instead of left-clicking on them. [[#9258](https://github.com/OpenRA/OpenRA/pull/9258)]
* Changed the tile/overlay/actor list to use the full screen height. [[#9551](https://github.com/OpenRA/OpenRA/pull/9551)]
* Changed the default save directory from the game directory to the support one. [[#9929](https://github.com/OpenRA/OpenRA/pull/9929)]

**Packaging & Utility**

* Added checks for syntax errors in Lua scripts. [[#8939](https://github.com/OpenRA/OpenRA/pull/8939)]
* Added a check for missing `luac` installations. [[#9330](https://github.com/OpenRA/OpenRA/pull/9330)]
* Added simple argument verification. [[#9397](https://github.com/openra/openra/pull/9397), [#9714](https://github.com/openra/openra/pull/9714)]
* Improved the Windows installer options. [[#10106](https://github.com/OpenRA/OpenRA/pull/10106)]
* Updated the bundled MaxMind GeoIP library to version 2.3.1. [[#9175](https://github.com/OpenRA/OpenRA/pull/9175)]
* Removed the actor stats export command. [[#9272](https://github.com/OpenRA/OpenRA/pull/9272)]
* Removed redundant palette and cursor files. [[#9483](https://github.com/openra/openra/pull/9483)]

20150919
-----------------

**General Improvements**

* Fixed a crash when activating a support power at the same time as becoming low power. [[#8682](https://github.com/OpenRA/OpenRA/pull/8682)]
* Fixed a crash during building placement under rare circumstances. [[#8701](https://github.com/OpenRA/OpenRA/pull/8701)]
* Fixed a crash when switching mods after launching the game via an `openra://` URL on Windows. [[#8716](https://github.com/openra/openra/pull/8716)]
* Fixed a crash when canceling a repair order at the wrong time. [[#8791](https://github.com/openra/openra/pull/8791)]
* Fixed a rare crash when changing color in the lobby. [[#8401](https://github.com/OpenRA/OpenRA/pull/8401)]
* Fixed multiple crashes that could be caused by malicious player or server names. [[#8137](https://github.com/OpenRA/OpenRA/pull/8137)]
* Fixed the color picker not rendering the color palette in certain situations. [[#8618](https://github.com/OpenRA/OpenRA/pull/8618)]
* Fixed drop-down menu tooltips persisting after closing the menu. [[#8946](https://github.com/OpenRA/OpenRA/pull/8946)]
* Fixed turrets not being able to target fast moving actors. [[#7940](https://github.com/OpenRA/OpenRA/pull/7940)]
* Fixed the options button blinking during skirmish and multiplayer games. [[#8590](https://github.com/OpenRA/OpenRA/pull/8590)]
* Fixed visual glitches with infantry animations. [[#8072](https://github.com/OpenRA/OpenRA/pull/8072), [#8497](https://github.com/OpenRA/OpenRA/pull/8497)]
* Added a keyboard shortcut to hide the UI. [[#8582](https://github.com/openra/openra/pull/8582)]
* Added a lobby notification indicating when a map is selected with custom rules. [[#8652](https://github.com/OpenRA/OpenRA/pull/8652)]
* Added a setting to disable target lines. [[#8752](https://github.com/OpenRA/OpenRA/pull/8752)]
* Added replay support for single-player missions. [[#8783](https://github.com/OpenRA/OpenRA/pull/8783)]
* Added support for "Command & Conquer: The First Decade" discs. [[#8170](https://github.com/OpenRA/OpenRA/pull/8170)]
* Added support for ordering units to a repair depot using the repair cursor. [[#8056](https://github.com/openra/openra/pull/8056)]
* Added support for capturing screenshots. [[#7930](https://github.com/OpenRA/OpenRA/pull/7930), [#9020](https://github.com/OpenRA/OpenRA/pull/9020)]
* Added ability to hide the post-game score screen to view the map and chat. [[#8105](https://github.com/openra/openra/pull/8105), [#9032](https://github.com/OpenRA/OpenRA/pull/9032)]
* Improved behaviour of the "Jump to base" hotkey when the player has no construction yards. [[#8777](https://github.com/OpenRA/OpenRA/pull/8777)]
* Improved logging when errors occur while joining a server. [[#8629](https://github.com/openra/openra/pull/8629)]
* Improved drop-down buttons to scroll to the selected item when opened. [[#8902](https://github.com/OpenRA/OpenRA/pull/8902)]
* Improved AI behaviour. [[#8679](https://github.com/OpenRA/OpenRA/pull/8679), [#8759](https://github.com/OpenRA/OpenRA/pull/8759)]
* Improved focus behaviour of text fields. [[#8680](https://github.com/openra/openra/pull/8680), [#8888](https://github.com/openra/openra/pull/8888)]
* Improved the integration and behaviour of the in-game music. [[#8119](https://github.com/OpenRA/OpenRA/pull/8119), [#8528](https://github.com/OpenRA/OpenRA/pull/8528), [#8562](https://github.com/openra/openra/pull/8562), [#8710](https://github.com/openra/openra/pull/8710), [#8726](https://github.com/OpenRA/OpenRA/pull/8726), [#8876](https://github.com/openra/openra/pull/8876), [#9050](https://github.com/OpenRA/OpenRA/pull/9050)]
* Changed Battlefield News layout to be consistent across mods. [[#9376](https://github.com/openra/openra/pull/9376)]
* Improved the visibility of new Battlefield News entries. [[#8370](https://github.com/openra/openra/pull/8370)]
* Improved harvester unit AI. [[#8622](https://github.com/openra/openra/pull/8622)]
* Improved performance. [[#8625](https://github.com/OpenRA/OpenRA/pull/8625), [#8649](https://github.com/OpenRA/OpenRA/pull/8649), [#8672](https://github.com/openra/openra/pull/8672), [#8622]
(https://github.com/openra/openra/pull/8622), [#8624](https://github.com/OpenRA/OpenRA/pull/8624), [#8708](https://github.com/openra/openra/pull/8708), [#8770](https://github.com/OpenRA/OpenRA/pull/8770)]
* Changed range circles to be visible to allies and spectators. [[#8589](https://github.com/OpenRA/OpenRA/pull/8589)]
* Changed targeting behaviour to prevent actors chasing enemies that are no longer visible. [[#8084](https://github.com/OpenRA/OpenRA/pull/8084)]
* Changed the 'Empty' filter in the server browser to match the behaviour of the website's server browser. [[#8713](https://github.com/openra/openra/pull/8713)]
* Changed the player color validation to require more contrast against the terrain colors. [[#8380](https://github.com/openra/openra/pull/8380)]


**Red Alert**

* Fixed the GPS icon flickering when a building becomes hidden under fog. [[#8167](https://github.com/openra/openra/pull/8167)]
* Fixed a crash when disguising the spy as certain infantry types. [[#8663](https://github.com/OpenRA/OpenRA/pull/8663)]
* Fixed a crash caused by crate-drop planes on large maps. [[#8833](https://github.com/OpenRA/OpenRA/pull/8833)]
* Fixed the chronoshift-return time bar being visible to enemy players. [[#8805](https://github.com/OpenRA/OpenRA/pull/8805)]
* Fixed initial altitude of crate delivery aircraft. [[#8878](https://github.com/openra/openra/pull/8878)]
* Fixed a visual glitch with the medic/mechanic heal/repair animation. [[#8265](https://github.com/OpenRA/OpenRA/pull/8265)]
* Fixed a visual glitch with the Landing Craft closing animation. [[#8642](https://github.com/OpenRA/OpenRA/pull/8642)]
* Fixed a visual glitch in the mission "Intervention!". [[#8453](https://github.com/OpenRA/OpenRA/pull/8453)]
* Fixed the demo truck explosion not affecting the actor that killed the demo truck. [[#8550](https://github.com/openra/openra/pull/8550)]
* Fixed spys failing to disguise in certain situations. [[#8216](https://github.com/OpenRA/OpenRA/pull/8216)]
* Added three new maps: `Cold Front`, `Barracuda` and `Mad Science`. [[#8976](https://github.com/OpenRA/OpenRA/pull/8976)]
* Added new difficulties to the Allies02 and Allies05 missions. [[#8359](https://github.com/OpenRA/OpenRA/pull/8359), [#8693](https://github.com/openra/openra/pull/8693)]
* Added cloak and spy detection ability to spies. [[#8616](https://github.com/OpenRA/OpenRA/pull/8616)]
* Added weather effects to the Fort Lonestar minigame. [[#7872](https://github.com/openra/openra/pull/7872), [#8842](https://github.com/OpenRA/OpenRA/pull/8842), [#8865](https://github.com/OpenRA/OpenRA/pull/8865)]
* Added veteran unit production after infiltrating an enemy production building with a spy. [[#8210](https://github.com/OpenRA/OpenRA/pull/8210), [#9080](https://github.com/OpenRA/OpenRA/pull/9080), [#9117](https://github.com/OpenRA/OpenRA/pull/9117)]
* Added new missions Soviet02a, Soviet04a and Soviet04b, Soviet05. [[#8285](https://github.com/OpenRA/OpenRA/pull/8285), [#8484](https://github.com/OpenRA/OpenRA/pull/8484), [#8545](https://github.com/openra/openra/pull/8545), [#8615](https://github.com/OpenRA/OpenRA/pull/8615)]
* Added status message display to several missions. [[#8273](https://github.com/openra/openra/pull/8273), [#8350](https://github.com/OpenRA/OpenRA/pull/8350)]
* Added a disguise decoration for spies. [[#8478](https://github.com/OpenRA/OpenRA/pull/8478)]
* Added team support to the drop zone mini games. [[#8598](https://github.com/OpenRA/OpenRA/pull/8598)]
* Changed the screen position of the support power timer display slightly in observer mode. [[#8771](https://github.com/openra/openra/pull/8771)]
* Changed planes and helicopters to fly at a higher altitude. [[#8790](https://github.com/OpenRA/OpenRA/issues/8790)]
* Improved RA-specific AI behaviour. [[#8809](https://github.com/OpenRA/OpenRA/pull/8809), [#8759](https://github.com/OpenRA/OpenRA/pull/8759)]
* Improved visual polish of certain neutral actors. [[#8715](https://github.com/openra/openra/pull/8715)]
* Improved the "password protected" label color in the server browser. [[#8683](https://github.com/openra/openra/pull/8683)]
* Improved paradrop behaviour to allow unit selection and orders to be issued during descent. [[#8339](https://github.com/openra/openra/pull/8339)]
* Improved some tooltip descriptions. [[#8277](https://github.com/OpenRA/OpenRA/pull/8277)]
* Improved wording of the objectives in several missions. [[#8509](https://github.com/OpenRA/OpenRA/pull/8509)]
* Removed "Enemy detected" warnings. [[#8352](https://github.com/openra/openra/pull/8352), [#8524](https://github.com/openra/openra/pull/8524)]

**Tiberian Dawn**

* Fixed a potential AI crash. [[#9328](https://github.com/OpenRA/OpenRA/pull/9328)]
* Fixed glitches in the campaign missions. [[#8528](https://github.com/OpenRA/OpenRA/pull/8528)]
* Fixed visual glitches in certain civilian infantry. [[#8914](https://github.com/OpenRA/OpenRA/pull/8914)]
* Fixed visual glitches in several maps. [[#8453](https://github.com/OpenRA/OpenRA/pull/8453)]
* Fixed visual glitches in the Mobile SAM vehicle. [[#8814](https://github.com/OpenRA/OpenRA/pull/8814)]
* Fixed the victory condition in Nod05. [[#8561](https://github.com/OpenRA/OpenRA/pull/8561)]
* Added missions Nod06b and Nod06c. [[#8199](https://github.com/openra/openra/pull/8199), [#8250](https://github.com/openra/openra/pull/8250), [#8359](https://github.com/OpenRA/OpenRA/pull/8359)]
* Added team support to the drop zone and hot box mini games. [[#8598](https://github.com/OpenRA/OpenRA/pull/8598)]
* Changed the wording of the content installation dialog. [[#8585](https://github.com/openra/openra/pull/8585)]
* Changed light tank HP to 350 from 360 and damage vs heavy to 90 from 100. [[#8303](https://github.com/OpenRA/OpenRA/pull/8303)]
* Changed bike price to 500 from 600 credits. [[#8303](https://github.com/OpenRA/OpenRA/pull/8303)]
* Changed chem warrior reload delay to 65 from 70. [[#8303](https://github.com/OpenRA/OpenRA/pull/8303)]
* Changed grenade projectile speed 140 from 119. [[#8303](https://github.com/OpenRA/OpenRA/pull/8303)]
* Changed humvee and buggy damage vs. heavy to 15 from 20. [[#8303](https://github.com/OpenRA/OpenRA/pull/8303)]
* Removed the 75% percent chance of exploding artillery. [[#8303](https://github.com/OpenRA/OpenRA/pull/8303)]
* Removed the unit duplication crate. [[#8873](https://github.com/openra/openra/pull/8873)]
* Improved wording of the objectives in several missions. [[#8356](https://github.com/openra/openra/pull/8356), [#8509](https://github.com/OpenRA/OpenRA/pull/8509)]

**Dune 2000**

* Fixed visual glitches with the grenadier infantry. [[#8072](https://github.com/OpenRA/OpenRA)]
* Fixed glitches with unit selection by type and units purchased from the starport . [[#8212](https://github.com/OpenRA/OpenRA/pull/8212)]
* Fixed engineer and medic prone artwork. [[#8072](https://github.com/OpenRA/OpenRA/pull/8072)]
* Added support for carryalls transporting damaged units to the repair pad (via the repair cursor). [[#8056](https://github.com/openra/openra/pull/8056)]
* Added missions Atreides01a and Atreides01b. [[#8117](https://github.com/OpenRA/OpenRA/pull/8117), [#8290](https://github.com/OpenRA/OpenRA/pull/8290), [#8292](https://github.com/openra/openra/pull/8292), [#8157](https://github.com/OpenRA/OpenRA/pull/8157)]
* Added support for installing FMVs from the installation CD. [[#8119](https://github.com/OpenRA/OpenRA/pull/8119)]
* Improved the shrapnel debris animations. [[#8411](https://github.com/OpenRA/OpenRA/pull/8411)]
* Improved some unit voices. [[#8336](https://github.com/OpenRA/OpenRA/pull/8336)]
* Changed the content installation dialog to be consistent with the other mods. [[#8585](https://github.com/openra/openra/pull/8585)]
* Changed the screen position of the support power timer display slightly in observer mode. [[#8771](https://github.com/openra/openra/pull/8771)]
* Removed "Enemy detected" warnings. [[#8524](https://github.com/openra/openra/pull/8524)]

**Map Editor**

* Fixed maps not appearing in the map selector until the game is next restarted. [[#8519](https://github.com/openra/openra/pull/8519)]
* Added support for displaying and editing tiles outside the default map bounds. [[#8430](https://github.com/OpenRA/OpenRA/pull/8430)]
* Improved tooltips in the actor selection palette. [[#8556](https://github.com/OpenRA/OpenRA/pull/8556)]
* Removed the legacy external map editor. [[#8511](https://github.com/openra/openra/pull/8511)]

**Lua API**

* Added support for displaying permanent text messages [[#8191](https://github.com/openra/openra/pull/8191)]
* Added support for issuing demolish orders. [[#8576](https://github.com/OpenRA/OpenRA/pull/8576)]
* Added support for placing beacons. [[#8418](https://github.com/OpenRA/OpenRA/pull/8418)]
* Added support for ordering units into transports. [[#8418](https://github.com/OpenRA/OpenRA/pull/8418)]
* Added support for adjusting map lighting. [[#7872](https://github.com/openra/openra/pull/7872), [#8684](https://github.com/OpenRA/OpenRA/pull/8684), [#8865](https://github.com/OpenRA/OpenRA/pull/8865)]
* Added support for playing arbitrary sound effects. [[#7872](https://github.com/openra/openra/pull/7872)]
* Added support for infiltrating and disguising spys as other actors. [[#8416](https://github.com/OpenRA/OpenRA/pull/8416), [#8417](https://github.com/OpenRA/OpenRA/pull/8417)]
* Added support for capturing actors. [[#8614](https://github.com/OpenRA/OpenRA/pull/8614)]
* Added facing constants for the eight (inter-)cardinal directions. [[#8275](https://github.com/openra/openra/pull/8275)]
* Improved support for querying player properties. [[#8273](https://github.com/openra/openra/pull/8273)]
* Changed `WRange` to `WDist`. The `WRange` type in Lua scripts will be deprecated in a future release, so update your maps now! [[#8667](https://github.com/OpenRA/OpenRA/pull/8667), [#8691](https://github.com/openra/openra/pull/8691)]

**Engine / Modding**

* Fixed a number of code issues discovered through Coverity scans. [[#8251](https://github.com/openra/openra/pull/8251), [#8252](https://github.com/openra/openra/pull/8252), [#8612](https://github.com/OpenRA/OpenRA/pull/8612), [#8631](https://github.com/openra/openra/pull/8631), [#8645](https://github.com/openra/openra/pull/8645), [#8253](https://github.com/OpenRA/OpenRA/pull/8253), [#8254](https://github.com/OpenRA/OpenRA/pull/8254), [#8255](https://github.com/OpenRA/OpenRA/pull/8255), [#8256](https://github.com/OpenRA/OpenRA/pull/8256), [#8257](https://github.com/OpenRA/OpenRA/pull/8257), [#8259](https://github.com/OpenRA/OpenRA/pull/8259), [#8315](https://github.com/openra/openra/pull/8315), [#8318](https://github.com/openra/openra/pull/8318), [#8319](https://github.com/openra/openra/pull/8319), [#8320](https://github.com/openra/openra/pull/8320), [#8322](https://github.com/openra/openra/pull/8322), [#8327](https://github.com/openra/openra/pull/8327), [#8328](https://github.com/openra/openra/pull/8328), [#8329](https://github.com/openra/openra/pull/8329), [#8391](https://github.com/OpenRA/OpenRA/pull/8391), [#8393](https://github.com/OpenRA/OpenRA/pull/8393), [#8394](https://github.com/OpenRA/OpenRA/pull/8394), [#8420](https://github.com/OpenRA/OpenRA/pull/8420), [#8423](https://github.com/OpenRA/OpenRA/pull/8423), [#8457](https://github.com/OpenRA/OpenRA/pull/8457), [#8470](https://github.com/OpenRA/OpenRA/pull/8470), [#8325](https://github.com/openra/openra/pull/8325), [#8422](https://github.com/openra/openra/pull/8422), [#8425](https://github.com/openra/openra/pull/8425)]
* Fixed a desync involving `WithCargo`. [[#9172](https://github.com/OpenRA/OpenRA/pull/9172)]
* Fixed a number of issues with `HideMapCrateAction` and `RevealMapCrateAction`. [[#9075](https://github.com/OpenRA/OpenRA/pull/9075)]
* Fixed maps being unable to lock players' teams. [[#8653](https://github.com/OpenRA/OpenRA/pull/8653)]
* Fixed map preview and radar rendering for maps with isometric tiles. [[#8846](https://github.com/openra/openra/pull/8846), [#8825](https://github.com/openra/openra/pull/8825), [#9126](https://github.com/OpenRA/OpenRA/pull/9126)]
* Fixed building placement preview on maps with sloped terrain. [[#8860](https://github.com/OpenRA/OpenRA/pull/8860)]
* Fixed actors not properly cleaning up their state upon destruction under certain circumstances. [[#8226](https://github.com/openra/openra/pull/8226), [#8536](https://github.com/OpenRA/OpenRA/pull/8536), [#8529](https://github.com/OpenRA/OpenRA/pull/8529)]
* Fixed errors in the screen bounds calculation. [[#8518](https://github.com/openra/openra/pull/8518)]
* Fixed upgrades not being applied when the trait order is not right. [[#8586](https://github.com/OpenRA/OpenRA/pull/8586)]
* Added support for custom sound and delay values in `PlaceBuilding`. [[#8688](https://github.com/OpenRA/OpenRA/pull/8688)]
* Added a new `VisibilityType` field to `HiddenUnderFog`, `HiddenUnderShroud` and `RevealsShroud` traits. [[#8527](https://github.com/OpenRA/OpenRA/pull/8527)]
* Added the ability for localized `AmbientSound` effects. [[#7872](https://github.com/openra/openra/pull/7872)]
* Added support for multiple `WithDeathAnimation` traits on a single actor. [[#8742](https://github.com/OpenRA/OpenRA/pull/8742)]
* Added support for multiple damage states to `WithSpriteBody` and `WithHarvestAnimation`. [[#8725](https://github.com/OpenRA/OpenRA/pull/8725)]
* Added support for an initial animation to play in `WithIdleOverlay`. [[#8774](https://github.com/OpenRA/OpenRA/pull/8774)]
* Added support for terrain heightmaps to the shroud and map borders. [[#8781](https://github.com/openra/openra/pull/8781), [#8813](https://github.com/openra/openra/pull/8813), [#8824](https://github.com/openra/openra/pull/8824), [#8847](https://github.com/OpenRA/OpenRA/pull/8847), [#8880](https://github.com/openra/openra/pull/8880)]
* Added support for alternative explosion weapons to the `Explodes` trait. [[#8765](https://github.com/openra/openra/pull/8765)]
* Added support for specifying the package/folder in the virtual file system for faction-specific voices and icons [[#8799](https://github.com/OpenRA/OpenRA/pull/8799)]
* Added support for multiple sequences on `WithBuildingExplosion`. [[#8911](https://github.com/OpenRA/OpenRA/pull/8911)]
* Added support for helicopter takeoff and landing sounds. [[#8784](https://github.com/OpenRA/OpenRA/pull/8784)]
* Added support for custom build icon palettes. [[#8464](https://github.com/OpenRA/OpenRA/pull/8464)]
* Added support for damage stages to `WithSpriteBody` and `WithTurret` traits. [[#8508](https://github.com/OpenRA/OpenRA/pull/8508)]
* Added support for custom cursors to `IonCannonPower` and `NukePower` traits. [[#8070](https://github.com/openra/openra/pull/8070)]
* Added support for custom `Sequence` and `ShadowPalette` to `Bullet` projectiles. [[#8732](https://github.com/OpenRA/OpenRA/pull/8732)]
* Added support for defining trait properties that must be defined in the yaml rules. [[#8703](https://github.com/OpenRA/OpenRA/pull/8703)]
* Added support for customizing the `DropDownButtonWidget` separator line. [[#8472](https://github.com/OpenRA/OpenRA/pull/8472)]
* Added support for custom server browser status colors. Mods with custom UI will need to be updated as there are no default colours. [[#8683](https://github.com/openra/openra/pull/8683)]
* Added support for custom selection classes for grouping different actors when selecting by type. [[#8212](https://github.com/OpenRA/OpenRA/pull/8212)]
* Added support for custom projectile sequences. [[#8685](https://github.com/OpenRA/OpenRA/pull/8685)]
* Added upgrade support to several more traits. [[#8090](https://github.com/OpenRA/OpenRA/pull/8090), [#8662](https://github.com/OpenRA/OpenRA/pull/8662)]
* Added `VeteranProductionIconOverlay` and `ProducibleWithLevel` to support the infiltration-veterancy feature. [[#8210](https://github.com/OpenRA/OpenRA/pull/8210), [#8712](https://github.com/OpenRA/OpenRA/pull/8712), [#8714](https://github.com/OpenRA/OpenRA/pull/8714)]
* Added a `WithRankDecoration` trait for fine-grained veterancy chevron rendering. [[#8300](https://github.com/OpenRA/OpenRA/pull/8300)]
* Added server-message logging to the dedicated-server. [[#7851](https://github.com/OpenRA/OpenRA/pull/7851)]
* Changed timed upgrades to accumulate instead of refreshing if they are granted from different sources. [[#8658](https://github.com/openra/openra/pull/8658)]
* Changed the news button in the main menu to be optional for mods. [[#8259](https://github.com/OpenRA/OpenRA/pull/8259)]
* Improved support for flying actors in the `Transforms` trait. [[#8953](https://github.com/OpenRA/OpenRA/pull/8953)]
* Improved the performance and behavior of shroud rendering. [[#8337](https://github.com/openra/openra/pull/8337), [#8432](https://github.com/openra/openra/pull/8432), [#8474](https://github.com/OpenRA/OpenRA/pull/8474), [#8477](https://github.com/openra/openra/pull/8477), [#8479](https://github.com/OpenRA/OpenRA/pull/8479), [#9071](https://github.com/OpenRA/OpenRA/pull/9071)]
* Improved caching to reduce unnecessary memory allocations. [[#8729](https://github.com/OpenRA/OpenRA/pull/8729)]
* Improved management of file handles to prevent potential crashes. [[#8762](https://github.com/OpenRA/OpenRA/pull/8762)]
* Improved selection logic and selection decorations configurability. [[#8388](https://github.com/OpenRA/OpenRA/pull/8388)]
* Removed the `InitialActivities` property on the `FreeActor` and `Buildable` traits. [[#8674](https://github.com/openra/openra/pull/8674)]
* Removed the hard-coded default Upgrades from `GainsExperience`. Set them manually or run the rule upgrade utiltiy. [[#8698](https://github.com/OpenRA/OpenRA/pull/8698)]
* Removed many of the `Render*` traits in favor of `RenderSprites` and appropriate `With*` traits. [[#8171](https://github.com/OpenRA/OpenRA/pull/8171/), [#8553](https://github.com/OpenRA/OpenRA/pull/8553), [#8725](https://github.com/OpenRA/OpenRA/pull/8725), [#8728](https://github.com/OpenRA/OpenRA/pull/8728)]
* Removed `GainsStatUpgrades`, `InvulnerabilityUpgrade` and `Invulnerable` traits. Use the provided multiplier modifier traits instead. [[#8572](https://github.com/OpenRA/OpenRA/pull/8572), [#8737](https://github.com/OpenRA/OpenRA/pull/8737), [#8756](https://github.com/OpenRA/OpenRA/pull/8756)]
* Changed the name of yaml fields containing `Race` and `Country` to `Faction. [[#8659](https://github.com/openra/openra/pull/8659), [#8661](https://github.com/openra/openra/pull/8661), [#8718](https://github.com/OpenRA/OpenRA/pull/8718), [#8721](https://github.com/openra/openra/pull/8721), [#8851](https://github.com/openra/openra/pull/8851), [#8975](https://github.com/OpenRA/OpenRA/pull/8975)]
* Changed the combat code to allow all warhead types to be defined in mod code. [[#8635](https://github.com/OpenRA/OpenRA/pull/8635)]


**Packaging & Utility**

* Fixed `make dependencies` not working correctly on BSD operating systems. [[#8408](https://github.com/openra/openra/pull/8408)]
* Fixed errors in the Windows make.ps1 when OpenRA.Utility.exe is missing. [[#8415](https://github.com/OpenRA/OpenRA/pull/8415)]
* Fixed `make clean` under windows removing the `*.exe.config` files. [[#8475](https://github.com/openra/openra/pull/8475)]
* Added support for importing ships in the classic RA map importer. [[#8426](https://github.com/OpenRA/OpenRA/pull/8426)]
* Added several new lint checks to improve validation of maps and mods. [[#7709](https://github.com/openra/openra/pull/7709), [#8154](https://github.com/openra/openra/pull/8154), [#8286](https://github.com/OpenRA/OpenRA/pull/8286), [#8308](https://github.com/openra/openra/pull/8308), [#8309](https://github.com/OpenRA/OpenRA/pull/8309), [#8321](https://github.com/openra/openra/pull/8321), [#8412](https://github.com/openra/openra/pull/8412), [#8527](https://github.com/OpenRA/OpenRA/pull/8309)]
* Added runtime debug information to linux builds. [[#8460](https://github.com/OpenRA/OpenRA/pull/8460)]
* Added support for compiling executables with debug information disabled. [[#8282](https://github.com/openra/openra/pull/8282)]
* Added a UNIX man page. [[#8247](https://github.com/OpenRA/OpenRA/pull/8247)]
* Improved scripts and Makefile to be more POSIX compliant and compatible with non-Linux UNIX systems in general. [[#8405](https://github.com/openra/openra/pull/8405), [#8424](https://github.com/OpenRA/OpenRA/pull/8424), [#8428](https://github.com/openra/openra/pull/8428), [#8431](https://github.com/openra/openra/pull/8431)]
* Improved default parameter values in the dedicated server launch script. [[#8413](https://github.com/OpenRA/OpenRA/pull/8413)]
* Improved readability of the utility command list. [[#8637](https://github.com/openra/openra/pull/8637)]
* Changed SDL2-CS and Freetype libraries to the latest upstream version. [[#8690](https://github.com/OpenRA/OpenRA/pull/8690), [#8983](https://github.com/OpenRA/OpenRA/pull/8983)]

20150614
----------------

**General Improvements**

* Fixed assigning hotkeys to special keys such as those found only on international keyboards. [[#7840](https://github.com/openra/openra/pull/7840)]
* Fixed graphical glitches with factory doors. [[#7862](https://github.com/OpenRA/OpenRA/pull/7862)]
* Fixed UI mouse over effects (tooltips, hover) not updating during scrolling. [[#8055](https://github.com/OpenRA/OpenRA/pull/8055), [#8099](https://github.com/openra/openra/pull/8099)]
* Fixed hardware cursors sometimes not working on Windows. [[#8001](https://github.com/openra/openra/pul/8001)]
* Fixed rarely occurring graphical glitches in the main menu. [[#8103](https://github.com/OpenRA/OpenRA/pull/8103)]
* Fixed seldom OpenGL errors crashing the game on startup. [[#8103](https://github.com/OpenRA/OpenRA/pull/8103)]
* Fixed selection voices being played twice when using the numerical hotkeys. [[#8204](https://github.com/OpenRA/OpenRA/pull/8204)]
* Fixed a regression where speed modifiers (used in `TakeCover` or `ScaredyCat` traits) were not being applied. [[#8304](https://github.com/OpenRA/OpenRA/pull/8304)]
* Fixed a bug that caused construction yards to remain locked when a building was placed during their deploy animation. [[#8402](https://github.com/OpenRA/OpenRA/pull/8402)]
* Added configurable hotkeys for support powers. [[#7829](https://github.com/OpenRA/OpenRA/pull/7829)]
* Added a dev command called `terrainoverlay` that toggles the terrain geometry visualization. [[#8054](https://github.com/openra/openra/pull/8054)]
* Added a "quick placement" feature that selects a completed building for placement when you select a production tab. [[#8021](https://github.com/OpenRA/OpenRA/pull/8021)]
* Added separate tabs for official and custom maps in the map browser. [[#8207](https://github.com/OpenRA/OpenRA/pull/8207), [#8231](https://github.com/OpenRA/OpenRA/pull/8231)]
* Added the option to delete custom maps from the map browser. [[#8207](https://github.com/OpenRA/OpenRA/pull/8207), [#8235](https://github.com/OpenRA/OpenRA/pull/8235)]
* Added the ability to open the map browser even if you are not hosting. [[#8207](https://github.com/OpenRA/OpenRA/pull/8207)]
* Improved "team health bar color" behaviour. [[#7538](https://github.com/OpenRA/OpenRA/pull/7538)]
* Improved the load time of the replay browser. [[#7917](https://github.com/openra/openra/pull/7917), [#8102](https://github.com/OpenRA/OpenRA/pull/8102)]
* Improved performance in general. [[#7847](https://github.com/OpenRA/OpenRA/pull/7847), [#8028](https://github.com/OpenRA/OpenRA/pull/8028), [#8091](https://github.com/OpenRA/OpenRA/pull/8091), [#8193](https://github.com/OpenRA/OpenRA/pull/8193)]
* Changed the `disableshroud` debug option to also enable the minimap display. [[#7908](https://github.com/openra/openra/pull/7908)]
* Changed the radar to use per-tile colours instead of terrain-type colours. [[#8025](https://github.com/openra/openra/pull/8025)]

**Red Alert**

* Fixed units in the "Survival" missions continuing to carry out scripted orders after being hijacked by the player. [[#8014](https://github.com/openra/openra/pull/8014)]
* Fixed cloaked units being revealed by attack lines when a spy satellite was available. [[#8097](https://github.com/openra/openra/pull/8097)]
* Fixed the tooltip for flares. [[#8215](https://github.com/OpenRA/OpenRA/pull/8215)]
* Fixed parachuted bombs in Fort Lonestar and Survival 02 crashing the game. [[#8220](https://github.com/OpenRA/OpenRA/pull/8220)]
* Fixed tesla zaps being visible under fog [[#8295](https://github.com/OpenRA/OpenRA/pull/8295)]
* Fixed a potential crash when attacking AI harvesters in mission Allies-05a with units that are getting killed quickly in the process. [[#8349](https://github.com/OpenRA/OpenRA/pull/8349)]
* Fixed FCOM not being needed to be destroyed to win Allies-05a. [[#8359](https://github.com/openra/openra/pull/8359)]
* Improved the AI paratrooper logic to avoid deploying troops within range of naval units. [[#8222](https://github.com/OpenRA/OpenRA/pull/8222)]
* Added "Enemy detected" notification. [[#7849](https://github.com/OpenRA/OpenRA/pull/7849)]
* Added a low power overlay to fake structures [[#8144](https://github.com/OpenRA/OpenRA/pull/8144)]
* Removed the spy's ability to disguise as Attack Dog or Giant Ant. [[#8158](https://github.com/OpenRA/OpenRA/pull/8158)]
* Removed Hijackers from the Monster Tank Madness mission. [[#8243](https://github.com/openra/openra/pull/8243)]

**Tiberian Dawn**

* Fixed flying sequences of the Orca unit to use the correct, forward-swept art. [[#7978](https://github.com/openra/openra/pull/7978)]
* Fixed errors in the maps Rogue States, Necessary Illusions and Break of Day. [[#8106](https://github.com/OpenRA/OpenRA/pull/8106)]
* Fixed rank and level-up SHPs. [[#8106](https://github.com/OpenRA/OpenRA/pull/8106)]
* Fixed issues with capturing production buildings in missions. [[#8243](https://github.com/openra/openra/pull/8243)]
* Fixed fuzzy edges on the GDI05a preview map. [[#8288](https://github.com/OpenRA/OpenRA/pull/8288)]
* Added missions GDI05b, Nod04a, Nod04b, Nod05, Nod06a and Funpark01. [[#7463](https://github.com/OpenRA/OpenRA/pull/7463), [#7534](https://github.com/OpenRA/OpenRA/pull/7534), [#8048](https://github.com/openra/openra/pull/8048), [#8087](https://github.com/OpenRA/OpenRA/pull/8087), [#8123](https://github.com/openra/openra/pull/8123), [#8085](https://github.com/OpenRA/OpenRA/pull/8085), [#8271](https://github.com/OpenRA/OpenRA/pull/8271), [#8302](https://github.com/OpenRA/OpenRA/pull/8302)]
* Added faction description tooltips to the lobby. [[#8150](https://github.com/openra/openra/pull/8150)]
* Added two more phrases to the Commando voice set. [[#8106](https://github.com/OpenRA/OpenRA/pull/8106)]

**Dune 2000**

* Fixed the spice refinery being rendered twice. [[#7862](https://github.com/OpenRA/OpenRA/pull/7862)]
* Fixed the missing Deathhand Missile explosion effect. [[#8240](https://github.com/openra/openra/pull/8240)]
* Fixed a crash when deviators attack harvesters being picked up by carryalls. [[#8268](https://github.com/OpenRA/OpenRA/pull/8268)]
* Fixed prerequisites of the Stealth Raider to include the Hi-tech Factory. [[#8293](https://github.com/openra/openra/pull/8293)]
* Fixed translucent tooltip backgrounds. [[#8482](https://github.com/openra/openra/pull/8482)]
* Added the sandworm attack sound. [[#8013](https://github.com/openra/openra/pull/8013)]
* Added a missing tile to the tileset. [[#8095](https://github.com/openra/openra/pull/8095)]
* Added a `WithDecorationCarryable` trait and the "pickup" indicator shown on actors that are waiting for a carryall. [[#8061](https://github.com/OpenRA/OpenRA/pull/8061)]
* Added faction description tooltips to the lobby. [[#8104](https://github.com/OpenRA/OpenRA/pull/8104)]
* Added "Enemy units detected" notification. [[#7849](https://github.com/OpenRA/OpenRA/pull/7849)]
* Added building upgrades and fixed the tech tree. [[#8114](https://github.com/OpenRA/OpenRA/pull/8114)]
* Improved the harvester sand out animation. [[#7979](https://github.com/OpenRA/OpenRA/pull/7979), [#8176](https://github.com/openra/openra/pull/8176)]

**Engine / Modding**

* Fixed YAML rule inheritance and merging problems especially with trait removals. [[#8000](https://github.com/OpenRA/OpenRA/pull/8000)]
* Fixed voxel rendering traits being unavailable to modders. [[#8164](https://github.com/OpenRA/OpenRA/pull/8164)]
* Fixed idle overlay animations ticking before the make animation completes. [[#8109](https://github.com/OpenRA/OpenRA/pull/8109)]
* Fixed crashes related to incorrect cross-thread OpenGL calls. [[#8200](https://github.com/OpenRA/OpenRA/pull/8200)]
* Added support for optional terrain restriction when unloading cargo. [[#7898](https://github.com/OpenRA/OpenRA/pull/7898)]
* Added support for adjusting the global lighting via map or mod rules. [[#7863](https://github.com/OpenRA/OpenRA/pull/7863)]
* Added support for configuring more render sequence types. [[#7887](https://github.com/OpenRA/OpenRA/pull/7887)]
* Added support for configuring deploy cursor types. [[#7865](https://github.com/OpenRA/OpenRA/pull/7865)]
* Added support for configuring parabomb and laser sequence types. [[#7909](https://github.com/OpenRA/OpenRA/pull/7909)]
* Added support for configuring powerdown and repair indicator palettes. [[#7957](https://github.com/OpenRA/OpenRA/pull/7957)]
* Added additional logging when shader compilation fails. [[#7857](https://github.com/OpenRA/OpenRA/pull/7857)]
* Added `DeployToUpgrade` trait. [[#7865](https://github.com/OpenRA/OpenRA/pull/7865)]
* Added `LeavesTrails` trait. [[#7974](https://github.com/OpenRA/OpenRA/pull/7974)]
* Added `Multiplicative` and `DoubleMultiplicative` blend modes (TS/RA2 "AlphaImage"). [[#7853](https://github.com/OpenRA/OpenRA/pull/7853)]
* Added support for configuring infantry ejection from demolished actors. [[#7726](https://github.com/OpenRA/OpenRA/pull/7726)]
* Added support for per-cell colours in traits implementing `IRadarSignature`. [[#7983](https://github.com/openra/openra/pull/7983)]
* Added support for multiple logic objects on widgets. [[#8034](https://github.com/openra/openra/pull/8034)]
* Added upgrade rules support for map PlayerReferences. [[#7875](https://github.com/OpenRA/OpenRA/pull/7875)]
* Added a setting to prevent resource growth on slopes [[#8038](https://github.com/OpenRA/OpenRA/pull/8038)]
* Added an exit delay to prevent produced vehicles showing through closed doors. [[#8043](https://github.com/OpenRA/OpenRA/pull/8043)]
* Added support for permanent `SpawnActorPower`. [[#8068](https://github.com/OpenRA/OpenRA/pull/8068/)]
* Added support for looping ambient sounds. [[#7871](https://github.com/openra/openra/pull/7871)]
* Added support for reading depth data from TS .tmp files. [[#7968](https://github.com/openra/openra/pull/7968)]
* Added a `WithDecoration` trait for custom actor decorations. [[#8061](https://github.com/OpenRA/OpenRA/pull/8061)]
* Added `Voiced` trait and separated it from `Selectable`. [[#8012](https://github.com/OpenRA/OpenRA/pull/8012)]
* Added `DeathTypes` to `WithDeathAnimation`. [[#8066](https://github.com/OpenRA/OpenRA/pull/8066)]
* Improved `ActorPreview`s to better match the actual in-game appearance of actors. [[#7937](https://github.com/openra/openra/pull/8037)]
* Changed map `Health` initializer to use an integer percentage instead of a floating point multiplier. [[#7475](https://github.com/OpenRA/OpenRA/pull/7475)]
* Changed `ProvidesCustomPrerequisite` trait to `ProvidesPrerequisite`. [[#7805](https://github.com/OpenRA/OpenRA/pull/7805)]
* Changed palette loading so that all palettes will have to be defined on the World actor. Third-party mods will need to take care to move `PlayerColorPalette` and `PlayerHighlightPalette` from `Player` to `World` in their YAML rules. There is no automatic upgrade rule. [[#8125](https://github.com/openra/openra/pull/8125)]
* Replaced hard-coded `Translucency25/50/75` and `SoftAdditive` GL BlendModes with the ability to create palettes with pre-multiplied alpha applied to a base palette. [[#8176](https://github.com/openra/openra/pull/8176), [#8240](https://github.com/openra/openra/pull/8240), [#8248](https://github.com/openra/openra/pull/8248), [#8289](https://github.com/OpenRA/OpenRA/pull/8289)]
* Removed `RenderBuildingWarFactory` trait in favor of the new `WithProductionDoorOverlay` trait. [[#7862](https://github.com/OpenRA/OpenRA/pull/7862), [#8045](https://github.com/openra/openra/pull/8045)]
* Removed `PreventProne` from `DamageWarhead`. Define `DamageTypes` instead and tie them together with `DamageTriggers` and `DamageModifiers` on the `TakeCover` trait. [[#8011](https://github.com/OpenRA/OpenRA/pull/8011)]
* Removed `RenderSprites` animation keys. [[#7890](https://github.com/OpenRA/OpenRA/pull/7980)]
* Removed deprecated `Buildable.Owner` field. Faction-specific build prerequisites should be used instead. [[#8004](https://github.com/OpenRA/OpenRA/pull/8004)]
* Removed magic ActorReference and SmudgeReference handling. [[#8017](https://github.com/OpenRA/OpenRA/pull/8017)]
* Removed `RenderFlare` and `WithFire` traits to use the generic `WithSpriteBody`. [[#8044](https://github.com/OpenRA/OpenRA/pull/8044)]
* Removed automatic prerequisite granted by the `Building` trait.  Use `ProvidesPrerequisite` instead. [[#7805](https://github.com/OpenRA/OpenRA/pull/7805)]
* Removed `ChargeAudio` from `RenderBuildingCharge` and added it to the `AttackCharge` trait. [[#7982](https://github.com/OpenRA/OpenRA/pull/7982)]
* Removed `DeathType` from `DamageWarhead` and replaced it with `DamageTypes`. [[#8066](https://github.com/OpenRA/OpenRA/pull/8066)]

**External and In-game Map Editor**

* Fixed infantry missing from the actor palette. [[#8046](https://github.com/OpenRA/OpenRA/pull/8046)]
* Fixed being able to place actors on terrains for which they were not designed. [[#8130](https://github.com/openra/openra/pull/8130)]
* Added an in-game map editor. Click `Extras` - `Map Editor` on the main menu. [[#8065](https://github.com/openra/openra/pull/8065)]

**Utility and Packaging**

* Fixed the documentation not showing all traits. [[#8078](https://github.com/OpenRA/OpenRA/pull/8078)]
* Fixed a SystemNotSupportedException caused by third-party mod DLLs on .NET version 4.0 and above. [[#8198](https://github.com/OpenRA/OpenRA/pull/8198), [#8232](https://github.com/OpenRA/OpenRA/pull/8232)]
* Added an [*Appstream*](http://www.freedesktop.org/software/appstream/docs/index.html) metadata file to Linux packages. [[#7938](https://github.com/openra/openra/pull/7938)]
* Added file associations for `.orarep` replay files and handling of `openra://` URLs for connecting directly to game servers to packages on all supported operating systems. [[#7933](https://github.com/OpenRA/OpenRA/pull/7933), [#7934](https://github.com/OpenRA/OpenRA/pull/7934), [#8208](https://github.com/OpenRA/OpenRA/pull/8208)]
* Improved dependency fetching, build and packaging scripts. [[#7907](https://github.com/OpenRA/OpenRA/pull/7907), [#7953](https://github.com/OpenRA/OpenRA/pull/7953), [#8083](https://github.com/OpenRA/OpenRA/pull/8083), [#8229](https://github.com/openra/openra/pull/8229)]
* Improved OS X integration. Minimum supported OS X version is now 10.6. [[#7933](https://github.com/OpenRA/OpenRA/pull/7933), [#8037](https://github.com/openra/openra/pull/8037)]
* Removed the `configure` script. Use `make linux-native-dependencies`, `make dependencies` or just `make all` instead. [[#8082](https://github.com/OpenRA/OpenRA/pull/8082), [#8083](https://github.com/OpenRA/OpenRA/pull/8083)]

20150424
----------------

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
* Fixed `StartGameNotification` not taking race variants into account. [[#7681](https://github.com/OpenRA/OpenRA/pull/7681)]
* Fixed the diplomacy menu being displayed in mission or campaign maps. [[#7392](https://github.com/OpenRA/OpenRA/pull/7392)]
* Fixed scattering and nudging activities not cascading outwards when all paths are blocked. [[#7416](https://github.com/openra/openra/pull/7416)]
* Fixed exits of production buildings getting blocked. [[#7416](https://github.com/openra/openra/pull/7416)]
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
* Fixed background textures getting garbled when navigating through the menus in a specific way. [[#7822](https://github.com/openra/openra/pull/7822)]
* Fixed visibility being updated even if both shroud and fog are disabled. [[#7686](https://github.com/openra/openra/pull/7686)]
* Fixed revealing faction to enemies when the player chose one of the "Random" factions in the lobby. [[#7722](https://github.com/OpenRA/OpenRA/pull/7722)]
* Fixed helicopters not moving into range when their target is too close. [[#7896](https://github.com/OpenRA/OpenRA/pull/7896)]
* Fixed a bug in the game lobby where maps which lock a certain faction to a player would crash the game if that faction is unplayable. [[#7966](https://github.com/OpenRA/OpenRA/pull/7966)]
* Added player name and color configuration to the Display settings. [[#6682](https://github.com/openra/openra/pull/6682)]
* Added info about spectators, playtime and password protection to the server browser. [[#6983](https://github.com/openra/openra/pull/6983)]
* Added a lobby option for disabling the "Short Game" mode. [[#6964](https://github.com/openra/openra/pull/6964)]
* Added an info video button for selected missions. [[#7072](https://github.com/openra/openra/pull/7072), [#7196](https://github.com/openra/openra/pull/7196)]
* Added a notification in the lobby chat window when port forwarding is not working properly. [[#7152](https://github.com/openra/openra/pull/7152)]
* Added support for hardware cursors for better mouse responsiveness. [[#7175](https://github.com/openra/openra/pull/7175)]
* Added the ability to connect to games from different mods from within the server browser, which now groups servers by mod and version. [[#7187](https://github.com/openra/openra/pull/7187)]
* Added a 'levelup' debug command that increases the veterancy levels of selected units. [[#7314](https://github.com/openra/openra/pull/7314)]
* Added support for launching `.orarep` replays directly under Linux. [[#4528](https://github.com/OpenRA/OpenRA/pull/4528), [#7353](https://github.com/OpenRA/OpenRA/pull/7353)]
* Added key bindings to the Asset Browser to control playback of multi-frame .SHPs and videos. [Space] starts and pauses the playback, [Enter] stops it, and the left and right arrow keys can be used to move one frame back or forward, respectively, in .SHPs. [[#7601](https://github.com/openra/openra/pull/7601)]
* Added a building's refund value to the tooltip when sell mode is active. [[#7595](https://github.com/openra/openra/pull/7595), [#7827](https://github.com/openra/openra/pull/7827)]
* Added the kill/death ratio to the observer stats screen. [[#7529](https://github.com/OpenRA/OpenRA/pull/7529)]
* Added a "givecashall" debug command. [[#7678](https://github.com/openra/openra/pull/7678)]
* Improved harvester unloading logic to avoid harvesters blocking each other at the refinery and to avoid multiple harvesters waiting in line to unload when there is another free refinery. [[#7618](https://github.com/openra/openra/pull/7618)]
* Improved memory usage and performance in general. [[#6756](https://github.com/openra/openra/pull/6756), [#7071](https://github.com/openra/openra/pull/7071), [#7091](https://github.com/openra/openra/pull/7091), [#7093](https://github.com/openra/openra/pull/7093), [#7141](https://github.com/openra/openra/pull/7141), [#7232](https://github.com/openra/openra/pull/7232), [#7230](https://github.com/OpenRA/OpenRA/pull/7230),
[#7262](https://github.com/openra/openra/pull/7262), [#7203](https://github.com/OpenRA/OpenRA/pull/7203), [#7281](https://github.com/openra/openra/pull/7281), [#7288](https://github.com/openra/openra/pull/7288), [#7291](https://github.com/openra/openra/pull/7291), [#7334](https://github.com/openra/openra/pull/7334), [#7231](https://github.com/OpenRA/OpenRA/pull/7231), [#7424](https://github.com/openra/openra/pull/7424), [#7488](https://github.com/openra/openra/pull/7488), [#7305](https://github.com/openra/openra/pull/7305), [#7560](https://github.com/OpenRA/OpenRA/pull/7560), [#7561](https://github.com/OpenRA/OpenRA/pull/7561), [#7577](https://github.com/OpenRA/OpenRA/pull/7577), [#7671](https://github.com/openra/openra/pull/7671),  [#7723](https://github.com/OpenRA/OpenRA/pull/7723), [#7734](https://github.com/OpenRA/OpenRA/pull/7734), [#7746](https://github.com/OpenRA/OpenRA/pull/7746), [#7784](https://github.com/openra/openra/pull/7784), [#7834](https://github.com/OpenRA/OpenRA/pull/7834), [#7952](https://github.com/OpenRA/OpenRA/pull/7952)]
* Changed the key that toggles team chat back to Tab. [[#7039](https://github.com/openra/openra/pull/7039)]
* Changed exiting from the single-player lobby will now take you to the single-player menu instead of the main menu. [[#7269](https://github.com/OpenRA/OpenRA/pull/7269)]
* Changed health bars to be two pixels shorter. [[#7269](https://github.com/OpenRA/OpenRA/pull/7269)]
* Changed chat messages from allied players to be marked as such. [[#7528](https://github.com/openra/openra/pull/7528)]
* Changed the server browser to flag started games that are password-protected as such. [[#7894](https://github.com/OpenRA/OpenRA/pull/7894)]
* Replaced the implementation of the classic left-click orders with a new one that avoids the problems the older one had. [[#6949](https://github.com/openra/openra/pull/6949), [#7501](https://github.com/openra/openra/pull/7501)]
* Removed the map control percentage from the gameplay statistics because it cost too much performance for little gain. [[#7845](https://github.com/openra/openra/pull/7845)]

**Red Alert:**

* Fixed glitches when attempting to chronoshift a deployed MAD tank. [[#6945](https://github.com/openra/openra/pull/6945)]
* Fixed incompatible map errors with Fort Lonestar and the Drop Zone maps. [[#6872](https://github.com/openra/openra/pull/6872)]
* Fixed a crash when playing the mission accomplished video in the first allies mission. [[#6966](https://github.com/openra/openra/pull/6966)]
* Fixed teleported enemy units not showing up at the intended destination under certain circumstances. [[#7042](https://github.com/openra/openra/pull/7042)]
* Fixed not being able to cycle stances for helicopters (defaults to HoldFire to save ammo). [[#7185](https://github.com/openra/openra/pull/7185)]
* Fixed the demo truck explosion not affecting the actor that killed the demo truck. [[#7423](https://github.com/openra/openra/pull/7423)]
* Fixed aircraft pushing helicopters out of the way by lowering helicopters' altitude. [[#7487](https://github.com/openra/openra/pull/7487), [#7842](https://github.com/openra/openra/pull/7842)]
* Fixed a bug exposed in the Allies03a mission which causes a crash when selling a captured building. [[#7562](https://github.com/openra/openra/pull/7562)]
* Fixed pixel errors in the art for the flak truck and harvester. [[#7897](https://github.com/openra/openra/pull/7897), [#7950](https://github.com/OpenRA/OpenRA/pull/7950)]
* Added new campaign missions Soviet01, Allies03b and Allies05a. [[#6796](https://github.com/openra/openra/pull/6796), [#7360](https://github.com/openra/openra/pull/7360), [#7406](https://github.com/openra/openra/pull/7406), [#7830](https://github.com/OpenRA/OpenRA/pull/7830)]
* Added new stand-alone missions Survival 01 and 02. [[#6934](https://github.com/openra/openra/pull/6934), [#7164](https://github.com/OpenRA/OpenRA/pull/7164), [#7375](https://github.com/OpenRA/OpenRA/pull/7375)]
* Added a flag decoration for KoTH or CTF-style games. [[#6878](https://github.com/openra/openra/pull/6878)]
* Added difficulty levels to the Allies03a mission. [[#7097](https://github.com/openra/openra/pull/7097)]
* Added "Enemy units approaching" notification to Fort Lonestar. [[#7180](https://github.com/openra/openra/pull/7180)]
* Added repair voice notifications when using the repair pad. [[#7298](https://github.com/openra/openra/pull/7298)]
* Added scroll buttons to the production palette when there is not enough space to display all icons. [[#7227](https://github.com/openra/openra/pull/7227)]
* Added a new type of gem mine named `GMINE`. The previous gem mine named `RAILMINE` still exists, but no longer spawns gems. Maps that use it will no longer work as expected and will have to be updated manually. [[#6846](https://github.com/openra/openra/pull/6846)]
* Added a cloak sound to the Phase Transport. [[#7641](https://github.com/OpenRA/OpenRA/pull/7641)]
* Added a new 1v1 map: Ore Lord. [[#7623](https://github.com/OpenRA/OpenRA/pull/7623)]
* Added minimum weapon ranges for helicopters. [[#7896](https://github.com/OpenRA/OpenRA/pull/7896)]
* Added a lighthouse and a windmill as civilian map decoration. [[#7923](https://github.com/OpenRA/OpenRA/pull/7923), [#7924](https://github.com/OpenRA/OpenRA/pull/7924)]
* Added country sub-factions. [[#7096](https://github.com/openra/openra/pull/7096), [#7367](https://github.com/openra/openra/pull/7367), [#7881](https://github.com/OpenRA/OpenRA/pull/7881), [#7936](https://github.com/OpenRA/OpenRA/pull/7936)]
 * Allies have been removed as a selectable faction
    * England (Espionage) can build phase transports and British spies.
    * France (Deception) can build mobile gap generators and fake structures.
    * Germany (Technology) can build chrono tanks and the advanced chronosphere.
 * Soviets have been removed as a selectable faction
    * Russia (Tesla) has access to the Tesla Tank and Shock Trooper.
    * Ukraine (Demolitions) can call in parabombs and build demo trucks.
* Changed Tesla Coil and Missile Silo power requirements. [[#7881](https://github.com/OpenRA/OpenRA/pull/7881), [#7903](https://github.com/OpenRA/OpenRA/pull/7903)]
* Changed Shock Trooper's weapon and vision ranges. [[#7794](https://github.com/OpenRA/OpenRA/pull/7794)]
* Changed the sniper unit to be unbuildable in skirmish/multiplayer games. [[#7794](https://github.com/OpenRA/OpenRA/pull/7794)]
* Changed pillboxes to be more effective against unarmored targets. [[#7794](https://github.com/OpenRA/OpenRA/pull/7794)]
* Changed the chat beep sound. [[#7385](https://github.com/OpenRA/OpenRA/pull/7385)]
* Changed the spy plane to be non-targetable by AA weaponry. [[#7404](https://github.com/OpenRA/OpenRA/pull/7404)]
* Changed the unit composition for the AIs to include more advanced units. [[#6884](https://github.com/openra/openra/pull/6884)]
* Changed the icon for the `Debug` button to distinguish it from the `Options` button. [[#7554](https://github.com/openra/openra/pull/7554)]
* Changed the ore silo to be buildable from the Defense/Support queue. [[#7921](https://github.com/openra/openra/pull/7921)]
* Updated mission Monster Tank Madness. [[#7329](https://github.com/openra/openra/pull/7329)]
* Replaced the build palette icon for the flak truck with art from the public domain. [[#7679](https://github.com/openra/openra/pull/7679)]
* Replaced the mod logo with a higher-quality image. [[#7864](https://github.com/OpenRA/OpenRA/pull/7864)]
* Removed bots on Hopes Anchor since they don't understand KotH rules and have pathfinding problems on this map. [[#7114](https://github.com/openra/openra/pull/7114)]

**Tiberian Dawn:**

* Fixed incompatible map errors with the Drop Zone maps. [[#6872](https://github.com/openra/openra/pull/6872)]
* Fixed beacon posters desaturation when opening the menu. [[#7480](https://github.com/openra/openra/pull/7480)]
* Fixed mapping errors on the map "Break of Day". [[#7413](https://github.com/openra/openra/pull/7413)]
* Fixed guard towers shooting an extra shot when killed. [[#7483](https://github.com/OpenRA/OpenRA/pull/7483)]
* Added missions GDI03, GDI05a, Nod02a and Nod02b. [[#6795](https://github.com/openra/openra/pull/6795), [#7415](https://github.com/OpenRA/OpenRA/pull/7415), [#7393](https://github.com/openra/openra/pull/7393), [#7437](https://github.com/openra/openra/pull/7437), [#7839](https://github.com/OpenRA/OpenRA/pull/7839)]
* Added categories to the tilesets in the map editor. [[#7043](https://github.com/openra/openra/pull/7043)]
* Added some polish to mission gdi01. [[#7052](https://github.com/openra/openra/pull/7052)]
* Added buildable, faction-specific construction yards when debug options are enabled. [[#7477](https://github.com/openra/openra/pull/7477)]
* Added minimum weapon ranges for Orcas and Apaches. [[#7896](https://github.com/OpenRA/OpenRA/pull/7896)]
* Removed map Year 501. [[#6843](https://github.com/openra/openra/pull/6843)]

**Dune 2000:**

* Fixed prerequisites for Stealth Raider. [[#6892](https://github.com/openra/openra/pull/6892)]
* Fixed infantry showing a muzzle flash when ordered to stop shooting. [[#7090](https://github.com/openra/openra/pull/7090)]
* Fixed offset for fire animation on husks. [[#7284](https://github.com/OpenRA/OpenRA/pull/7284)]
* Fixed a passable cliff tile [[#7333](https://github.com/OpenRA/OpenRA/pull/7333)]
* Fixed some minor tileset issues. [[#7259](https://github.com/openra/openra/pull/7259)], [[#7714](https://github.com/openra/openra/pull/7714)]
* Fixed smoke trails and Deviator explosions to use the correct art. [[#7703](https://github.com/openra/openra/pull/7703)]
* Fixed prerequisites for the starport variants of the Trike and Carryall. [[#7770](https://github.com/openra/openra/pull/7770)]
* Fixed airstrike squad size. [[#7796](https://github.com/openra/openra/pull/7796)]
* Fixed spice blooms being drawn above harvesters under certain circumstances. [[#7992](https://github.com/openra/openra/pull/7992)]
* Added more crate power-ups. [[#6856](https://github.com/openra/openra/pull/6856)]
* Added the Carryall unit. [[#6780](https://github.com/openra/openra/pull/6780), [#7033](https://github.com/openra/openra/pull/7033), [#7167](https://github.com/openra/openra/pull/7167), [#7388](https://github.com/openra/openra/pull/7388), [#7421](https://github.com/openra/openra/pull/7421), [#7948](https://github.com/OpenRA/OpenRA/pull/7948)]
* Added the Sandworm. [[#6821](https://github.com/openra/openra/pull/6821), [#7126](https://github.com/openra/openra/pull/7126), [#7177](https://github.com/openra/openra/pull/7177), [#7220](https://github.com/openra/openra/pull/7220), [#7278](https://github.com/openra/openra/pull/7278), [#7170](https://github.com/openra/openra/pull/7170), [#7524](https://github.com/openra/openra/pull/7524)]
* Added more rifle infantry to the starting units. [[#7146](https://github.com/openra/openra/pull/7146)]
* Added new maps: Kanly, Eyes of the Desert and Battle for Dune. [[#7220](https://github.com/openra/openra/pull/7220), [#7656](https://github.com/OpenRA/OpenRA/pull/7656)]
* Added repair voice notifications when using the repair pad. [[#7298](https://github.com/openra/openra/pull/7298)]
* Added guarding voice notification. [[#7257](https://github.com/openra/openra/pull/7257)]
* Added "harvester insurance", meaning that a player receives a new harvester for free if their last one was eaten by a worm. [[#7664](https://github.com/openra/openra/pull/7664)]
* Improved weapon/muzzle offsets on several units. [[#7771](https://github.com/openra/openra/pull/7771)]
* Improved explosion effects on several units. [[#7811](https://github.com/OpenRA/OpenRA/pull/7811)]
* Improved layout of the score screen. [[#7990](https://github.com/OpenRA/OpenRA/pull/7990)]
* Changed the Deviator unit to only change its target's allegiance temporarily. [[#6679](https://github.com/openra/openra/pull/6679)]
* Changed infantry to only take 80% damage on rough terrain. [[#7331](https://github.com/openra/openra/pull/7331)]
* Changed the build palette design. [[#7085](https://github.com/openra/openra/pull/7085), [#7384](https://github.com/OpenRA/OpenRA/pull/7384), [#7456](https://github.com/OpenRA/OpenRA/pull/7456), [#7541](https://github.com/OpenRA/OpenRA/pull/7541), [7693](https://github.com/OpenRA/OpenRA/pull/7693)]
* Changed the description in the mod chooser. [[#7540](https://github.com/OpenRA/OpenRA/pull/7540)]
* Changed harvesters spawned with refineries to be delivered by Carryalls instead. [[#7664](https://github.com/openra/openra/pull/7664)]
* Removed map Brimstone. [[#6843](https://github.com/openra/openra/pull/6843)]
* Removed factory dependency from starport orders. [[#7296](https://github.com/OpenRA/OpenRA/pull/7296)]
* Removed the healing ability from the barracks. [[#7336](https://github.com/OpenRA/OpenRA/pull/7336)]
* Removed duplication from actor definitions. [[#7477](https://github.com/openra/openra/pull/7477)]

**Engine / Modding:**

* Fixed incorrect ordering of trait dependency resolution. [[#6710](https://github.com/openra/openra/pull/6710)]
* Fixed hard-coded move cursor definitions for mobile actors. [[#7079](https://github.com/openra/openra/pull/7079)]
* Fixed one failed primary objective being not enough to fail the mission properly. [[#7081](https://github.com/openra/openra/pull/7081)]
* Fixed the `Parachutable` trait to work properly for vehicle drops. [[#7102](https://github.com/openra/openra/pull/7102)]
* Fixed the game dropping developers in single-player games when halting the executable on purpose. [[#7066](https://github.com/openra/openra/pull/7066)]
* Fixed bad behavior when using AnyUnitsAt in a frame end task [[#6905](https://github.com/openra/openra/pull/6905)]
* Fixed sprite fonts leaking through mod switches. [[#7362](https://github.com/OpenRA/OpenRA/pull/7362)]
* Fixed a bug/exploit that allowed the player credits to overflow to a negative number. [[#7374](https://github.com/openra/openra/pull/7374)]
* Fixed wrong usage of the `Stream.Read` method. [[#7531](https://github.com/openra/openra/pull/7531)]
* Fixed first animation frame of sprites being omitted. [[#7483](https://github.com/OpenRA/OpenRA/pull/7483)]
* Fixed shadow frames not being checked separately throwing confusing sequence errors. [[#7581](https://github.com/OpenRA/OpenRA/pull/7581)]
* Fixed a crash when a unit is built within range of an upgrade source and does not accept the upgrade. [[#7702](https://github.com/OpenRA/OpenRA/pull/7702)]
* Fixed radar widget centering for non-square dimensions. [[#7710](https://github.com/OpenRA/OpenRA/pull/7710)]
* Fixed hard-coded turn-to-attack delay by turning it into a property of the AttackPlane trait. [[#7815](https://github.com/openra/openra/pull/7815), [#7846](https://github.com/OpenRA/OpenRA/pull/7846)]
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
* Added Reverses field to sequences for TS/RA2. [[#7732](https://github.com/OpenRA/OpenRA/pull/7732)]
* Added support for per-sequence animation defaults. [[#7700](https://github.com/OpenRA/OpenRA/pull/7700)]
* Added `OnDiscovered` and `OnPlayerDiscovered` triggers to the Lua API. [[#7492](https://github.com/OpenRA/OpenRA/pull/7492), [#7984](https://github.com/OpenRA/OpenRA/pull/7984)]
* Added a new field `SpriteSequenceFormat` in mod.yaml for pluggable sequence definitions. [[#7631](https://github.com/OpenRA/OpenRA/pull/7631)]
* Added the ability for mod makers to group countries together for random country selection. [[#7476](https://github.com/OpenRA/OpenRA/pull/7476)]
* Added support for custom mod data definitions in mod.yaml. [[#7606](https://github.com/OpenRA/OpenRA/pull/7606)]
* Added support for indentation using spaces in .yaml files. [[#6984](https://github.com/openra/openra/pull/6984)]
* Added support for notifying the player when enemy units come into view. [[#7170](https://github.com/openra/openra/pull/7170)]
* Added new functions for playing in-game videos in the radar bin and showing floating texts on the map to the Lua API. [[#7156](https://github.com/openra/openra/pull/7156), [#7599](https://github.com/OpenRA/OpenRA/pull/7599)]
* Added support for faction-specific artwork variants. [[#7477](https://github.com/openra/openra/pull/7477)]
* Added support for faction specific actor type lists to the `EmitInfantryOnSell` trait. [[#7648](https://github.com/openra/openra/pull/7648])]
* Added support for per-sequence image defaults. [[#7814](https://github.com/OpenRA/OpenRA/pull/7814)]
* Added support for heightmaps when calculating cursor position. [[#7748](https://github.com/openra/openra/pull/7748)]
* Added support for pluggable upgrade modules on buildings. [[#7812](https://github.com/openra/openra/pull/7812)]
* Added support for RA2 audio.bag/.idx packages. [[#7573](https://github.com/OpenRA/OpenRA/pull/7573)]
* Changed the `AnnounceOnBuild` trait to only announce actors when they get built, not when they get created. [[#6851](https://github.com/openra/openra/pull/6851)]
* Changed the map importer to omit Health and Facing values from actors when they are at their default values. [[#7269](https://github.com/OpenRA/OpenRA/pull/7269)]
* Changed implicit tile definitions to explicit Clear tiles. [[#7707](https://github.com/OpenRA/OpenRA/pull/7707)]
* Changed the pathfinder as the first step of a larger performance and correctness overhaul. [[#7430](https://github.com/openra/openra/pull/7430), [#7959](https://github.com/openra/openra/pull/7959)]
* Changed the `GivesBuildableArea` trait to work with non-building actors. [[#7155](https://github.com/openra/openra/pull/7155), [#7462](https://github.com/openra/openra/pull/7462)]
* Changed the `SoundOnDamageTransition` trait to support lists of sounds, from which one will be chosen at random. [[#7640](https://github.com/openra/openra/pull/7640)]
* Improved weapon ammo configuration. [[#7324](https://github.com/OpenRA/OpenRA/pull/7324)]
* Improved trait documentation. [[#7593](https://github.com/openra/openra/pull/7593), [#7634](https://github.com/openra/openra/pull/7634)]
* Improved projectile definitions. [[#7639](https://github.com/OpenRA/OpenRA/pull/7639)]
* Moved generic RTS code to the `OpenRA.Mods.Common` project. [[#6732](https://github.com/openra/openra/pull/6732), [#6733](https://github.com/openra/openra/pull/6733), [#6894](https://github.com/openra/openra/pull/6894), [#6897](https://github.com/openra/openra/pull/6897), [#6898](https://github.com/openra/openra/pull/6898), [#6906](https://github.com/openra/openra/pull/6906), [#6917](https://github.com/openra/openra/pull/6917), [#6921](https://github.com/openra/openra/pull/6921), [#6963](https://github.com/openra/openra/pull/6963), [#7013](https://github.com/openra/openra/pull/7013), [#7036](https://github.com/openra/openra/pull/7036), [#7106](https://github.com/openra/openra/pull/7106), [#7107](https://github.com/openra/openra/pull/7107), [#7122](https://github.com/openra/openra/pull/7122), [#7129](https://github.com/openra/openra/pull/7129), [#6964](https://github.com/openra/openra/pull/6964), [#7153](https://github.com/openra/openra/pull/7153), [#7157](https://github.com/openra/openra/pull/7157), [#7162](https://github.com/openra/openra/pull/7162), [#7194](https://github.com/openra/openra/pull/7194), [#7254](https://github.com/openra/openra/pull/7254), [#7263](https://github.com/openra/openra/pull/7263), [#7271](https://github.com/openra/openra/pull/7271), [#7282](https://github.com/openra/openra/pull/7282), [#7295](https://github.com/openra/openra/pull/7295), [#7316](https://github.com/openra/openra/pull/7316), [#7337](https://github.com/openra/openra/pull/7337), [#7307](https://github.com/openra/openra/pull/7307), [#7354](https://github.com/openra/openra/pull/7354), [#7435](https://github.com/openra/openra/pull/7435), [#7436](https://github.com/openra/openra/pull/7436), [#7564](https://github.com/openra/openra/pull/7564), [#7608](https://github.com/openra/openra/pull/7608)]
* Replaced the `PlayMusicOnMapLoad` trait with a `PlayMusic` Lua API function. [[#6880](https://github.com/openra/openra/pull/6880)]
* Replaced the `TiberiumRefinery` and `OreRefinery` traits with a single `Refinery` trait. [[#7098](https://github.com/openra/openra/pull/7098)]
* Replaced `Selectable` and `UseAsShellmap` map settings with one `MapVisibility` bit field. Map format incremented to revision 7. [[#7134](https://github.com/openra/openra/pull/7134)]
* Replaced the `RenderInfantry` and `RenderDisguise` traits with `WithInfantryBody` and `WithDisguisingInfantryBody`, respectively. [[#7638](https://github.com/openra/openra/pull/7638)]
* Replaced the legacy tileset extension parsing with a more flexible support for tileset-specific art. [[#7631](https://github.com/OpenRA/OpenRA/pull/7631), [#7733](https://github.com/OpenRA/OpenRA/pull/7733), [#7738](https://github.com/OpenRA/OpenRA/pull/7738), [#7741](https://github.com/OpenRA/OpenRA/pull/7741), [#7749](https://github.com/OpenRA/OpenRA/pull/7749)]
* Removed the `BelowUnits` trait, which has been replaced by per-sequence ZOffsets. [[#6456](https://github.com/openra/openra/pull/6456)]
* Removed the unused `Movies:` lists. [[#7418](https://github.com/OpenRA/OpenRA/pull/7418)]
* Removed the deprecated `PerCellDamage` warhead type. [[#7318](https://github.com/OpenRA/OpenRA/pull/7318)]
* Removed `DeadBuildingState`. Use `WithDeathAnimation`. [[#7483](https://github.com/OpenRA/OpenRA/pull/7483)]
* Removed the legacy sidebar. Mods using it will have to port their UI to the new sidebar. [[#7461](https://github.com/openra/openra/pull/7461)]

**Utility and Packaging**

* Fixed a crash in the Utility when creating minimaps for some maps. [[#6861](https://github.com/openra/openra/pull/6861)]
* Fixed build failures with different mono versions. [[#6931](https://github.com/openra/openra/pull/6931), [#7357](https://github.com/OpenRA/OpenRA/pull/7357), [#7820](https://github.com/openra/openra/pull/7820)]
* Fixed the uninstaller not working properly when the game was still running. [[#7510](https://github.com/openra/openra/pull/7510)]
* Fixed asset browser frame index being off by one compared to the sequence definitions. [[#7580](https://github.com/OpenRA/OpenRA/pull/7580)]
* Added a `--replay-metadata` utility command to parse the info block from replay files. [[#7458](https://github.com/OpenRA/OpenRA/pull/7458)]
* Added support for importing Dune 2000 maps with the new `--import-d2k-map` utility command. [[#7135](https://github.com/openra/openra/pull/7135)]
* Added `/lib` and `/lib64` to the search path for the lua library on Linux. [[#7652](https://github.com/openra/openra/pull/7652)]
* Added missing dependencies to Debian package. [[#7674](https://github.com/openra/openra/pull/7674)]
* Updated the bundled MaxMind GeoIP2 library to version 2.1.0. [[#6902](https://github.com/openra/openra/pull/6902)]
* Removed the unmaintained TilesetBuilder. [[#7772](https://github.com/openra/openra/pull/7772), [#7867](https://github.com/openra/openra/pull/7867)]

20141029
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

20140722
-----------------

**General Improvements (all mods):**

* Fixed a crash caused by missiles leaving the map boundaries. [#5687]
* Fixed a crash when salvaging husks or capturing buildings that have just been destroyed. [#5801]
* Fixed a rare crash when connecting to a server with a custom map. [#5890]
* Fixed a regression where lobby tooltips were not shown. [#5680]
* Fixed C4 cursor showing for walls under fog. [#5579]
* Fixed attack cursors showing for buildings hidden under shroud. [#5989]
* Fixed resources (tiberium, ore) growing beneath building bibs. [#5807]
* Fixed mission description scroll bar being out-of-bounds. [#5667]
* Fixed the replay filter dropdown height. [#5646]
* Fixed repair wrench overlay not pausing when the repair pauses. [#5539]
* Fixed target line color for RallyPoint which is an AttackMove. [#5470]
* Fixed cloaked actors under fog showing a tooltip to the enemy. [#5627]
* Fixed in-game news not updating in all mods. [#5860]
* Fixed news parsing crashing the game. [#5860]
* Added tech levels (configurable in the lobby options). [#5833, #5898, #5901]
* Added a setting to lock the mouse cursor inside the game window. [#5590, #5597]
* Added filter as you type for file names in the asset browser. [#5813]
* Added repair bonus for multiple players. [#5768]
* Added a developer hotkey for reloading the UI artwork. [#5550]
* Added an `/all` commandline cheat to enable every single developer cheat at once. [#5631]
* Added a dialog asking for a restart when setting changes require it. [#5600]
* Improved harvesters to leak resources onto the ground when they are destroyed. [#5305]
* Improved scroll-panel scrolling. [#5628]
* Improved commandline cheats to be always available in skirmishes and missions. [#5631]

**Red Alert:**

* Fixed capturing enemy buildings not unlocking new build options. [#5759]
* Fixed pillboxes not ejecting their garrisoned infantry when sold. [#5696]
* Fixed paratroopers that land on water or cliffs not dying. [#5695]
* Fixed a glitch where damaged walls could become invisible. [#5835]
* Fixed the sonar pulse ability (unlocked by infiltrating a submarine pen with a spy). [#5698]
* Fixed inconsistently colored aircraft production tabs. [#5926]
* Fixed gem mine palette on desert maps. [#5987]
* Fixed aircraft flying outside the map becoming unselectable. [#5967]
* Added back the Fort Lonestar minigame that was removed in the last release. [#5469]
* Added rally points to airfields to take off and unblock after plane construction. [#5470]
* Added `SHIFT` + unit hotkey to queue 5 units. [#5763]
* Added a faster chinook helicopter landing speed and removed the forced turn. [#5834]
* Added support for downloading the game music files. [#5304]
* Added beacon posters for the spy plane, paratroopers, and parabombs. [#5854]
* Added explosion radius to large oil derricks. [#5930]
* Removed the flare from paratroopers and parabombs. [#5854]
* Removed the ability for Snipers to garrison churches. [#5742]
* Improved minelayers now also support the original right-click order to lay a single mine. [#5697]
* Improved the build palette icon ordering [#5944]

**Tiberian Dawn:**

* Fixed a crash if a production structure was destroyed while mousing-over the production palette. [#5798]
* Fixed capturing enemy buildings not unlocking new build options. [#5759]
* Fixed visual offsets for the Blossom Tree. [#5792]
* Fixed a glitch where damaged walls could become invisible. [#5835]
* Added support for downloading the game music files. [#5304]
* Added a community-contributed jungle tileset. [#5330]
* Improved the blue tiberium artwork. [#5808]
* Improved the chinook landing behaviour. [#5834]


**Dune 2000:**

* Fixed the incorrect prone-firing animation for the Sardaukar unit. [#5818]
* Fixed the concrete placement indicator for cells containing units. [#5911]
* Added starting unit options. [#5732, #5733]
* Added `SHIFT` + unit hotkey to queue 5 units. [#5763]
* Added a veterancy levelup rank crate. [#5779]
* Added a new map Mount Idaho [#5805]
* Changed ramps to be infantry only like in the original. [#5932]
* Improved the shellmap. [#5804]
 
**Engine:**
 
* Fixed a crash when loading game assets. [#5509]
* Fixed a crash when parsing certain OpenGL version strings. [#5596]
* Fixed replay corruption when the game closes unexpectedly. [#5735]
* Added a new option ReadyTextStyle (Solid, AlternatingColor or Blinking) to BuildPalette. [#5517]
* Added support for weapon warheads that spawn resources on the ground. [#5305]
* Added support for weapon warheads to define custom prone-damage modifiers. [#5824]
* Added a timeout to automatically clean up UPnP forwarded ports. [#5649]
* Added a shadow setting to missile projectiles. [#5828]
* Improved map chooser preview generation speed. [#5503, #5505]
* Improved performance and memory usage. [#5401, #5405, #5406, #5463, #5484, #5567, #5541, #5504, #5540, #5601, #5602, #5616, #5635, #5679, #5712, #5751]
* Improved strictness of resource cleanup. [#5410]
* Removed the SpyPlanePower trait (spy planes can be implemented using AirstrikePower). [#5854]
 
**Map Editor and OpenRA.Utility:**
 
* Added a utility command for extracting translatable UI strings. [#5152]
* Improved output compression of the png -> shp converter. [#5781]
 
**Build system and packages:**
 
* Fixed a crash when using the Visual Studio debugger. [#5731]
* Added additional lint passes to check for common map errors. [#5706, #5769, #5794]

20140608
------------

**General Improvements (all mods):**

*Gameplay changes:*

* Fixed unloading passengers moving unnecessarily far from their transport.
* Fixed the unload cursor sometimes being displayed for transports even when they were unable to unload.
* Fixed units staying selected and contributing to control groups when becoming cloaked or hidden in fog.
* Fixed the game sometimes crashing when deploying and activating the guard cursor at the same time.
* Fixed unit build time calculation (accounts for the current power state, not the power state when it was queued).
* Fixed a crash when connecting to a server with an unavailable map.
* Fixed walls not updating when neighboring sections were sold or destroyed.
* Fixed a bug where a player could queue production of multiple build-limited units. [#5188]
* Fixed a number of bugs related to the tech tree. [#5233]
* Fixed a crash when dead units are unloaded from a transport. [#5324]
* Fixed a crash when aircraft are ordered to a different airfield / helipad. [#5390]
* Fixed a crash when starting to repair a building at the same time that it dies. [#5523]
* Fixed a glitch that prevented units on bridges from being targetable. [#5381]
* Fixed units retaliating against the support-power structures after being damaged by a support power. [#5329]
* Fixed Nuclear missile travel time to be independent of map size.
* Fixed units being unable to guard planes or helicopters.
* Fixed own/allied units blocking production exits.
* Fixed performance issues with units pathing to naval transports.
* Fixed unit moving to transports that have moved.
* Fixed an exploit where you could add control groups on enemy units.
* Added placeable beacons that highlight an area to allies and spectators (Hotkey: `F9`). [#4682, #4930, #5093]
* Added automatic beacons to support powers. [#4815, #4920, #4930, #4959]
* Added radar notifications for units or buildings under attack, and for beacon events.
* Added AttackMove and Guard abilities to Aircraft and Helicopters.
* Added cheat button to grow map resources.
* Adjusted default pause hotkey from `F9` (now used for beacons) to `F8`.
* Adjusted husks to be damageable (use force-fire to destroy them), and appear darkened (burnt) to distinguish them.
* Adjusted Support powers to reveal their target area (only) when they strike.
* Adjusted helicopters to automatically take off and move to their rallypoint after being repaired or rearmed. [#5250]



*In-game UI changes:*

* Fixed chat synchronization in replays.
* Fixed unclickable area on the right edge of the production palette.
* Fixed single resources being invisible and unharvestable. [#5571]
* Added the Abort Mission Confirmation dialog to avoid miss-clicks. [#5180]
* Added `Ctrl+T` shortcut for selection of all units matching the types of the currently selected ones across the screen and map.
* Added a hotkey toggle for pixel doubling (default `.`) [#5142]
* Added an error dialog if the server connection is lost.
* Added a combined shroud view of every player to the replay viewer and spectator mode.
* Added playback speed controls to replays.
* Added a new cursor type for attacking targets that are out of range.
* Added a warning dialog when force starting a match.
* Added support for console commands. Type `/help` in the chat list to see a list. [#5253]
* Improved the observer/replay view selector with teams, factions, player colors, and hotkeys.
* Improved chat scrolling behavior. [#5191]
* Adjusted the READY overlay to blink when a building is ready to place. [#5178]
* Adjusted unit order lines to display when a unit is selected.
* Removed health bars and selection boxes from walls.


*Main menu / Lobby changes:*

* The UI logic has been unified between TD and RA/D2K, allowing all mods to provide the same options.
* Fixed an issue where names would reset in the lobby. [#5115]
* Fixed a bug where a bot could be automatically added to maps that don't support them. [#5143]
* Added a new mod selection window, which now appears on the first game start.
* Added a Singleplayer menu that provides direct access to the missions and skirmishes vs bots.
* Added an Extras menu for miscellaneous extras to reduce clutter from the primary menu.
* Added a community news panel. [#5279]
* Added a preference for the (mousewheel / trackpad) scroll-panel scroll speed. [#5297]
* Added filters and file management to the replay browser. [#5215]
* Added animations to the color-picker preview image.
* Added a check for unsupported maps to the lobby. [#5353]
* Added the ability for admins to disable spectators from joining a multiplayer game.
* Added support for custom map previews in the lobby.  Map authors can include a map.png inside their oramap package.
* Improved support for installing custom maps via the lobby.
* Improved spawn point selection in the lobby. [#5192]
* Improved chat scrolling behavior. [#5307]
* Improved the MP server browser to fetch unknown map details from the OpenRA content site.
* Improved the asset browser file list to sort names in alphabetical order.
* Moved the MP create game and direct connect buttons to the server browser window.


***Dune 2000:***

* Fixed the repair indicator positioning. [#5512]
* Added the Atreides grenadier from the 1.06 patch.
* Added randomized tiles for Sand and Rock terrain.
* Added shroud by default (can be disabled via the lobby settings).
* Added shrapnel when buildings are destroyed.
* Added active animations for all structures. [#5119, #5124, #5134, #5138, #5373, #5376, #5393]
* Added the BLOXXMAS terrain tiles from the 1.06 patch.
* Added concrete plates and building weathering.
* Adjusted Saboteur to allow demolition of vehicles, but not walls.
* Adjusted Engineers to allow capturing of unit husks (which are repaired to 25% health).
* Improved turret rendering to integrate visually with walls.
* Removed the build radius restrictions.
* Corrected Fremen's tooltip [#5488]


**Red Alert:**

* Fixed Chronoshift to properly kill infantry cargo (fixed unbuildable tanya glitch).
* Fixed transparency glitches in the sniper icon.
* Fixed Spies having an enemy team-color health bar when disguised as a friendly unit.
* Fixed an issue where husks were hidden under the refinery bib. [#5306]
* Fixed ore mine artwork in the interior tileset. [#5316]
* Fixed spies not being removed from the minimap after they infiltrate a structure.
* Fixed Gem Mines having an incorrect land footprint.
* Fixed Gap generators spinning when disabled or low-power. [#5138]
* Fixed Shock Trooper tooltip having the incorrect unit name. [#5020]
* Fixed chronoshifted units not returning if the origin cell was blocked.
* Added player colors to Engineers.
* Added more player color to the bottom edge of SAM sites. [#4909]
* Added dirt patches ("mini-bibs") under bib-less buildings.
* Added door open/closing animations to the naval transport.
* Added splash effect when aircraft crash into water. [#5346]
* Added additional terrain-specific artwork for the Allied Barracks and the Missile Silo.
* Added Phase Transport, an Allied high-tech infantry transport which can cloak. [#4855]
* Added cloak detection to Attack Dogs, Snipers, Mobile Radar Jammers, Camo Pillboxes, Phase Transports, Radar Domes, and Spy Planes. [#4855]
* Added Hijacker, a Soviet infantry unit with a vehicle hijacking ability.
* Added maps: Blitzkrieg, Burlesca, Seaside 2, Singles and Synergy; balanced Doubles and Man to Man. [#5420]
* Added new mission: Intervention. [#5483]
* Adjusted Tanya to allow demolition of bridges and vehicles, but not walls.
* Adjusted Mechanics to allow capturing of unit husks (which are repaired to 25% health).
* Adjusted Allied and Soviet factions to both build general-purpose mines, instead of AT and AP mines respectively. [#4827]
* Adjusted balancing of Mobile Flak (renamed from Flak truck), Mobile Radar Jammer, Mammoth Tank, Chrono Tank, AA Gun, SAM Site. [#4407, #4766, #4810, #4855, #4960, #5020, #5070, #5086, #5219]
* Adjusted AI names "Easy AI" to "Rush AI", "Hard AI" to "Turtle AI", and "Island Map AI" to "Naval AI". [#4613]
* Improved chinook rotor animation. [#4805]
* Improved explosions for several vehicles. [#5091]
* Improved infantry death sounds. [#5236, #5242]
* Improved the corners of the dialog borders.
* Improved attack-move mouse cursor.
* Improved Chrono tank ordering: tanks can be teleported in groups by holding SHIFT or ALT while issuing a move order.
* Removed maps: Battle Lake, Crossing the River, Doughnut Hole, Ice Woods, Island Hoppers (KOTH), Mad Scramble, Nishnekolymsk, Strip Mine, Free Coasts.
* Removed redundant AI types: "Test AI", "High-Tech AI", "Long-Range AI", "Tank AI". [#4613]
* Removed the hardcoded missions. These will be later reimplemented using lua.
* Replaced the previous shellmaps with a new lua-scripted version.


**Tiberian Dawn:**

* Fixed various glitches in the tilesets with passable cliffs and rocks. [#5289]
* Fixed helicopter reload behavior. [#5345]
* Fixed MCV not crushing infantry. [#5212]
* Fixed Chinook being unable to land on Tiberium, and improved rotor animation. [#4805]
* Fixed dinosaurs not being able to collect crates.
* Fixed Obelisk of Light charge animation and sound effects. [#4699, #4803]
* Fixed the cursors used for sabotaging and capturing buildings/units (they were swapped).
* Fixed tech structures counting towards victory/loss. [#5146]
* Fixed Comm. Center and Advanced Comm. Center radar dishes spinning during low power. [#5138]
* Improved infantry death sounds. [#5236, #5242]
* Improved tree footprints to allow unit movement through forests.
* Improved or replaced several mouse cursors.
* Adjusted Commando to allow demolition of bridges, but not walls.
* Adjusted Commando to no longer shoot (ineffectively) at vehicles or buildings. [#5063]
* Adjusted balance of most other units and structures to reduce the effectiveness of static defences, and more clearly define unit roles. [#4526, #4724, #5132, #5186, #5194, #5212, #5246, #5254, #5286, #5413]
* Adjusted Engineers to allow capturing of unit husks (which are repaired to 25% health).
* Renamed "Easy AI" to "Cabal", "Normal AI" to "Watson", and "Hard AI" to "HAL 9001". [#4613]
* Added dirt patches ("mini-bibs") under bib-less buildings.
* Added new maps: Letters from Lexington, Pirates and Empires, White Acres, Year 501, Pressure, Profit Over People [#5275, #5407]
* Added new missions: Nod01, Nod03a, Nod03b, GDI01, GDI02, GDI03, GDI04a GDI04b, GDI04c[#4397, #4402, #4408, #4428, #4386, #4399, #4499, #4899, #5462]

**Engine:**

* Fixed the long first-startup delay on OSX. [#5244]
* Added a [new lua interface](https://github.com/OpenRA/OpenRA/wiki/New-Lua-Interface) for scripted maps.  The previous interface is now deprecated. [#5190]
* Added, changed, or removed a number of traits (see the [full traits list](https://github.com/OpenRA/OpenRA/wiki/Traits) for the full list).
* Added custom palette overrides to many traits. [#5125, #5137, #5185, #5217, #5218, #5238, #5329, #5392]
* Added an IEffectiveOwner interface for traits/logic that temporarily alter an actor's apparent owner.
* Added a command-line parameter `Launch.Replay=$FILEPATH` to launch the game directly into a replay.
* Added support for tech levels as included in the original games. [#5280]
* Added support for rectangular cells with forced perspective by specifying a custom TileSize in mod.yaml
* Added initial support for the tmp(TS) tile format.
* Added load-time performance measurements to perf.log. [#5184]
* Changed platform integration to use SDL 2 everywhere (previously only supported under OSX), and remove SDL 1.2 / Cg. [#5226]
* Changed the underlying project layout, merging OpenRA.FileFormats.dll into OpenRA.Game.exe and reorganizing namespaces.
* Changed many traits properties to use world coordinates. OpenRA.Utility includes a command for automating the unit conversions (see [upgrading mods to a new release](https://github.com/OpenRA/OpenRA/wiki/Upgrading-mods-to-a-new-release)).
* Improved caching of mod and map rules for significantly reduced load times. [#5234]
* Improved the internal map management and preview generation code.
* Changed OpenGL and OpenAL bindings from Tao to SDL-CS. [#5248]
* Changed the server Message of the day to share a default motd.txt gets that is created in the user directory.
* Fixed aircraft not replying with a voice when ordered to stop. [#5453]


**Map Editor and OpenRA.Utility:**

* Fixed the editor flood fill tool on similar grass/snow/desert tiles.
* Fixed broken random tiles in Red Alert's snow tileset [#5447]
* Fixed a river template in Red Alert not expanding to 3x3 [#5447]
* Added support for file globs to `OpenRA.Utility --shp` under windows. [#5266]
* Added an `--upgrade-mod` feature to upgrade the yaml of mods to the latest specifications (see [upgrading mods to a new release](https://github.com/OpenRA/OpenRA/wiki/Upgrading-mods-to-a-new-release)).
* Moved legacy INI/MPR map import to OpenRA.Utility


**Build system and packages:**

* Fixed broken FreeType 2 dependency for Fedora RPM.
* Added HTML documentation to the Windows installer.
* Added a counterpart to the Makefile for Windows users.  Run make.cmd to see options for compiling the source code.
* Changed `make clean` to remove intermediate files created by MonoDevelop. [#5089, #5128]
* Removed portable install option from Windows installer as the game left without write access breaks content download and error log generation.


20131223
--------

**All mods:**
* Fixed dead units sometimes exploding or leaving husks when they weren't in the world.
* Added hover and disabled button states (RA / D2K / TS)
* Added double click start support to the replay browser.
* Fixed low projectiles not colliding with walls.
* Fixed double-click selection priority glitches.
* Improved UI decorations (selection boxes, target lines, etc) in pixel double mode.
* Added additional stand animations to infantry (RA / TD)
* Added the ability to double click select maps and music.
* Fixed base attack notification playing when allied engineers repaired your buildings.
* Improved the ingame chat interface and input, with it defaulting to Team Chat.
* Redesigned the settings panel.
* Re-added move flashes.
* Added a setting to always display unit status bars (can also be toggled by hotkey).
* Added a setting for team health bar colors.
* Added a new hotkey to select all units on screen (default: CTRL + A).
* Added a new hotkey to jump to production buildings (default: TAB).
* Changed default hotkey (PageUp/Down) for build palette cycling and made reverse user configurable.
* Improved shroud/fog rendering.

**Asset Browser:**
* Fixed crashes when trying to load invalid filenames or sprites with just 1 frame.
* Added support for all sprite types.
* Added palette chooser and colorpicker dropdown boxes.
* Overhauled layout.

**Red Alert:**
* Added MAD Tank.
* Fixed a crash in Monster Tank Madness.
* Fixed medics sometimes healing enemies.
* Reduced Giant Ant selection box size.
* Fixed paradrop description.
* Adjusted button highlight color to dark wine red.
* Fixed ant hills using the wrong tile ID.
* Adjusted Zombie build palette position.
* Fixed attack dogs causing crashes by attacking non-infantry.
* Disabled cloak/uncloak sound for camouflaged Pillbox.
* Added two Lua-powered single player missions, ported from Red Alert's single player campaign.
* Fixed aircraft falling down not revealing shroud.
* Fixed floating crate artwork.

*Various balance adjustments:*

* Uparmored Mobile Radar Jammer to heavy.
* Uparmored Mobile Gap Generator to heavy, increased its shroud generation range from 4 to 6, and reduced its price from $1500 to $1200.
* Reduced Gap Generator price from $1000 to $800.
* Made Construction Yard sellable again.
* Reduced MCV build time from 1 minute to 32 seconds.
* No-base MCV crate chance reduced from ~100% to ~70%.
* Introduced a maximum build radius of 16 cells from the nearest friendly Construction Yard.
* Increased movement speeds of Rocket Soldier, Flamethrower, and Tesla Trooper from 3 to 4.
* Reduced Tesla Trooper price from $500 to $400.
* Increased Artillery price from $600 to $800, and increased its health from 75 to 100.
* Increased V2 Rocket price from $700 to $900, reduced its movement speed from 7 to 6, increased its health from 150 to 200, reduced its warhead damage against primary base structures, and increased its rate of fire.
* Increased Hind damage from 20 to 30, and introduced a small additional damage bonus against infantry.
* Increased Longbow health from 120 to 150, increased its missile damage against ground targets from 40 to 60, increased its missile rate of turn from 5 to 10, and introduced a slight delay between missile launches.
* Increased Grenadier projectile speed.
* Reduced Medic price from $300 to $200.
* Reduced Mechanic price from $800 to $500.
* Added a 20% chance to eject a driver from destroyed vehicles.
* Added production speed-ups for additional production buildings of the same type. Up to 50% faster production can be achieved with 7 production buildings.
* Decreased the Oil Derrick cash rate from every 10 seconds to every 15 seconds.
* Overhauled the Atom Bomb's damage model and introduced damage falloff over a wide radius.
* Athena:
* Reduced strategic victory timer to 3 minutes.
* Increased the size of the starting islands.

**Tiberian Dawn:**
* C&C mod renamed to Tiberian Dawn to resolve naming ambiguities.
* Fixed Bio Lab wrongly belonging to a hostile faction in East vs West 3.
* Added building repair ability to the engineer.
* Adjusted MLRS to fire a barrage of 8 rockets instead for improved visuals, and adjusted its rocket explosion sound.
* Added a grenade toss sound.
* Added missile contrails.
* Added Haos Ridges, converted from RA.
* Fixed player spawns in Deterring Democracy.
* Added 2 additional A-10s and cannon strafing to the Airstrike support power.
* Added contrails to the C-17 Globemaster.
* Added cash tick sounds.
* Disabled the main menu target reticle showing when a window is open.
* Added a display of the faction logos when the shellmap is disabled.
* Viceroids now heal on and move faster on Tiberium.
* Implemented the original shroud artwork.
* Fixed helicopters falling down not revealing shroud.
* Fixed effect (explosions, etc) saturation when the ingame menu is activated.
* Added shadow to crate artwork.
* Fixed build palette tooltip not taking low power slowdown into account when displaying the build time.

**Dune 2000:**
* Added buildable concrete walls.
* Fixed some cliffs being passable.
* Fixed infantry sometimes using the wrong animation when standing.
* Fixed A* debug overlay.
* Fixed R8 offsets for sprites with embedded palettes.
* Implemented proper spice rendering.
* Implemented the original shroud artwork.

**Engine:**
* Replays are now saved in per-mod and per-version folders.
* Added password protection support for servers.
* Added language translation support.
* Added game ID and version information to exception and sync reports.
* Map folders are now explicitly specified in mod.yaml.
* Most UI widgets are now customizable in terms of font type, color, contrast and had their global defaults moved from code to metrics.yaml.
* Replaced the OS X binary launcher with a script to use a new SDL2 renderer.
* Improved cash tick sound playback.
* Added modifier support to hotkeys.
* Fixed a desync related to projectile contrails.
* Fixed corrupted replays (which would immediately desync).
* Removed runtime mod merging.
* Added support for map scripting with Lua.
* Overhauled sprite loading code.
* Improved error message when loading corrupted sprites.
* Rewritten shp(ts) parser makes more efficient use of texture space.
* Added support for the dune 2 shp and pak formats.
* Map format 6 requires the RequiresMod to be defined.
* Added a multiplicitive blend mode.

**Build system and packages:**
* Added GeoIP to Makefile so it is installed properly.
* Added desktop shortcut creation support to the Makefile and Windows installer.
* COPYING and CHANGELOG are now shipped on all platforms.
* Fixed 'make docs' crashing when the game assets are not installed.
* Renamed Game.Mods launch argument to Game.Mod.
* Linux packages now install to /usr/lib/openra for consistency with other Mono applications.
* Added an optional map.yaml check to the OpenRA.Lint.exe command line tool.

**Map Editor:**
* Fixed custom assets being removed when saving an oramap.

**Mod / Custom map compatibility:**
* Mods can now include traits from TD and D2K in RA.
* Mods can now customize UI text settings like font type/color/contrast for most widgets and set global defaults in metrics.yaml.
* New sections MapFolders and Translations added to mod.yaml.
* Mods must now explicitly specify the mods that they can inherit maps from by defining `SupportsMapsFrom: parent_mod' in mod.yaml.
* Renamed CarpetBomb trait to AttackBomber, and additional functionality added. An Armament trait is now required to specify the weapons.
* Renamed Capture trait to ExternalCapture.
* Renamed CapturableBar trait to ExternalCapturableBar.
* Renamed LegacyCapture trait to Capture.
* Renamed DebugMuzzlePositions trait to CombatDebugOverlay.
* Renamed DebugOverlay trait to PathfinderDebugOverlay.
* Added Sequence and GroundSequence properties to WithRotor.
* Added StandAnimations property to RenderInfantry and RenderInfantryProne.
* Added SplitFacings property to WithMuzzleFlash trait.
* Added SquadSize and QuantizedFacings properties to AirstrikePower trait.
* Added EjectInAir and EjectOnGround properties to EjectOnDeath trait.
* Added new traits to world: ScreenMap, ActorMap.
* Removed traits from World: SpatialBins.
* Added InvalidTargets property to weapons.
* Added modifier support for build palette hotkeys.
* The Requires: option for inheriting from a parent mod has been removed. Mods can directly reference the parent mod files instead.
* Icons definitions have moved from the unit's rules to its sequence.
* Mouse cursors (cursors.yaml) must now specify their file extension.
* OpenRA.Utility --png will now generate a set of frames for any sprite type: shp(td), shp(ts), shp(d2), r8, tmp(td), tmp(ra).
* OpenRA.Utility --shp now requires a list of frames to be combined into a shp.
* Removed Utility --tmp-png, --r8, --fromd2 commands (use --png instead).
* Removed Asset Browser file extraction / conversion (use the Utility instead).
* Added OpenRA.Utility --map-preview for generating minimap previews.
* Added OpenRA.Utility --map-upgrade for updating maps from format 5 to format 6.
* The map format has been changed. All user-installed maps will be upgraded on the first mod launch, or using OpenRA.Utility --map-upgrade.
* Unified sprite loading allows any sprite type to be used anywhere: shp can now be used for terrain, and tmp for units.
* Harvestable resource definitions (ResourceTypes) have changed, and now specify their artwork using sequences.
* Shroud definitions (ShroudRenderer / ShroudPalette) have changed, and now specifies its artwork using sequences.
* Crater and smudge definitions (SmudgeLayer) have changed, and now specify their artwork using sequences.

20130915
--------

**All mods:**

* Overhauled Fog of War to freeze the state of resource, smudge, and structures.
* Overhauled weapon projectile physics, rendering, and sounds.
* Overhauled firing offsets and muzzle flashes for all units.
* Added starting units configuration to the lobby (MCV only, light support, heavy support).
* Added lobby options for disabling shroud and fog of war.
* Added "Build off Ally ConYards" lobby option.
* Added starting cash selector.
* Added an ingame credits menu.
* Added country name resolution to the server browser and lobby.
* Added descriptive error messages when connecting to a server fails.
* Added guard ability to combat units ('d').
* Added force-move ability (hold alt to prioritize move/crush over attack/harvest).
* Added change-mod button to the asset download screen.
* Added kick-ban to the server lobby.
* Added a renderer geometry visualization to the debug/cheats menu.
* Overhauled lobby layout.
* Overhauled diplomacy menu.
* Fixed turreted buildings ignoring attack orders.
* Fixed units targeting cloaked actors.
* Fixed exploit allowing arbitrary building placement.
* Fixed exploit allowing a malicious client to steal admin rights.
* Fixed exploit related to support aircraft.
* Fixed glitches relating to passenger-carrying units being killed.
* Fixed a crash related to bridges on certain maps.
* Fixed a crash related to the color picker.
* Fixed a glitch where aircraft circle in the air after being killed.
* Fixed a glitch where an uncontrollable MCV is left after a construction yard is killed.
* Fixed civilians panicking when healed.
* Fixed visibility of additional spectator information (progress bars, spy ownership, etc).
* Fixed excessive "Building" notifications when rapidly pressing icons in the sidebar.
* Fixed units continuing to attack a building after it was captured.
* Fixed units chasing a chronoshifted unit across the map.
* Fixed units not being able to attack buildings from some angles.
* Fixed infantry not being able to attack units from some angles.
* Unified the music player between C&C and RA/D2K.
* Unified tooltip behavior between C&C and RA/D2K.
* Removed some developer-specific options from the settings menu.

**Red Alert:**

* Added external capturing for engineers (like C&C Generals).
* Added collection animation for parabomb crate.
* Added public countdown timers to A-bomb and GPS.
* Fixed artwork glitches in several units and buildings.
* Fixed incorrect player color on captured oil derricks on some maps.
* Fixed support powers being available after winning a game.
* Fixed destroyable ore mines.
* Fixed chronotank teleport sound.
* Fixed snipers and tanya shooting vehicles and buildings.
* Sniper health reduced.
* Improved chronoshift interaction with vehicle husks.
* Added build limit to iron curtain and chronosphere.
* Removed bibs from iron curtain and chronosphere.
* Improved dog attack behavior.
* Tweaked some weapon explosions.
* Iron curtain duration increased to 20 seconds.
* Chronoshift duration decreased to 20 seconds.
* Tesla coil price reduced to $1200 and firing delay increased.
* Mammoth tank build time reduced to 36 seconds.
* Mobile Radar Jammer range increased.
* Mechanic repair amount increased.
* Decrease the infantry run animation speed.
* Added hospital tech structure that allows infantry to auto-heal.
* Increased oil derrick health and cash rate. Added initial capture bonus.
* Added several community created map decorations.
* Added ants and larvae creep actors.
* Added maps: Artemis, Athena, Fort Lonestar, Pluto, Sahara,  Survival02, Tournament Island, Zeus.
* Updated maps: Ares, Apollo, Dionysus, Doughnut, Poseidon.
* Renamed maps: Ares: National Park -> Dionysus.
* Removed maps: Hotzone, Mjolnir-2, Seaside.
* Disabled bots on several maps where they don't work well.

**C&C:**

* Restored "classic" multi-engineer behavior. Buildings above 50% health will be damaged by 50%; buildings below this will be captured.
* Improved snow color on snow maps.
* Fixed mouse cursor colors.
* Fixed Nod01 mission.
* Fixed veterancy chevrons on cloaked units.
* Added some texture to the UI background.
* Added EVA notifications when an enemy player launches an airstrike or nuclear missile.
* Increased aggressiveness of Viceroids.
* Reduced the pip-count on silos.
* Orca range increased, reload time decreased.
* Sam Site missile spread increased.
* Changed hospital to a capturable tech structure that allows infantry to auto-heal.
* Added dinosaurs as buildable units from the Biolab.
* Added maps: Deterring Democracy, Deterring Democracy +
* Removed maps: East vs West Redux.
* Updated maps: Skull Valley, Slippery Slopes, The Hourglass.
* Renamed maps: Rock Canyon -> Manufacturing Consent, Bialystok -> Lessons from Kosovo.

**Dune 2000:**

* Removed converted art and sound assets - now uses the original game files.
* Restored Deviator tank for Ordos.
* Added new title font.
* Added maps: Imperial Basin.
* Fixed statistics tracking.
* Updated maps: Black Mesa, Brimstone, Death Depths, Dune Boogie.

**Engine:**

* Fixed a crash with server hosting under Windows.
* Added a fatal error dialog with options to view logs and read the FAQ.
* Added sync checking for projectile effects.
* Removed support for mono versions < 2.10.
* Added support for portable installs (create a directory "Support" inside the game root).
* Significant improvements to pathfinder performance when ordering units to areas they cannot reach.
* Reduced order lag for singleplayer games.
* Added audio device configuration.
* Added support for TS/RA2 mix files.
* Added support for TS/RA2 SHP images.
* Added support for TS/RA2 voxel models.
* Added support for D2K RS archives.
* Added support for D2K R8 images.
* Added support for WAV audio files.
* Added support for XCC mix databases.
* Added support for the D2K InstallShield archive.
* Added support for classic production-acceleration behavior.
* Added support for additional damage states on buildings.
* Added additional debug information when yaml merging fails.
* Added additional customization options for laser weapons.
* Added additional logging for server errors.
* Significant additional work towards TS/RA2 terrain support.

**Build system and packages:**

* Fix compilation issues under .Net 3.5.
* Integrated windows dependencies in the installer.

**Map Editor and Tools:**

* Added an ingame asset viewer / converter to D2K and RA (enable via the Debug tab in the settings menu).
* Added utility '--map-hash' command for retrieving the hash of a map.
* Added EditorConfig definitions for editors that support it.
* Added StyleCop definitions for editors that support it.

20130514
--------

**All mods:**
* Destroyed bridges can now be repaired with an engineer.
* Significantly improved AI.
* Added (beta) support for left-click mouse orders via the settings menu.
* Added "move viewport to group" hotkey (home key or double tap group number).
* Exposed several new and/or hidden preferences in the settings menu.
* Games can now be paused with a hotkey (F9 by default) or by opening the menu in a single player game.
* New/improved UI for spectators and defeated players.
* Improved server list and lobby UI.
* Fixed units attacking enemy units hidden by fog/shroud.
* Fixed several other visibility-related bugs.
* Improved range circle contrast against terrain.
* Fixed UI notification sound issues.
* Added "Reset Exploration" developer option (same effect as the hide-map crate).
* Fixed the visibility of peripheral effects for spectators/replays (ranks, production bars, etc).
* Improved aircraft contrail rendering.
* Fixed issue with harvesters not undocking when a refinery is destroyed.
* Fixed civilian building rendering.
* Added in-game player statistics for spectators (RA and D2K only).
* Added "Fragile Alliances" option, allowing alliances to be changed during free-for-all games (RA and D2K only).
* Added a tooltip that shows provided and drained power (RA and D2K - C&C already had this)
* Improved ingame chat dialog (RA and D2K only).
* Red Alert:
* Added Mobile Gap Generator.
* Added Mobile Radar Jammer (jams radar and deflects enemy missiles).
* Added desert theater (ported from C&C plus additional custom tiles by Harrison).
* Removed Volkov.
* Added announcer voice upon game start.
* Civilians now panic when attacked.
* Added a new desert-themed shellmap inspired by C&C Generals.
* Added ice floe actors for use on snow maps.
* Several improvements to the original shellmap.
* New missions: Allies03, Allies04, Soviet01Classic, MonsterTankMadness, Survival01.
* New maps: Room Convergence, Ghost Town, Bad Neighbors.
* Improved maps: Chaos Canyon, Bomber John, Bombardment Islands.
* Fixed Mechanic repair cursor.
* Fixed graphics for craters for snow maps.
* Re-enabled "Mud" music track.
* Fixed supply track shadow.
* Added unit production hotkeys.
* Fixed Airfield tooltip.
* Changed minimap color of gems to blue.
* Gap Generator shroud now disappears on low-power/death.
* Added support for Nyerguds music upgrade pack.
* Fixed target line/flash for Demo Truck targets.
* Added building death frames for Construction Yard, Power Plants and Ore Refinery.
* Improved Ore Silo artwork (more fill states).
* Improved Weapon Factory door animation and prevented the door closing before units exited.
* Changed building placement color to black on snow maps for increased contrast.
* Fixed Attack Dog sound.
* Added duration indicators for units under Chronosphere and Iron Curtain effects.
* Fixed Tanya shooting buildings and using C4 on barrels.
* Fixed Chrono Tank being unable to crush infantry/sandbags or trigger mines.

*Balance changes:*

* Base defense damage reduced against structures.
* Pillbox armor increased from wood to heavy.
* Construction Yard armor reduced/health increased.
* Construction Yard is now unsellable to prevent Mobile Construction Vehicle crate exploit.
* Superweapon health increased.
* Chrono Tank damage increased/health increased/Chrono-shift range limit added/Chronosphere prerequisite added.
* Demo Truck cost increased/health reduced/speed reduced.
* Disguised Spies are now hidden from enemy GPS.
* Added build limit to Missile Silo and Tanya.
* Oil derricks are now repairable by engineers.
* Minelayers can now detect mines, allowing other units to target and destroy them.
* Nukes can destroy ore wells and trees.
* Tesla Tank health increased.
* Medium Tank damage increased.
* Mammoth Tank turret rotation speed increased/damage increased.
* Badger bomber health increased.
* Cruiser speed increased.
* Missile Sub accuracy increased.

**C&C:**

* Building range and a short construction delay added to Construction Yards to prevent base walking.
* Mobile SAM launcher given to Nod as dedicated mobile AA.
* Improved explosions.
* Corrected music.yaml track titles.
* Tweaked building construction animation speed.
* Improved cloak and building destruction sounds.
* Added blue tiberium trees.
* Fixed blue tiberium not poisoning infantry.
* Increased crate lifetime and removed level-up crate effect.
* Fixed infantry running animations.
* Fixed Viceroid unit decorations (veterancy/group number).
* Fixed tooltip flickering when moving the mouse.
* Fixed mouse-interaction bugs in the production palette.
* Improved tooltip names.
* Added maps: The Sentinel, Bialystok, No Escapism, Rock Canyon, Slippery Slopes, Skull Valley, Dead in Motion Redux, East vs West redux, Drop Zone, The Hourglass.
* Added EVA notification for nuclear missile launches.
* Husk lifetime reduced to 10 seconds.
* Obelisk is now automatically targeted by units.

**Balance:**

* Harvester capacity increased.
* Advanced Comm-Center and Temple of Nod act as a substitute prerequisite of the Comm-Center.
* Reduced MCV crate probability to 80% to solve Construction Yard sell exploit.
* MCV can be constructed without a service depot.
* Construction Yard health reduced.
* Infantry detect nearby cloaked units.
* Infantry and vehicle speed on clear terrain increased.
* Airstrike regen reduced to three minutes.
* Comm-Center health reduced.
* Airfield health reduced.
* Helipad price reduced.
* Advanced Guard Tower range increased/health reduced/power consumption increased.
* Advanced Guard Tower missiles improved vs aircraft and vehicles/reduced vs infantry
* Obelisk range increased.
* Tank firing rate increased/damage vs light armor increased.
* Light Tank speed increased/turn rate increased/ROF increased/damage reduced.
* Turn speeds increased for most units.
* Recon Bike damage reduced/sight increased/speed increased on clear, reduced on road.
* Buggy health reduced/sight increased.
* Flamethrower range reduced/damage increased vs wood.
* Flame Tank significantly buffed.
* Chinook price reduced.
* Helicopter prerequisites changed to Comm-Center/Advanced Tech building.
* Apache sight increased.
* Orca ROF reduced/ammo increased/damage reduced/sight increased.
* Stealth Tank initial stance changed to "hold-fire."
* Increased sight range for Light Tank and APC.
* A10 sight range increased.
* Mammoth Tank speed increased/health increased/turret rotation increased/missile spread increased.
* Stealth Tank range reduced/cloak delay increased/damage vs heavy armor reduced.
* Turret and Guard Tower range increased.
* APC damage increased/speed reduced.
* Artillery range reduced/damage vs wood reduced.
* Rocket Infantry damage increased vs armor.
* Increased nuke and Ion Cannon damage vs heavy armor.
* Grenadier's grenade speed increased.
* SAM site pop-up speed increased.
* Humvee / Buggy damage increased.
* MLRS range reduced/ROF reduced/damage reduced.
* Recon Bike damage increased vs heavy armor/burst delay added/range reduced.

**Dune 2000:**

* Removed shroud (uses fog-of-war instead). Buildings are hidden under the fog until they are first seen.
* Added Medic.
* Added Stealth Raider.
* Removed Deviator.
* Aircraft are now unbuildable.
* Fixed building positioning and selection boxes.
* Added husks for units and turrets.
* Added trails to shells and missiles.
* Fixed animations for Windtrap, Repair Pad, IX Research.
* Reduced "silos needed" warnings.
* Husk lifetime reduced to 20 seconds.
* Added large building radius to construction yard.
* Improved explosions.
* Crate probabilities adjusted.
* New UI button artwork.
* Added maps: Black Mesa, Black Mesa (large), Dune Boogie, Dune Boogie (large), Brimstone, Death Depths - Modded, Tuck's Sietch.
* Complete rebalancing from the ground up.

**Engine:**

* Fixed several desync crashes.
* Fixed a crash involving keyboard shortcuts and dead units.
* Fixed a crash involving replays and multiple game sessions on a single machine.
* Fixed a rare loadscreen crash.
* Improved logging on game desync.
* Improved UPnP support via Mono.Nat.
* Improved freetype support via SharpFont (replaces custom patched Tao.Freetype).
* Improved dedicated server support.
* Improved mix file decryption (fixes a crash when playing the "Mud" audio track).
* Introduced a new coordinate model to simplify eventual TS/RA2 support.
* Initial work to port existing code to new coordinates model.
* Added a muzzle positioning debug visualization.
* Added a pathfinder debug visualization.
* Removed player-configurable range behind the scenes of the color picker. Fixes "radioactive" color exploit.
* Show an improved error message when connecting to a server with incompatible mods.
* Added automatic map downloads from content.open-ra.org when joining a server with an unknown map.
* Added support for randomized weapon reports.
* Improved loading times by removing unnecessary map indexing.
* Scripted maps can now require human players in specified slots.
* Allow mods to independently enable/disable shroud and fog of war.
* Minor pathfinding improvements.
* Other misc refactoring and code cleanup.

**Build system and packages:**

* Added a `version` rule to the makefile for setting mod version strings on local development builds.
* Added a `docs` rule for generating trait documentation.
* Fixed permission errors in the .deb package.
* Support `--instdir` options for parallel installation of .deb packages.
* Added Desura compatibility for Linux.
* Map Editor and Tools:
* Added a toolstrip with new and improved tools.
* Added support for terrain categories.
* Fixed wrong palette remapping for neutral buildings.
* Maps are now saved/loaded from the custom maps directory.
* Fixed legacy map importer.
* Added a --docs flag for OpenRA.Utility for generating trait documentation.

20121019
--------

**Engine:**

* Add --transpose option to Utility
* Allow --transpose to do multiple operations in one pass
* Added category headers in editor (RA temperate theme only)
* Added selection tool in editor for use with copy-pasting terrain
* Added tilesetbuilder2 and fixed it for Dune 2000
* Added tilesetbuilder command line
* Added tileset extractor
* Upgraded Visual Studio solution to 2010
* Tons of performance improvements
* Prevent too many instances of a single sound playing at once
* Order results from FindByTilesInCircle by distance
* Added new data types for cell and pixel coordinate pistion/vectors
* Fixed issue where port in direct connect was dumped to default by force
* Fixed pathfinding for units heading in opposite directions to prevent pathing deadlocks
* Fixed volume and scrollspeed being different from their saved scale at game start

**All Mods:**

* Added basic dedicated server support
* Added UPnP support for multiplayer
* Added option to pause the game (F3 key)
* Added SimpleTeleport for non-chrono jumps for mission scripting
* Added WaitFor(predicate) for mission scripting
* Added support for mission objectives
* Added indicator to show who is admin of a lobby
* Added map size label to map chooser
* Added support to set up player required slots for maps
* Added hover behavior for all units. Give a unit a nonzero Altitude: in its Mobile: block and the WithShadow: trait to make it hover
* Allow building speed to be set by CustomSellValue trait
* Bots are forcefully removed from maps which do not allow them
* Ignore spectators for lobby readiness check
* Added CloakInfo.UncloakOnMove option
* Made UnloadCargo.unloadAll configurable, using all by default
* Support targetlines for defenses
* Setting for Capturable trait to waste engineer after capturing a building or not
* Fixed unloading of infantry from cargo vehicles to be spread out instead of one subcell
* Fixed crates not being picked up when dropped on a unit
* Fixed being able to repair when eliminated
* Fixed spectator chat not using contrast
* Fixed crash cycling stances while a unit dies
* Fixed crash spawning corpse for actor which has already been destroyed
* Fixed filtering of passengers to show with RenderCargo
* Fixed incorrect working "locks" when capture/sell building races happened
* Fixed radar click position
* Fixed shift-tab keyboard shortcut in build palette
* Added mouse-wheel support for flipping tabs in build palette
* Fixed notable issues when trying to play FMVs

*Harvesters:*

* No longer block each other during low-ore contention and wait for a random amount of time to search for more resources.
* Refineries show which harvesters are linked by holding down the ALT key.
* Fixed harvesters for AI to search the entire map when no more resources nearby
* Made search radius configurable for both initial search from refinery, and search from harvest location
* Harvesters will return to ordered-to location if told to harvest a specific cell while full after delivery instead of the last successfully harvested cell which may be far away

**Red Alert:**

* Added two missions - Allies01 (single player) and Allies02 (co op)
* Added new tiles for use in the Temperate theatre, made by Harrison
* Added new crashed helicopter SHPS
* Added Hospital & Bio Lab yaml definitions
* Reenabled PrimaryBuilding support for airfield and helipads
* Fixed chrono not killing passengers on return
* Fixed missing chrono effects on unit return
* Fixed tesla coil ignoring weapon offset
* Fixed some HackyAI issues, such as having a tank husk fetish
* Fixed some incorrect/missing music strings in music.yaml
* Fixed broken Install from CD code
* Fixed another zombie aircraft bug
* Fixed ReturnToBase causing a crash when you had no airfields available (but an ally did)
* Added map: Ice Woods (Tirili)
* Added map: Nishnekolymsk (Tirili)
* Added map: Bomber John (Holloweye)
* Added map: Bloody Delta (Holloweye)
* Added map: Room-Warzone (Sunny_S)
* Added map: Chaos Canyon (Nukem)
* Added map: Forest Path (Gnx)
* Updated map: Free Coasts (Ihptru)
* Replaced map Baywatch with Hasselhoff (Nukem/Zypres)

*Balance (General):*

* Added a heal crate (heals all of your units on map, rare occurrence)
* Removed nuke crate
* Nuke was made a lot more powerful
* Nuclear explosions now destroy ore
* Repair cost for units is always at least 1 per tick
* Radar Dome cost increased from 1400 to 1600
* Service Depot cost increased from 1000 to 1200
* War Factory armor type changed from Heavy to Wood
* Sam Site/AA Guns will no longer shoot at crashing aircraft
* Barrel explosions are now more deadly, and chain explosions explode with a delay
* Churches made garrisonable by Sniper infantry

*Balance (Allies):*

* Added Chronotank - tank that can "jump" within range of itself
* Tanya - Colt45 attack range increased from 5.75 to 7
* Transport Heli - Cost lowered from 1200 to 900, increased hp, increased cargo count to 8
* AA Gun cost increased from 600 to 800
* Helipad cost increased from 300 to 500

*Balance (Soviet):*

* Added Sniper - cloaked infantry with HoldFire stance by default
* Added Volkov - elite unit meant to replace Tanya
* Added Demo Truck - armed with a lower damage nuke
* Mammoth Tank self heal now goes up to 80% health
* Mammoth Tank turret rotation was slowed down
* Mammoth Tank tusk rate of turn was doubled
* Tesla Tank cost lowered from 1500 to 1350
* Airfield armor changed from Heavy to Wood
* Airfield cost increased from 300 to 500
* Iron Curtain duration increased from 10 to 15 seconds, and can't use on enemy units

**C&C:**

* Added A10 crash site SHP to terrain (via Nyerguds)
* Re-added the Snow tileset (via Nyerguds)
* Sonic Tank moved to end of build menu
* Fixed structure build menu orders in general
* Fixed Biolab did providing Visceriod after being captured
* Fixed tooltips not showing on the build menu
* Do not shade possible build items in CNC if something else is building

*Balance:*

* Tank shells do 100% vs armor again, turret buffed
* MRLS issues fixed

**Dune 2000:**

* Added Dune 2000!

20120603
--------

**Engine:**

* General performance improvements
* Health.MaxHP is no longer read-only
* #Comments can be used at end of any lines in yaml files
* Better error messages for duplicate yaml fields
* Fixed RenderCargo support for relative altitude
* Both Mods:
* Add banlist setting (Server: Ban: IP1, IP2, IP3)
* Missiles lose guidance and run out of remaining fuel if the target dies
* Red Alert:
* Added setting to change CashTick sound frequency when producting structures
* Re-added camo pillbox for Allies to be garissonable and stealthed
* Change cargo ownership if capturing actors with cargo
* Fixed spy resetting exploration if infiltrated enemy had GPS
* Cannot capture building if yourself or ally is already capturing it
* Barrels are no longer capturable/sellable
* Minor AI improvements

**C&C:**

* Exposed option to toggle shellmap
* MRLS cost increased to 1200
* APC gun damage increased
* Several building hitpoints increase/decreased
* Several units movement speed adjusted
* Landed helicopters made targetable by units
* Mammoth Tank has an 8 second cooldown before regenerating hp
* Add new Chemball explosion
* Re-ordered build menu
* Production hotkeys changed from YUIOP to QWERT
* Fix crash loading yaml for ArtilleryShell.ContrailLength

20120504
--------

**Engine:**
* General performance improvements
* Added a setting to change sound engine, Sound:Engine: AL ("AL" uses OpenAL, "Null" gives no sound)
* Both Mods:
* Warn lobby when a client joins with DEV_VERSION
* Produced units attack-move to their rallypoint
* New CloakPaletteEffect trait to add shimmer effect to cloaked units
* Cargo trait allows for initial passengers when units are built
* Buildings now take 10 seconds to be captured
* Capture time length is adjustable
* Custom starting units can be used for each faction
* Main menu no longer vanishes after a lobby disconnect
* Fixed crash selling/capturing buildings simultaneously
* Fixed crash in StartGame if there were unvalidated connections
* Improved error messages given with bad MiniYaml indentations

**Red Alert:**

* Added Gap Generator to Allies
* Tanya made exclusive to Allies
* Artillery explode chance lowered to 75%
* Flamethrower has new flame art
* Pillbox includes a garrisoned riflemen when built, and other infantry can garrison the structure
* Camo pillbox removed
* Normal AI removed
* Added map: Tainted Peak (Nukem)
* Removed maps: Daejeon, Mjolnir, No Fly Zone
* Fixed bug letting passengers shoot from transports

*Added Spy to Allies*

* Infiltrates refinery to steal 50% of players cash, minimum $500
* Infiltrates radar dome to reset exploration for enemy team
* Can assassinate enemy units with force-fire

*New AI: Rommel and Zhukov*

* Rommel is a modified Hard AI focusing on artillery and V2, and few light vehicles
* Zhukov is a turtle, but sends large attacks with artillery and V2

**C&C:**

* A10s speed increased, Napalm Drop damage increased
* Chinooks now carry up to 10 passengers
* Sight of all infantry increased by 1
* Chem Warrior/Flamethrower/Grenadier damage vs certain armor types increased
* Chem Warrior will walk through tiberium instead of pathing around it
* Artillery attack range doubled
* Guard Tower attack range decreased by 1
* MCV and Construction Yard sight increased
* Construction Yard armor type changed to Heavy from Wood
* Harvester armor type changed to Heavy from Light
* Proability of SpawnVisceriod from 10% to 2%
* Reduced damage and size of Grenadier death explosions
* Units do not attack buildings when attack-moving or idle, exception made for defensive structures
* Lots of AI changes
* Removed nuke crate, hide-map crate
* Fixed crash viewing replays
* Fixed radar not being shown during replay

20120315
--------

**Engine:**
* General performance improvements
* Added setting for direct connection on game launch (Game:ConnectTo: ip:port)
* Added setting to limit framerate via startup argument (Graphics:CapFrameRate: false)
* Added owner chooser for new actors in the editor
* Added actor info panel in the editor (doubleclick)
* Fixed minimap export breaking subsequent actions in the editor
* Fixed writing of empty replays
* Fixed issue with LaserZap widths (obelisk shots)

**Both Mods:**

* Always allow buildings to be repaired (removed dependency on Construction Yard)
* Added a new Defend stance for units
* Added base under attack notification
* Spacebar focuses viewport to last under attack notification
* Ctrl-Shift-Numkey groups units into existing group
* Helicopters now bob slightly in flight
* Replaced the server browser with a new and awesome one
* Server lobbies upon creation use the previously played map
* Made SpawnMPUnits' initial unit configurable
* Fixed infantry squish sounds not being positioned
* Fixed actor priority not being correct for doubleclick
* Fixed poor stance switching detection
* Semi-fixed naval units repairing from anywhere on map

*Bots:*

* Repair their own buildings
* Maintain a level of aggro on enemy units
* Moved some bot configuration into system.yaml
* Fixed being unable to set rallypoints for production buildings

**Red Alert:**

* Fixed crash which occurred when playing an online game with Hard AI
* Fixed planes stacking more than 1 per airfield
* Fixed planes being unable to rearm at airfield
* Improved logic for sending planes and helicopters back to base
* Fixed infantry not able to walk over anti-tank mines, and vice versa
* Fixed pointless reload of shellmap when disconnecting from lobby
* Added a setting to toggle shellmap
* Changed team color chooser to match C&C's
* New Map: Bombardment Islands (Sprog)
* New Map: Engagement (Nukem)
* New Map: Man to Man (Nukem)
* New Map: Breaking Point (Nukem)
* New Map: Asymetric Battle (Seru)
* New Map: Temperal (Blarget2)
* New Map: Ares National Park (Wuschel)
* New Map: Poseidon (Wuschel)
* New Map: Apollo (Wuschel)
* Removed Maps: Paramount, Pandemonium, Bavarian Redux

*Balance:*

* MiG fires in bursts of 2 instead of 4, and damage per missile increased
* Longbow fires in bursts of 2 instead of 1
* Submarines are set to HoldFire stance by default
* Mammoth Tank hp regeneration altered - 25hp per second, after 10 seconds since last unit damage
* Tesla Tank cost decreased and armor increased
* Flamethrower now only requires Flame Turret to be built
* Minelayer (Anti-Tank) mine count reduced from 5 to 3

**C&C:**

* Changed the bot spawn chooser to match RA's
* Reduced delay of tooltips
* Fixed a lobby crash when players joined

*Balance:*

* Stealth Tanks are set to HoldFire stance by default

20111013
--------

**Engine:**

* Fixed broken client IDs if players drop before the game starts
* Converted FileExtractor into --extract cmdlet for Utility.
* Added --transparent option to --png cmdlet in Utility.
* Fixed shortcut description on Linux
* Fixed launcher crashes on Mac
* Removed obsolete SequenceEditor tool
* Added --tmp-png cmdlet in Utility, to convert terrain to PNG.

**Both Mods:**

* Allow building repair by allies
* Use player color to show who is repairing a building
* Only units/structures being built or queued are shaded in the production palette
* Aircraft smoke is no longer visible under fog
* Added a Show Grid option to the Map Editor
* Added multitap support - double clicking a unit selects all units of the same type on screen
* Changed map choosers to be a filterable grid of maps
* Added internal machinery for IFV-style units

**Red Alert:**

* Added naval transport
* Added an indicator over powered down buildings
* Aircraft crashing into water now use large_splash
* Destroyer now requires Radar Dome
* Increased cost of Shipyard and Sub Pen
* Fixed a crash when sending aircraft back to base
* Husks no longer interfere with selection
* Added more options for bots in game lobby
* Changed AI behavior -- now has Easy/Normal/Hard difficulty
* Increased range of FTUR by 1
* Reduced cost of MEDI from 500 to 300
* Reduced cost of SHOK from 800 to 500
* Heavy vehicles (Tanks, Harvesters, MCV) now crush infantry
* New map: Classic DropZone (Holloweye)
* New map: DropZone Battle of Tikiaki (Knivesron)
* New map: DropZone W (Riderr3)
* New map: Seven Stairs (Tirili)
* New map: Contact (Nukem)
* New map: Encounter (Nukem)
* New map: Mass Confliction (Nukem)
* New map: Calm before the Storm (Nukem)
* New map: Baywatch (Nukem)
* New map: Winter Warzone (Nukem)
* New map: Paramount (Nukem)
* New map: Doubles (Nukem)
* New map: Hectic (Nukem)
* New map: Pandemonium (Nukem)
* New map: Chokepoint (Nukem)
* New map: HotZone (Nukem)
* New map: No Fly Zone (RAGEQUIT)
* New map: Strip Mine (RAGEQUIT)
* New map: Doughnut Hole (RAGEQUIT)
* New map: Vegetation (hamb/Chris Forbes)
* New map: Arctic Triangle Affair (Bellator)
* New map: Mad Scramble (Bellator)
* New map: Free Coasts (Ihptru)
* New map: Battle Lake (Bellator)

**C&C:**

* Slightly increased Tiberium growth rate
* Increased harvester unload time
* Reduced Tiberium value by 20%
* Changed FTNK armor type to Light
* Fixed tank squish animations to show properly
* New map: Tiberium Oasis (Bellator)

20110906
--------

**Engine:**
* Fixed compile failures under Windows
* Improved platform detection
* Modding support for custom fonts
* Video memory leaks fixed
* Improved error messages for unsupported graphics cards
* Improved support for Intel graphics cards
* Fixed incorrect resolution under some Linux systems
* Write graphics.log on all graphics-related errors
* Significant general performance improvements
* Fix crashes when joining a game with no free player slots
* Bots players are named after their AI type and pick better random colors
* Map support for enforcing team and spawn choice
* Fix resource-clearing weapons breaking custom terrain types (bridges)
* Added a "Pixel double" mode to draw the world at 2x zoom.
* Fixed broken mounting of map packages
* Fixed crashes when loading broken maps
* Fixed units being left alive but stranded on destroyed bridges
* Fixed husks being created on water
* Fixed AttackMove trying to send orders to units owned by others
* Made LaserZap more flexible for modders

**Both C&C and Red Alert:**

* Fixed desync when a player surrenders
* Fixed installing from CD
* Changed shortcut for adding units to groups changed from ctrl->cmd on OSX to avoid conflicting with Spaces
* Fixed Tooltips for spectators
* Fixed cashticks when selling walls
* Fixed show explosions when walls are sold
* Fixed veteran units not repairing correctly at service depots
* Fixed Rally-point color when a building is captured
* Fixed selection box dragging behind ui elements
* Added Mod support for passengers that take multiple slots
* Added Mod support for custom tesla zap effects
* Fixed desync when a support aircraft is killed after completing its task
* Fixed bugs with selling refineries
* Fixed superweapons being fired from disabled structures when multiple are available
* Added "Mission Accomplished" / "Mission Failed" notifications when you win or lose a multiplayer game
* Fixed husks jumping to the middle of a cell when a unit dies
* Fixed decloak sound never being used
* Improved HackyAI power management

*Added Hotkey support:*

* escape to toggle ingame menu
* escape to go up a level in menus / cancel prompts
* return to confirm prompts

**C&C:**

* Completely overhauled UI
* Added support for installing from original game disks
* Added support for installing music from original game disks
* Added support for Covert Ops music tracks
* Added Skirmish mode (creates a local game against bots)
* Added Configurable bot race/team/spawns
* Fixed Rocket Launcher turret raising/lowering when attacking
* Added muzzle flashes to Guard Tower / SAM site
* Fixed firing offsets on all units and structures
* Fixed Ion Cannon cursor
* Fixed Apache artwork
* Fixed uncapturable oil derricks
* Added capturable Biolab tech structure: allows you build viceroids
* All vehicles leave husks on death
* Server/Skirmish creation selects the last played map by default
* New animations for cloak and reveal map crates (from C&C Sole Survivor)
* Added 8 new maps by Petrenko
* Tweaked most existing maps
* Removed East vs West 2 map
* Fixed Harvester/Refinery docking animation beneath the fog of war
* Improved Obelisk laser effect
* Added a blue pip for harvested blue tiberium
* Changed the Refinery tower lights to indicate the amount of stored tiberium
* Fixed an exploit with Nod airfields on the right side of the map
* Fixed bot color being saved as player color in lobby

**Balance changes:**

* Refinery footprint changed, price decreased to $1500
* Flame tank explodes on death, damage reduced by 40%
* Stealth Tank damage increased, speed decreased
* Rocket Launcher now fires 6 rockets, loses AA
* Orca / Apache weapons reworked. Both now have limited volleys, but reload in the air. Both can attack other air units
* APC weapons reworked. Now has a turret, but can attack air units only
* Artillery given back to Nod
* SSM launcher removed from Nod
* Concrete walls require vehicle production to build
* MCV, Harvester, Engineer can no longer level up (via crates)
* MCV can no longer receive Cloak crates
* Advanced Guard Tower range increased
* SAM Site range decreased
* Bridge HP halved
* Infantry tiberium avoidance factor increased by 5x
* Decrease tiberium damage to infantry
* Rebalanced tiberium value / harvester capacity / harvesting speed
* Reduced Grenadier death damage
* Mammoth tank regen rate halved, Missile reload rate decreased
* Building repair speed, price doubled
* Recon Bike damage increased 16%
* Infantry can be crushed by tanks
* Removed build area radius around tech structures

**Red Alert:**

* Fixed firing offsets on Flame trooper / Tesla trooper / Telsa tank / Tesla coil / Flame turret
* Fixed bounties using incorrect unit value
* Fixed parachute offsets
* Added muzzle flashes to Pillbox / Camo Pillbox / SAM Site
* Fixed map reveal when an ally is granted GPS
* Added 16 new maps by buddha, hamb, seru
* Fixed bounties of $0 displaying
* Removed 3 obsolete maps
* Fixed Minelayers not entering the Service Depot properly
* Fixed Hind, Yak weapons being blocked by walls
* Fixed phantom radar bin on subsequent games
* Added new Oil Derrick artwork
* Added support for Counterstrike & Aftermath music tracks
* Added player color to diplomacy panel
* Added capturable oil refinery tech structure
* Added new harvester artwork for half-empty/empty states
* Added new MCV husk artwork
* Fixed spy disguise not working
* Fixed hellfire missiles splashing back against helicopters
* Fixed animation speed for Grenadier idle animations
* Removed Lock Teams option
* Fixed cursor while dragging selection box
* Fixed accidental order issuing while dragging selection box
* Fixed lobby "kick" buttons

**Balance changes:**

* Medic cost reduced to $500
* Mines are visible to friendlies and spectators
* Friendly units don't trigger mines
* Increased reload rate for aircraft
* Missile sub submerge delay doubled, damage decreased by 25%
* Longbow now requires Allied Tech Center
* Reduced wall health
* Increased cruiser accuracy
* Increased Longbow missile speed by 50%
* Increased SAM Site rate of fire

**Utility:**

* Fixed --png mode for converting shp -> png

**Editor:**

* Fixed actor rendering on OSX / Linux
* Fixed crash relating to incorrect mix file location

20110511
--------

**Engine:**

* Fix hotkeys firing on both key down and key up
* Allow C4 delay to be configurable
* Text field support for home and end keys
* Fix world actor being owned by Creeps player (causing Neutral to be hostile) on new maps
* Include gpu vendor string in graphics.log for unsupported cards
* Fix crash with some aud files
* Fix a rare crash when a repairing building is killed
* Improvements to HackyAI
* Generalize capture logic to work for any actor types
* Support RA2-style missile trails
* Fix helicopters failing to attack targets in some situations
* Fix 'exploit detected' when using hotkeys on another players units
* Relinquish spawn point in the game lobby when entering a spectator slot
* Fix maps with >8 spawnpoints in the game lobby
* Yaml loader crashes correctly when trying to inherit from a nonexistant actor
* Yaml loader crashes correctly when trying to remove a nonexistant trait
* Modding support for multiple player palettes
* Fix several crashes when installing packages
* Many other general engine improvements

**C&C:**

* Fix Viceroid target-scan radius
* Fix map-placed SAM-sites not being able to attack
* Commando voice clip when built
* Commando voice clip after kills

**RA:**

* New unit: Supply truck for donating funds to another player
* Pilots (sometimes) parachute from shot down planes
* Bounties on killed units
* Use RA2 style missile trails
* New GPS logic
* New map: Pressure by seru

**Packaging:**

* Utility writes a log to support dir when crashing
* Support for Ubuntu 11.04
* Fix osx crash when run from a path with spaces

20110320
--------

**Engine:**
* Display range circles when placing defenses
* Support a hostile creeps player for viceroids / dinosaurs / ants / etc
* General refactoring and performance fixes
* Stop/Scatter/Deploy orders give audio feedback
* "Allow cheats" option moved into the game lobby, visible to all players
* "Build anywhere" developer mode option
* Improved pathfinding when collecting crates or crushing walls.
* Refactor idle / prone infantry animations
* Improve missile trail effects
* Actors without health are not considered as dead
* Health bars show recent damage as it is inflicted
* Production structures and special powers show selection bars showing progress
* Mouseover units to display healthbars etc
* Fix shroud glitch when units exit transports
* Fix bots jamming up their production structures
* Direct connect will assume port 1234 if none is given
* Chrome image mapping definitions changed from xml to yaml
* Water explosion animations are not used for airborne explosions over water
* Fix rendering of very large maps
* Report GPU memory usage to debug.log
* Massive improvements in repeated allocation / deallocation of memory
* Fixed a desync with repairing buildings
* Fixed a desync with aircraft (it now crashes deterministically instead)
* Fixed a desync with KOTH maps
* Fixed a bug where a slot is shown as closed when it contains a bot
* Fix crash when spawning map actors owned by a nonexisting player
* Fix crash when changing mod while playing music
* Fix crash with perf graph
* Fix crash in replay viewer if replays directory doesn't exist
* Fix crash when selling civilian buildings
* Fix crashes caused by blank game title / direct connect server textfields
* Oil derricks, harvester unloading, selling structures shows cash indicator
* Prerequisites system refactoring to allow non-building prerequisites
* Fix shift+tab not cycling the build tabs
* Fix bogus keyboard input in text fields
* Don't change mods if the same one is selected in the dropdown
* Support for remapping the control group addition modifier (ctrl) to any modifier key
* Fix helicopters flying 1 cell off the right or bottom of the map

**C&C:**

* Viceroids! Infantry killed by tiberium or chem warriors may turn into viceroids
* Fixed death animations
* Blue tiberium damages infantry
* Map-placed SAM sites start closed
* Engineers capturing enemy buildings gives enemy tech
* Buildings emit minigunners and engineers when sold (no more technicians / civilians)
* Civilians panic when attacked
* Fix a rare crash with harvester docking
* Fix a rare crash with stealth tank
* New Map: East vs West 3 by pchote
* Removed Maps: Wargames, Yellowstone II
* Oil Derricks have a small sight range
* Apaches have a muzzleflash

**RA:**

* Service depots repair units faster
* Fix crash when telling a minelayer to create an empty minefield
* Fixed interior tileset boxes
* New Map: Styrian Mountains by ReFlex
* New Map: Convergence by Arcturus
* Updated Map: Seaside by nudalz
* Longbow ammo increased from 6 to 8, description fixed
* Hind cost decreased from 1500 to 1000, hp increased from 100 to 150, range decreased from 12 to 10
* Service depot cost increased to from 700 to 1000
* Radar dome cost increased from 1000 to 1400
* Artillery now requires war factor and radar dome, inaccuracy decreased from 80 to 40
* APC moved from Allies to Soviets, hp increased from 200 to 300, price increased from 800 to 850
* Medium / Heavy / Mammoth tanks now require service depot to build
* Heavy tank cost reduced from 1200 to 1150
* Flame turret rate of fire increased from 45 to 65, fires 2 bursts
* AA guns, flak trucks can now fire over walls
* Jeeps can carry a single passenger
* Base defenses no longer provide ground control
* Vehicle speed on clear ground increased, speed on ore reduced
* Grenadiers have a 50% chance of exploding when killed
* Spys are ignored by enemy units when disguised, tooltips show as disguised unit
* Fix crates being paradropped inside trees, buildings
* Production hotkey for flame turret changed to t, tesla coil to u
* Disguised spys now appear correctly on radar and tooltips
* Fix GPS behavior when alliances change.
* Aircraft now fly to a target location and circle instead of returning to base
* Aircraft no longer fly off the map if their Airfield is destroyed

**Editor:**

* New map format (version 5). Maps < Version 4 are no longer supported by the editor or game.
* Waypoints and MP start locations are now actors
* Importing C&C/RA maps fixed
* New png loader to support future tools
* Editor uses the correct icon under mono
* Editor only saves non-default values for PlayerReferences in map files
* Default player colours has been returned to neutral grey.
* Maps can be loaded from the commandline
* Option to show actor names
* Support for veteran / elite actors to be defined in the map yaml

**Packaging:**

* Rename .deb package to use debian naming conventions
* Improve linux package installation / elevation prompts (uses zenity, require mono >= 2.6.7)
* Fix package installation crash on windows XP
* Windowed mode now launches in the center of the screen under Windows

20110207
--------

**Engine:**
* Informative drop messages - user is notified of kick vs game has started vs server unavailable
* Fixed render errors with the build palette on the first game tick
* Improved sync check performance
* Shp writing capabilities for mod tools
* Fixed desync due to floating point calculations in unit facing
* Fixed idle animations
* Removed launchers on all platforms
* Asset download/install is now performed ingame
* Mod selector is now available from the main menu
* Fixed `lock teams' checkbox
* Lots of misc. engine refactoring
* Fixed exploit allowing stance changes when teams are locked
* Fix crash when capturing last enemy silo
* Fix units continuing to attack a building after it has been captured
* Fix floating point issues with missiles (manifests as broken torpedos in ra)
* Fix location calculation for flying units (manifests as invincible helicopters in cnc)
* Infantry stack 5-to-a-cell like the original games
* Craters and scorches smoke for a limited time
* Added a scatter key (bound to `x')

**C&C:**

* Fixed commando c4
* Fixed Airfield production notification ("Reinforcements have arrived")
* Fixed palette bugs with Oil Derricks and walls
* Fixed tech tree bugs after capturing enemy productions structures
* "Repairing" eva
* Proper "pop up" SAM sites. Closed SAMs receive a 50% armor bonus.
* SAM sites require power to operate
* Advanced Guard Tower requires power to operate
* Support structures no longer grant build radius
* Lower Barracks/Hand health
* Increase Weapons Factory health
* Increase rocket bike damage
* New Map: Crossing the Rubicon (Arcturus)

**RA:**

* Game assets can be installed from one of the Red Alert cds
* "Repairing" eva
* GPS is now shared between allies
* Submarines are no longer visible to everyone
* Fixed paradrop flare, spyplane from capturing KOTH points
* New Map: Nuclear Winter (nudalz)
* New Map: Seaside (nudalz)

**Editor:**

* Ability to switch mods after launch
* Refactor hardcoded tools into a generic interface

20110109
--------

**Launchers:**

* New GTK based launcher for linux.
* Mod version, version check, and MOTD moved from the main menu into the launchers.
* Fixes for non-standard mono installations under OSX.
* Fixes for filepaths with spaces under OSX.

**Map Editor / Maps:**

* Fixed crash when using floodfill.
* New map format (version 4). Open and resave maps with the editor to upgrade them.
* Added support for compressed (.oramap or .zip) maps.
* Removed .uid files from maps -- compute the hash on demand now.

**General:**

* Mod versions are checked when joining a server. Clients with a different game version / wrong mods will not be able to join.
* Added 'Stop' command on 'S'.
* Stop units from autotargeting walls.
* Added different pip colour for gems vs ore.
* Fixed several exploits in support powers.
* Continue to show selected units when firing special powers.
* Fixed palette effects (nuke, chronoshift) being applied to fog / shroud.
* Added a replay viewer.
* Fixed building previews being rendered below bridges.
* Forced the AI to leave gaps between its buildings.
* Fixed captured buildings still drawing power from the original owner.
* Fixed various crashes in the editor when trying to make a new map.
* Support multiple bot types; added another bot difficulty.
* Removed option to not save syncreports.
* Fixed desync related to aircraft.
* Fixed sync not being checked on World traits.
* Pick a random available door on production structures with more than one (barracks, subpens, etc).
* Fixed some rare Harvester-related crashes.
* Added labels to the perf graph.
* Locked teams by default.
* Fixed "No games found" not being displayed when there was an in-progress (hidden) game detected.
* Added support for multiple shellmaps. Chooses randomly.
* Fixed dropdowns possibly getting stuck open when the host force-starts the game.
* Improved scrollpanels - added scrollbars and mousewheel support.
* Fixed potential desyncs in building refund calculation and unit repair.
* Added black outline to text drawn over the world, so it can be seen in all cases.
* Many performance improvements.

**C&C:**

* Fixed footprint of ATWR.
* Improved harvester docking.
* Made Oil Derricks capturable.
* Fixed nuke detonation sound.

**RA:**

* Fixed Tanya not having the correct pip color.
* Fixed helicopters spawning in the wrong place.
* Fixed Spy-related crashes when disguising as civilians.
* Allow using C4 on friendly buildings.
* Improved harvester docking.
* Added proper shareable/revokable GPS.
* Nerf 1tnk hard.
* Increase cost of 2tnk slightly, but increase its HP too.
* Require power to operate SAM sites.
* Fixed missing tooltips for SHOK and TTNK.
* Fixed chronoshift power requiring two clicks to cancel.
* Fixed desync related to chronoshift.
* Fixed bogus bottom-left spawnpoint on Central Conflict.
* Production tabs with an item ready now light up yellow.
* Fixed crash when a WEAP is half-destroyed before it finishes deploying.

20101202
--------

**General:**
* New launcher for Windows and OS X (Linux coming in a later release) for downloading and installing mods, and launching the game.
* Disable Surrender button when you win or lose.
* Fix Minimap orders outside viewport.
* Render building previews when placing a structure.
* Buttons offset their contents when pressed.
* Dropdown listboxes in the game lobby and diplomacy panel.
* Allow moving the cursor and editing anywhere in textfields.
* Don't render things outside the map.
* Render selection boxes / health bars, target lines above everything else
* Show "cannot move here" cursor when mousing over invalid terrain under the fog, or outside the map.
* Remove move flashes (they are obsoleted by target lines).
* Buildings are always visible under fog.
* Captured refineries no longer give cash to the original owner.
* New rally point artwork.
* Fix broken airstrike / parabomb special powers.
* Fix diplomacy cycling shroud exploit.
* Change the .rpm package to target Fedora.
* Fixed idle animations

**RA:**

* Added "A Path Beyond" map
* Fix crash when selling iron curtained buildings.
* Don't stack multiple Invuln render effect on an actor.
* Fix exploit in Iron Curtain, Chronosphere, Nuke.
* Fix paradrop flare remaining forever if drop plane is killed.
* Area of effect Iron Curtain.
* Area of effect Chronoshift.
* Remove sandbag in water of "Equal Opportunity" map.
* Allow chronoshifted and paradropped units to collect crates.
* Fixed medic crash.
* Removed end of game crash.
* Fix dog attack.
* Missile silo requires power but can be powered down.
* Fix shellmap low power and invalid gap generator position.
* Removed Naval Transport until it's cargo capabilities are fixed

**CNC:**

* Fix exploit in Ion Cannon, Nuke.
* Add some basic scripting to the shellmap.
* Fix invulnerable stealth tanks.
* Oil derricks spurt fire when killed.
* New load screen (unfinished).
* Fix observers.
* Helicopters automatically target enemy units

**Engine:**

* Refactored Orders to use less network bandwidth and remove duplication.
* Dump available extensions to graphics.log when GL Renderer fails to init.
* Fix Makefile constantly rebuilding, and refactor for readability.
* Display soft shroud around edge of map instead of hard border.
* Standardise engine naming of Theatre -> Tileset.
* Refactor map size queries to all use Map.Bounds.
* Move all widget delegate into the RA mod dll.
* Renamed ListBoxWidget -> ScrollPanelWidget.
* Fix ScrollPanelWidget scrolling beyond the start by 1 velocity tick.
* Removed duplication from target lines.
* Extensive refactoring of shroud.
* Refactor Scale trait to a property on Render*.
* Refactor idle behavior

20101121-2
----------

**Bug fixes:**

* Fixed Tesla causing an out of memory exception
* Fixed Tesla animations.
* All players can now see AI players in lobby.
* Weapon factory sell animation now plays correctly.
* Utility app now extracts downloaded content packages properly.
* Fixed helicopters landing in silly places.

**New Features:**

* New default renderer using GLSL instead of CG. Removes the dependency on the CG toolkit and fixes issues with Radeon graphics cards using latest drivers.
* Order queuing with <shift>
* Unlimited power option in dev mode.
* New King of the Hill game mode with two maps: Crossroads and Island Hoppers
* Smoke trails for damaged aircraft.

20101107
--------

* Fix Engineer/Tanya/etc refusing to enter buildings in 2010-11-06.

20101106
--------

**Bug Fixes:**

* Fix crash when hosting a second game.
* Fixed exploit where you could place a building anywhere.
* Fix aircraft, infantry becoming invincible in some circumstances.
* Fix a common aircraft desync.
* Unmuted the shellmap; it's now at 25% volume.

**Balance Changes:**

* reduce cooldown on Chronosphere to 2 minutes (was 4 minutes)
* reduce cooldown on Iron Curtain to 2 minutes (was 6 minutes)
* reduce invulnerable time on Iron Curtain the 30 seconds (was 45 seconds)
* reduce anti-ground damage of rocket soldier to 50 (was 60) and anti-air damage to 40 (was 50)

20101025
--------

* Fix crash in C&C when harvesters return to the refinery (sorry guys)
* Fix crash in both mods when transports unload
* Fix ore/tiberium growth not working correctly
* Fix graphical glitches on screenshake, etc
* Add contrails to RA planes
* Added plane crashes in RA
* Added explosions on impact for all RA aircraft
* Added more scripting to the RA shellmap
* Fix Tesla not doing the correct amount of damage
* Lots of internal cleanup

20101023
--------

**New C&C Maps:**
* Into the River Below (6p)
* Algernon (4p)
* Wargames (4p)
* Yellowstone II (4p)

**Bug Fixes:**

* Client disconnects no longer "double-quit".
* Units can no longer move over certain water tiles.
* Checks for destroyed actors to ensure they don't try to perform actions after death.
* Loose files in mod folders take priority over ones in .mix packages.
* Fixes for syncing in replays.
* Fix Iron Curtain.
* Fixes for units entering a building from the east or south
* MOTD no longer spits out garbage when behind a proxy needing web authentication.

**RA Balance Tweaks:**

* Airfield cost reduced from 1100 to 300
* Yak cost increased from 800 to 1000
* Mig cost increased from 1200 to 2000
* Helipad cost reduced from 1500 to 300
* Longbow cost increased from 1200 to 2000
* Hind cost increased from 1200 to 1500
* Anti-air gun range increased from 6 to 10, spread increased from 3 to 5
* Flack truck range increased from 6 to 8, spread increased from 3 to 5

20101017
--------

* Fix crash when repair indicator was visible, but the building got destroyed or sold
* Fix crash if an actor got destroyed twice (blown up & sold, etc)
* Fix putting units back in BADR and C17.
* Fix C&C crates being invisible
* Fix bogus overlapping of MINE with ore trucks
* Add MCV, napalm, nuke crates to C&C.
* Fix "(dead)" tags in chat
* Mute shellmap combat
* Fix FMV player
* Fix bug in voice system which made it impossible to add extra sides (thanks raminator)
* Fixed bogus Missile Silo cameo from RA
* Fixed engineer goldwrench cursors being reversed
* Add support for actors that give the owner a small flow of cash (to be used with Oil Derricks)
* Make teamchat toggle more flexible
* Fix cloakable units being untargetable while uncloaked (thanks pdovy)
* Fix crash when clicking `repair` with no MCV
* Fix unit crates spawning in inappropriate places
* Updated 'The Sentinel' map
* Add base cycling (backspace) in C&C (it previously worked only in RA)
* Fix planes getting stuck on the edge of the map
* Fix explosions in air being drawn at ground level
* Allow map slots to disallow bots
* Allow map slots to enforce race/color selection
* Replace C&C LST art (thanks, KatzSmile)
* Push HackyAI setup into system.yaml, fix HackyAI for C&C
* Reduce effectiveness of RA GUN vs unarmored
* Improved mod content download infrastructure for Linux
* Nerf C&C Orca slightly
* Nerf speed of C&C bggy/jeep/bike/apc
* Add new C&C 1v1 map: 'Chokepoint' (thanks Tiberian)
* Reduce bandwidth usage in multiplayer (1/2)
* Fix version string showing up twice in bottom-right corner after a game
* Buff arty damage slightly
* Nerf V2 reload slightly
* Add trails to C&C SAM missiles
* Increase speed of most C&C AA missiles
* Reduce power requirement for RA AFLD from 50 to 20

20101013
--------

* Fix crash when ordering a helicopter to move while it was falling out of the sky
* Add blue tiberium
* Fix aircraft not showing up on radar
* Fix canceling of production not quite working (would cancel 2 if one was half-built)
* Fix base-cycling for mac
* Fix leaks between shellmap world and ingame world
* Fix crash when the network connection is lost
* Run the shellmap behind the lobby
* Fix host not being able to teamchat
* Declaring war automatically breaks the alliance in both directions
* Aircraft can attack from their airfields correctly now
* Attack move added ('A' and then left-click)
* Add Tiberian's 'The Sentinel' 1v1 C&C map
* Show the server name in the lobby dialog title
* Random actually means random
* Fix crash when destroying a Refinery with docked harvester
* Add pchote's 'Tundra' 1v1 C&C SNOW! map
* Lots of internal engine improvements

20101009
--------

* Fix 64bit Linux compatibility
* Nerf C&C Attack Bike
* Show mod info in server browser
* Show MOTD in the main menu
* Fixed exploit with selling walls
* Fixed auto-attack not working properly
* Add an example mod, which adds a single unit to RA.
* Fix dogs eating walls
* Fix crash on destroying ore storage buildings
* Fix Obelisk missing moving target
* Ban cloak crates for infantry
* Add nuke "bad" crate
* Prevent aircraft from firing while landed
* Reduce nuke charge time from 13min to 9min
* Reduce parabombs charge time to 1min
* Add support for minimum ranges on weapons
* Add support for excluding specific actor types from picking up certain crates
* FIx silent nukes in RA if they didn't hit a building
* Fix all AI players getting the same color
* Fix AI players getting the same team setting as the host
* Fix AI attacking each other
* Prevent most awful-looking colors
* Remove most of the debug spam for aircraft
* Increase construction yard health (50% in RA, 25% in CNC)
* AI players now build defenses
* AI players no longer attack with medics (e1/e2/e3/1tnk/2tnk/3tnk)
* Much improved order targeting system
* Add crash animations for helicopters
* Nerf Hind chainguns
* Reduce cost of Cruisers from 3.2k to 2.4k
* Fix CNC airdrop planes getting stuck if the Airfield goes away
* Fix phantom voices for dead units in control groups
* Fix dogs sometimes not killing infantry
* Fix scroll jumping if opposite scroll inputs were applied
* Fix bogus targeting lines being drawn to 0,0 sometimes
* Fix VS2010 compatibility
* Fix the game getting screwed up when people leave

20101002
--------
* Fix various crashes
* Fix CNC AI never building anything (it's still crap, but at least it does *something*)
* Added shader fallbacks for Cg-2.1
* Fix editor crashing on File->Open on Windows
* Added scroll speed control (thanks, Gecko)

20100922 through 20100922-4
---------------------------

* Allow queuing of buildings when a building is ready to place
* Change the pathfinder to use integers instead of floating point (fixes desync)
* Create ui widgets on demand instead of at gamestart
* Begin refactoring activity queuing for cleaner code
* Re-enable crates
* Remove desync debug logging
* Fix editor crash
* Fix crash when a building being repaired is killed

20100921 through 20100921-6
---------------------------

* Add yet more logging to search for the packaged build desync

20100920 through 20100920-7
---------------------------
* Fix crash when building cnc weapons factory
* Fix crash when harvester and refinery are killed by the same bullet (eg nuke)
* Move several traits from engine into ra mod
* Fix several editor bugs
* Add a lot more logging to search for the packaged build desync

20100919-2
----------

* Fix crash when un/deploying a damaged mcv

20100919
--------

* Cache the power state of buildings for large performance gains
* Changes to sync logging for large performance gains
* Changes to shroud and ore rendering for large performace gains
* Changes to renderer to fix several z-order bugs
* Fix osx version string
* Rename Repeat -> Loop in the music player
* Fix team selection in the game lobby
* Don't change production tab when selecting enemy structures

20100918-2 through 20100918-4
-----------------------------

* Fix crashes in the map editor
* Include menu and desktop shortcuts to the RPM package
* Add debugging to track down a desync between packaged versions on .net vs packaged versions on mono

20100918
--------

* Fixed lots of crashes
* AI only tries to attack players that exist (and not itself)
* Fixed speed of idle animations
* Fixed exploit with A10 (infinite napalm)
* Fixed exploits with remote building capturing/destroying
* Added ability to change tilesize per-mod
* Fixed delivering ore to an ally's proc
* Fixed dog attacking ground forever (banned)
* Fixed most z-order bugs
* Fixed lots of editor usability problems
* Fixed bogus XML generated by TSB
* Added notification when cheats are used
* Fixed exploit with reverse enter-transport order (didn't check if the passenger was compatible)
* Fixed a bunch of techtree bugs
* Fixed walkability of north rivermouth template in RA.
* Added ability to export minimap as PNG from the editor

20100914
--------

* Infantry idle sequences for ra mod
* Enable music player by default (requires scores.mix to be installed manually)
* Flak truck for soviets in ra mod
* Give dog a selection voice
* Only scroll when the game window is focused
* Fixed cursor/order bugs (includes force-fire c4 on allied structures, harvesting ore under shroud, move orders for aircraft, etc)
* Fixed a collection of crashes related to dead actors
* Fixed broken rpm package
* Create Debian packages

20100910-2
----------

* Fixed attacking helipads
* Deployed more mirrors
* Added idle animations in C&C
* Fixed an issue with the sidebar palette in C&C Desert
* Integrated Jk's C&C Snow theater
* Go back to classic C&C refinery model
* Improve building explosions
* Add nuke flash to C&C
* Fix crash when losing FACT with a building ready to place
* Remove unused MIX files
* Add support for custom armor types
* Adjust bounding boxes on vehicles
* Windows installer prompts to install .NET if you don't have it
* Windows installer remembers previous location for upgrades
* Fix various crashes when refineries going away
* Fix serious performace issue -- Actor leak when failing to spawn units
* Add support for mobile production units
* Remove splash damage from Tiberium
* Fix a crash with actors dying with a projectile in-flight
* Correctly clean up cargo when a transport dies
* Fix client crash when the server disconnects
* Right-clicking on a valid passenger with a transport loads cargo
* Added zoom to editor
* Convert sequences to yaml
* Clean up the mod folders
* Add a shellmap for C&C
* Make pathfinder work with a MobileInfo rather than a live actor
* Add a loadscreen for C&C
* Correctly back up MIX files when upgrading windows installs

20100907
--------

* Changed MiG prerequisites to AFLD+STEK
* Removed KENN, build DOG directly from BARR now
* Chronotank can only teleport when fully charged
* Improved OpenGL error logging
* Fixed targeting of FIX
* Fixed crash when an engineer is trying to repair a building, but it dies/gets sold/etc.
* Added muzzle flashes to Yak and Hind chainguns
* Fixed bounding boxes on some units
* Fixed accuracy of Tesla weapons
* Changed ownership of GUN and GTWR in CNC to both
* Fixed crash on destroying things that have a building reserved
* If ordered to move to an unpathable cell, move somewhere nearby that is pathable instead
* Fixed RPM linux package

20100906-2
----------

* Shows game version in main menu screen for windows and linux

20100906
--------

* Improvements to Render performance
* Improved debugging for performance issues
* "Give Exploration" developer-mode option
* Check for .net framework on windows install
* Allow the viewport to scroll past the map edge to prevent ui from blocking buildings