This is the changelog for the development branch. The changelog for the stable release is [here](Changelog). Archived changelogs from previous releases can be found on the [historical changelogs](Historical-Changelogs) page

Next release
-----------------

**General Improvements**

* Fixed the "select all units" hotkey not working properly. [[#9585](https://github.com/OpenRA/OpenRA/pull/9585)]
* Fixed minimap orders not adhering to the left click control scheme option. [[#9970](https://github.com/OpenRA/OpenRA/pull/9970)]
* Fixed crashes when hovering over the player latency indicator. [[#10068](https://github.com/OpenRA/OpenRA/pull/10068)]
* Fixed collision detection for Missiles and Bullets. [[#10243](https://github.com/OpenRA/OpenRA/pull/10243)]
* Fixed a crash in the aircraft reservation code. [[#9786](https://github.com/OpenRA/OpenRA/pull/9786)]
* Fixed aircraft repulsing even when not being repulsable. [[#9619](https://github.com/OpenRA/OpenRA/pull/9619)]
* Fixed units sometimes not being able to properly move out of minimum weapon range when attacking targets. [[#9802](https://github.com/OpenRA/OpenRA/pull/9802)]
* Fixed some actors not entering the idle mode visually. [[#10141](https://github.com/OpenRA/OpenRA/pull/10141), [#10211](https://github.com/OpenRA/OpenRA/pull/10211), [#10234](https://github.com/OpenRA/OpenRA/pull/10234)]
* Fixed shaders not loading when starting the game with a different working directory. [[#10269](https://github.com/OpenRA/OpenRA/pull/10269)]
* Fixed sprite turrets showing up before the buildanimation finished. [[#10225](https://github.com/OpenRA/OpenRA/pull/10225)]
* Fixed selection priorities for overlapping actors. [[#10011](https://github.com/OpenRA/OpenRA/pull/10011)]
* Fixed counting IRC notifications as unread messages [[#10334](https://github.com/OpenRA/OpenRA/pull/10334)]
* Fixed CPU utilisation when the shellmap is disabled. [[#10089](https://github.com/OpenRA/OpenRA/pull/10089)]
* Fixed corpses being drawn on top of crushing actors. [[#10119](https://github.com/OpenRA/OpenRA/pull/10119)]
* Fixed content download failing on some locales. [[#10375](https://github.com/OpenRA/OpenRA/pull/10375)]
* Fixed missiles not triggering splashes reliably when hitting water. [[#10365](https://github.com/OpenRA/OpenRA/pull/10365)]
* Fixed crashes caused by the global chat. [[#10409](https://github.com/OpenRA/OpenRA/pull/10409)]
* Added the ability to display debug messages to map Lua scripts. [[#9599](https://github.com/OpenRA/OpenRA/pull/9599)]
* Added standard hotkeys for manipulating text in input fields. [[#9582](https://github.com/OpenRA/OpenRA/pull/9582)]
* Added optional target lines for rally points visible to team mates. [[#9994](https://github.com/OpenRA/OpenRA/pull/9994)]
* Added team chat for spectators. [[#9639](https://github.com/OpenRA/OpenRA/pull/9639)]
* Added support for canceling the entire queue with `ctrl` + `cancel`. [[#9595](https://github.com/OpenRA/OpenRA/pull/9595)]
* Added a `Show on Damage` option for health bars. [[#9650](https://github.com/OpenRA/OpenRA/pull/9650)]
* Added an actor name overlay debug option. [[#10078](https://github.com/OpenRA/OpenRA/pull/10078)]
* Added tooltips to the player names in the score screen, showing their location and IP addresses. [[10067](https://github.com/OpenRA/OpenRA/pull/10067)]
* Added a `Mute Audio` checkbox to the audio settings and a corresponding hotkey (`m` by default) for in-game use. [[#10003](https://github.com/OpenRA/OpenRA/pull/10003)]
* Added Z-sorting for effects. [[#10119](https://github.com/OpenRA/OpenRA/pull/10119)]
* Improved UI behaviour when issuing orders to units. [[#10118](https://github.com/OpenRA/OpenRA/pull/10118)]
* Improved in-game performance and memory usage. [[#9627](https://github.com/OpenRA/OpenRA/pull/9627), [#9734](https://github.com/OpenRA/OpenRA/pull/9734), [#9759](https://github.com/openra/openra/pull/9759), [#9763](https://github.com/OpenRA/OpenRA/pull/9763), [#9977](https://github.com/OpenRA/OpenRA/pull/9977), [#10126](https://github.com/OpenRA/OpenRA/pull/10126), [#10189](https://github.com/OpenRA/OpenRA/pull/10189), [#10271](https://github.com/OpenRA/OpenRA/pull/10271), [#10256](https://github.com/OpenRA/OpenRA/pull/10256), [#10272](https://github.com/OpenRA/OpenRA/pull/10272), [#10376](https://github.com/OpenRA/OpenRA/pull/10376), [#10388](https://github.com/OpenRA/OpenRA/pull/10388)]
* Improved Lua scripting API performance. [[#9978](https://github.com/OpenRA/OpenRA/pull/9978)]
* Improved the `GlobalLightingPaletteEffect` performance. [[#10352](https://github.com/OpenRA/OpenRA/pull/10352)]
* Changed the order of options in the observer shroud selector drop down. [[#10297](https://github.com/OpenRA/OpenRA/pull/10297)]
* Removed some unneeded performance sampling. [[#10270](https://github.com/OpenRA/OpenRA/pull/10270)]

**Tiberian Dawn**

* Fixed crash when destroying SAM Sites in GDI06. [[#10061](https://github.com/OpenRA/OpenRA/pull/10061)]
* Fixed inconsistencies in the naming of music tracks. [[#10161](https://github.com/OpenRA/OpenRA/pull/10161)]
* Fixed Nod units in campaign missions having the wrong colour. [[#10255](https://github.com/OpenRA/OpenRA/pull/10255)]
* Added more variation to building explosions. [[#10099](https://github.com/OpenRA/OpenRA/pull/10099)]

**Red Alert**

* Fixed Giant Ants and Zombies not being able to attack diagonally. [[#9809](https://github.com/OpenRA/OpenRA/pull/9809)]
* Fixed vehicle husks not chronoshifting back to their original location. [[#9415](https://github.com/OpenRA/OpenRA/pull/9415)]
* Fixed location of second exit on both allied and soviet barracks. [[#9967](https://github.com/OpenRA/OpenRA/pull/9967)]
* Fixed the tooltip of scientists. [[#10045](https://github.com/OpenRA/OpenRA/pull/10045)]
* Fixed inconsistencies in the naming of music tracks. [[#10161](https://github.com/OpenRA/OpenRA/pull/10161)]
* Fixed a collection of mission issues. [[#10072](https://github.com/OpenRA/OpenRA/pull/10072)]
* Fixed the ore patch locations for map `Keep of the Grass 2` to balance for competitive play. [[#10347](https://github.com/OpenRA/OpenRA/pull/10347)]
* Added difficulty levels to the missions Soviet 6a and 6b. [[#9745](https://github.com/openra/openra/pull/9745)]
* Added more variation to building explosions. [[#9943](https://github.com/OpenRA/OpenRA/pull/9943)]
* Added the scientist to the list of units emerging from certain high-tech structures when they are sold. [[#10048](https://github.com/OpenRA/OpenRA/pull/10048)]
* Added three new maps: `Tabula Rasa`, `Behind The Veil` and `Sidestep`. [[#10320](https://github.com/OpenRA/OpenRA/pull/10320)]
* Changed a couple of dirt patch tiles to allow constructing buildings on them to match the original game. [[#9868](https://github.com/openra/openra/pull/9868)]
* Changed some husk tooltips to be match the names of their corresponding units. [[#9985](https://github.com/OpenRA/OpenRA/pull/9985)]
* Changed balancing:
 * Increased vision and rate of turn (from 4 to 5 and 5 to 7, respectively) of the light tank. [[#10328](https://github.com/OpenRA/OpenRA/pull/10328)]
* Changed the 'Singles' and 'Man to man' multi-player maps to be more balanced. [[#10301](https://github.com/OpenRA/OpenRA/pull/10301), [#10312](https://github.com/OpenRA/OpenRA/pull/10312)]
* Removed unnecessary `ProximityCaptor` definitions from some actor types. [[#10178](https://github.com/OpenRA/OpenRA/pull/10178)]

**Dune 2000**

* Fixed inconsistencies in the naming of music tracks. [[#10161](https://github.com/OpenRA/OpenRA/pull/10161)]
* Fixed the power-up and power-down sounds being reversed. [[#10316](https://github.com/OpenRA/OpenRA/pull/10316)]
* Added the 7000 credits starting cash to the lobby options. [[#9913](https://github.com/OpenRA/OpenRA/pull/9913)]
* Added new single-player mission Atreides 03a. [[#9659](https://github.com/openra/openra/pull/9659), [#10047](https://github.com/OpenRA/OpenRA/pull/10047)]
* Added more variation to building explosions. [[#10099](https://github.com/OpenRA/OpenRA/pull/10099)]
* Added line damage to the sonic tank beam. [[#9357](https://github.com/OpenRA/OpenRA/issues/9357)]
* Added sound effects and movement animations to the Sandworm. [[#10385](https://github.com/OpenRA/OpenRA/pull/10385)]
* Removed dependency on UI artwork from the Red Alert mod. [[#9743](https://github.com/openra/openra/pull/9743)]

**Engine / Modding**

* Fixed AUD files with sample rates other than 22050 Hz being rejected. [[#10289](https://github.com/OpenRA/OpenRA/pull/10289)]
* Fixed `WithVoxelWalkerBody` not animating during turns. [[#9882](https://github.com/OpenRA/OpenRA/pull/9882)]
* Fixed a potential integer overflow in `StoresResources`. [[#9862](https://github.com/OpenRA/OpenRA/pull/9862)]
* Fixed units attacking buildings in progress of being captured by allied units. [[#9854](https://github.com/openra/openra/pull/9854)]
* Fixed `FallToEarth` not being heightmap-aware. [[#10151](https://github.com/OpenRA/OpenRA/pull/10151)]
* Fixed `DeathSounds` not working without `DeathTypes` defined. [[#10156](https://github.com/OpenRA/OpenRA/pull/10156)]
* Fixed trait removal from inherited MiniYAML rules. [[#9710](https://github.com/OpenRA/OpenRA/pull/9710)]
* Fixed voxel shadow geometry position. [[#10203](https://github.com/OpenRA/OpenRA/pull/10203)]
* Fixed off-by-one error that prevented the last frame in a resource sprite from being used. [[#10066](https://github.com/OpenRA/OpenRA/pull/10066)]
* Fixed `AttackPlane` and `ReturnOnIdle` ignoring terrain height. [[#10168](https://github.com/OpenRA/OpenRA/pull/10168)]
* Added an `ActorInit` called `TurretFacings` to set the facing of multiple turrets on actors. [[#9414](https://github.com/openra/openra/pull/9414)]
* Added support for inter-mod dependencies. [[#9463](https://github.com/OpenRA/OpenRA/pull/9463), [#9853](https://github.com/OpenRA/OpenRA/pull/9853)]
* Added support for mod-defined sound loaders. [[#10069](https://github.com/OpenRA/OpenRA/pull/10069)]
* Added support for flipping (mirroring) sprite sequences. [[#9770](https://github.com/OpenRA/OpenRA/pull/9770)]
* Added a Tiberian Sun style radar update line option with configurable color to `RenderDetectionCircle`. [[#9956](https://github.com/OpenRA/OpenRA/pull/9956)]
* Added support for speech variants to CanPowerDown. [[#9605](https://github.com/OpenRA/OpenRA/pull/9605)]
* Added target type support for `CreateEffectWarhead` as well as `TargetTerrain` and `TargetHit` impact types. [[#9890](https://github.com/OpenRA/OpenRA/pull/9890)]
* Added a setting to make the return to origin behavior optional in `Chronoshiftable`. [[#9982](https://github.com/OpenRA/OpenRA/pull/9982)]
* Added support for YAML defined properties in chrome logic modules. [[#9980](https://github.com/OpenRA/OpenRA/pull/9980)]
* Added a `DeployStateInit` for pre-deployment. [[#9501](https://github.com/OpenRA/OpenRA/pull/9501)]
* Added `LineImpactProjectile`. [[#9357](https://github.com/OpenRA/OpenRA/issues/9357)]
* Added per-warhead WarheadDebugOverlay colors. [[#9838](https://github.com/OpenRA/OpenRA/issues/9838)]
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
* Improved documentation of the `Explodes` trait. [[#9942](https://github.com/OpenRA/OpenRA/pull/9942)]
* Improved customization for `LeavesTrails`. [[#10380](https://github.com/OpenRA/OpenRA/pull/10380)]
* Changed the `:` in mod.yaml to `@` to indicate extra info. [#10239](https://github.com/OpenRA/OpenRA/pull/10239)
* Changed low-level OpenGL bindings. [[#10288](https://github.com/OpenRA/OpenRA/pull/10288), [#10299](https://github.com/OpenRA/OpenRA/pull/10299), [#10310](https://github.com/OpenRA/OpenRA/pull/10310)]
* Changed voxel turrets to hide while an actor is deploying or undeploying. [#10222](https://github.com/OpenRA/OpenRA/pull/10222)]
* Renamed the `DeathType` property of the `Explodes` trait to `DeathTypes`. [[#9942](https://github.com/OpenRA/OpenRA/pull/9942)]
* Renamed `WithTurret`, `WithBarrel` and `WithReloadingTurret` to include `Sprite` in the trait name. [[#9541](https://github.com/OpenRA/OpenRA/pull/9541)]
* Replaced RGBA and HSL colour definitions in YAML files with HTML-style hex notation. [[#9324](https://github.com/openra/openra/pull/9324), [#9961](https://github.com/openra/openra/pull/9961), [#10337](https://github.com/OpenRA/OpenRA/pull/10337)]
* Replaced the tags from the `Fake` and `PrimaryBuilding` traits with `WithDecoration`. [[#10216](https://github.com/OpenRA/OpenRA/pull/10216)]
* Removed the `Fake` trait. [[#10216](https://github.com/OpenRA/OpenRA/pull/10216)]
* Removed `DisableMovementOnUpgrade`. Disable `Mobile` instead. [[#9438](https://github.com/OpenRA/OpenRA/pull/9438)]
* Removed the default values of the `RepairBuildings` and `RearmBuildings` properties of the `Airplane` trait. If your mod depends on the previous defaults, be sure to update your YAML rules manually since there is no upgrade rule for this change. [[#10233](https://github.com/OpenRA/OpenRA/pull/10233)]
* Removed deprecated OpenGL rendering features. [[#10249](https://github.com/OpenRA/OpenRA/pull/10249)]
* Removed `TransformOnPassenger`. Use [actor upgrades](https://github.com/OpenRA/OpenRA/wiki/Actor-Upgrades) instead. [[#10252](https://github.com/OpenRA/OpenRA/pull/10252), [#10386](https://github.com/OpenRA/OpenRA/pull/10386)]

**Map Editor**

* Added tooltips for helper actors. [[#10015](https://github.com/OpenRA/OpenRA/pull/10015)]
* Fixed not being able to select actors hiding behind larger actors. [[#9927](https://github.com/OpenRA/OpenRA/pull/9927)]
* Fixed crash when saving into a folder containing a `.` char. [[#10344](https://github.com/OpenRA/OpenRA/pull/10344), [#10362](https://github.com/OpenRA/OpenRA/pull/10362)]

**Packaging**

* Added `make nunit` to the Unix Makefile to run unit tests on the command line. [[#8861](https://github.com/OpenRA/OpenRA/pull/8861), [#10110](https://github.com/OpenRA/OpenRA/pull/10110), [#10326](https://github.com/OpenRA/OpenRA/pull/10326)]
* Changed the preferred NUnit version to 3.0.1 (from 2.6.4). [[#10309](https://github.com/OpenRA/OpenRA/pull/10309), [#10333](https://github.com/OpenRA/OpenRA/pull/10333)]