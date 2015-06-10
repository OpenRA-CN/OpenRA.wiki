This is the changelog for the _upcoming stable release_. The [changelog for the development branch](Changelog (bleed)) can be found separately.  Additionally, changes from earlier releases can be found on the [historical changelogs](https://github.com/OpenRA/OpenRA/wiki/Historical-Changelogs) page.

Next release
------------

**Red Alert**

* Fixed a potential crash when attacking AI harvesters in mission Allies-05a with units that are getting killed quickly in the process. [[#8349](https://github.com/OpenRA/OpenRA/pull/8349)]

**Engine / Modding:**

* Fixed ConYards playing the "place building" animations while still deploying, resulting in a permanent lock of the ConYard. [[#8402](https://github.com/OpenRA/OpenRA/pull/8402)]

playtest-20150531
-----------------

**General Improvements**

* Fixed rendering glitches during the nuke explosion. [[#8240](https://github.com/openra/openra/pull/8240)]
* Fixed transparency breakage on quad and line rendering. [[#8248](https://github.com/openra/openra/pull/8248), [#8289](https://github.com/OpenRA/OpenRA/pull/8289)]
* Fixed a regression where speed modifiers (used in `TakeCover` or `ScaredyCat` traits) were not being applied. [[#8304](https://github.com/OpenRA/OpenRA/pull/8304)]

**Red Alert**

* Fixed tesla zaps being visible under fog [[#8295](https://github.com/OpenRA/OpenRA/pull/8295)]
* Removed Hijackers from the Monster Tank Madness mission. [[#8243](https://github.com/openra/openra/pull/8243)]

**Tiberian Dawn**

* Fixed Nod attacking bridges and other world-owned actors in gdi05b. [[#8271](https://github.com/OpenRA/OpenRA/pull/8271)]
* Fixed issues with capturing production buildings in missions. [[#8243](https://github.com/openra/openra/pull/8243)]
* Fixed fuzzy edges on the gdi05a map. [[#8288](https://github.com/OpenRA/OpenRA/pull/8288)]
* Fixed a missing civilian asset on nod05. [[#8302](https://github.com/OpenRA/OpenRA/pull/8302)]

**Dune 2000**

* Fixed the missing Deathhand Missile explosion effect. [[#8240](https://github.com/openra/openra/pull/8240)]
* Fixed a crash when deviators attack harvesters being picked up by carryalls. [[#8268](https://github.com/OpenRA/OpenRA/pull/8268)]
* Fixed prerequisites of the Stealth Raider to include the Hi-tech Factory. [[#8293](https://github.com/openra/openra/pull/8293)]

playtest-20150524
-----------------

**General Improvements:**

* Fixed assigning hotkeys to special keys such as those found only on international keyboards. [[#7840](https://github.com/openra/openra/pull/7840)]
* Fixed graphical glitches with factory doors. [[#7862](https://github.com/OpenRA/OpenRA/pull/7862)]
* Fixed UI mouse over effects (tooltips, hover) not updating during scrolling. [[#8055](https://github.com/OpenRA/OpenRA/pull/8055), [#8099](https://github.com/openra/openra/pull/8099)]
* Fixed hardware cursors sometimes not working on Windows. [[#8001](https://github.com/openra/openra/pul/8001)]
* Fixed rarely occurring graphical glitches in the main menu. [[#8103](https://github.com/OpenRA/OpenRA/pull/8103)]
* Fixed seldom OpenGL errors crashing the game on startup. [[#8103](https://github.com/OpenRA/OpenRA/pull/8103)]
* Fixed selection voices being played twice when using the numerical hotkeys. [[#8204](https://github.com/OpenRA/OpenRA/pull/8204)]
* Added configurable hotkeys for support powers. [[#7829](https://github.com/OpenRA/OpenRA/pull/7829)]
* Added a dev command called `terrainoverlay` that toggles the terrain geometry visualization. [[#8054](https://github.com/openra/openra/pull/8054)]
* Added a "quick placement" feature that selects a completed building for placement when you select a tab. [[#8021](https://github.com/OpenRA/OpenRA/pull/8021)]
* Added separate tabs for official and custom maps in the map browser. [[#8207](https://github.com/OpenRA/OpenRA/pull/8207), [#8231](https://github.com/OpenRA/OpenRA/pull/8231), [#8235](https://github.com/OpenRA/OpenRA/pull/8235)]
* Added the option to delete custom maps from the map browser. [[#8207](https://github.com/OpenRA/OpenRA/pull/8207)]
* Added the ability to open the map browser even if you are not hosting. [[#8207](https://github.com/OpenRA/OpenRA/pull/8207)]
* Improved "team health bar color" behaviour. [[#7538](https://github.com/OpenRA/OpenRA/pull/7538)]
* Improved the load time of the replay browser. [[#7917](https://github.com/openra/openra/pull/7917), [#8102](https://github.com/OpenRA/OpenRA/pull/8102)]
* Improved performance in general. [[#7847](https://github.com/OpenRA/OpenRA/pull/7847), [#8028](https://github.com/OpenRA/OpenRA/pull/8028), [#8091](https://github.com/OpenRA/OpenRA/pull/8091), [#8193](https://github.com/OpenRA/OpenRA/pull/8193)]
* Changed the `disableshroud` debug option to also enable the minimap display. [[#7908](https://github.com/openra/openra/pull/7908)]
* Changed the radar to use per-tile colours instead of terrain-type colours. [[#8025](https://github.com/openra/openra/pull/8025)]

**Red Alert:**

* Fixed units in the "Survival" missions continuing to carry out scripted orders after being hijacked by the player. [[#8014](https://github.com/openra/openra/pull/8014)]
* Fixed cloaked units being revealed by attack lines when a spy satellite was available. [[#8097](https://github.com/openra/openra/pull/8097)]
* Fixed the tooltip for flares. [[#8215](https://github.com/OpenRA/OpenRA/pull/8215)]
* Fixed parachuted bombs in Fort Lonestar and Survival 02 crashing the game. [[#8220](https://github.com/OpenRA/OpenRA/pull/8220)]
* Improved the AI paratrooper logic to avoid deploying troops within range of naval units. [[#8222](https://github.com/OpenRA/OpenRA/pull/8222)]
* Added "Enemy detected" notification. [[#7849](https://github.com/OpenRA/OpenRA/pull/7849)]
* Added a low power overlay to fake structures [[#8144](https://github.com/OpenRA/OpenRA/pull/8144)]
* Removed the spy's ability to disguise as Attack Dog or Giant Ant. [[#8158](https://github.com/OpenRA/OpenRA/pull/8158)]

**Tiberian Dawn:**

* Fixed flying sequences of the Orca unit to use the correct, forward-swept art. [[#7978](https://github.com/openra/openra/pull/7978)]
* Fixed errors in maps Rogue States, Necessary Illusions and Break of Day. [[#8106](https://github.com/OpenRA/OpenRA/pull/8106)]
* Fixed rank and level-up SHPs. [[#8106](https://github.com/OpenRA/OpenRA/pull/8106)]
* Added missions GDI05b, Nod04a, Nod04b, Nod05, Nod06a and Funpark01. [[#7463](https://github.com/OpenRA/OpenRA/pull/7463), [#7534](https://github.com/OpenRA/OpenRA/pull/7534), [#8048](https://github.com/openra/openra/pull/8048), [#8087](https://github.com/OpenRA/OpenRA/pull/8087), [#8123](https://github.com/openra/openra/pull/8123), [#8085](https://github.com/OpenRA/OpenRA/pull/8085)]
* Added faction description tooltips to the lobby. [[#8150](https://github.com/openra/openra/pull/8150)]
* Added two more phrases to the Commando voice set. [[#8106](https://github.com/OpenRA/OpenRA/pull/8106)]

**Dune 2000:**

* Fixed the spice refinery being rendered twice. [[#7862](https://github.com/OpenRA/OpenRA/pull/7862)]
* Added the sandworm attack sound. [[#8013](https://github.com/openra/openra/pull/8013)]
* Added a missing tile to the tileset. [[#8095](https://github.com/openra/openra/pull/8095)]
* Added a `WithDecorationCarryable` trait and the "pickup" arrow displayed on actors that are waiting for a carryall. [[#8061](https://github.com/OpenRA/OpenRA/pull/8061)]
* Added faction description tooltips to the lobby. [[#8104](https://github.com/OpenRA/OpenRA/pull/8104)]
* Added "Enemy units detected" notification. [[#7849](https://github.com/OpenRA/OpenRA/pull/7849)]
* Added building upgrades and fixed the tech tree. [[#8114](https://github.com/OpenRA/OpenRA/pull/8114)]
* Improved the harvester sand out animation. [[#7979](https://github.com/OpenRA/OpenRA/pull/7979), [#8176](https://github.com/openra/openra/pull/8176)]

**Engine / Modding:**

* Fixed YAML rule inheritance and merging problems especially with trait removals. [[#8000](https://github.com/OpenRA/OpenRA/pull/8000)]
* Fixed voxel rendering traits being unavailable to modders. [[#8164](https://github.com/OpenRA/OpenRA/pull/8164)]
* Fixed idle overlay animations ticking before the make animation completes. [[#8109](https://github.com/OpenRA/OpenRA/pull/8109)]
* Fixed a SystemNotSupportedException caused by third-party mod DLLs on .NET version 4.0 and above. [[#8198](https://github.com/OpenRA/OpenRA/pull/8198), [#8232](https://github.com/OpenRA/OpenRA/pull/8232)]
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
* Added support for permanent SpawnActorPower. [[#8068](https://github.com/OpenRA/OpenRA/pull/8068/)]
* Added support for looping ambient sounds. [[#7871](https://github.com/openra/openra/pull/7871)]
* Added support for reading depth data from TS .tmp files. [[#7968](https://github.com/openra/openra/pull/7968)]
* Added a `WithDecoration` trait for custom actor decorations. [[#8061](https://github.com/OpenRA/OpenRA/pull/8061)]
* Added `Voiced` trait and separated it from `Selectable`. [[#8012](https://github.com/OpenRA/OpenRA/pull/8012)]
* Added `DeathTypes` to `WithDeathAnimation`. [[#8066](https://github.com/OpenRA/OpenRA/pull/8066)]
* Improved `ActorPreview`s to better match the actual in-game appearance of actors. [[#7937](https://github.com/openra/openra/pull/8037)]
* Changed map `Health` initializer to use an integer percentage instead of a floating point multiplier. [[#7475](https://github.com/OpenRA/OpenRA/pull/7475)]
* Changed `ProvidesCustomPrerequisite` trait to `ProvidesPrerequisite`. [[#7805](https://github.com/OpenRA/OpenRA/pull/7805)]
* Changed palette loading so that all palettes will have to be defined on the World actor. Third-party mods will need to take care to move `PlayerColorPalette` and `PlayerHighlightPalette` from `Player` to `World` in their YAML rules. There is no automatic upgrade rule. [[#8125](https://github.com/openra/openra/pull/8125)]
* Replaced hard-coded `Translucency25/50/75` and `SoftAdditive` GL BlendModes with the ability to create palettes with pre-multiplied alpha applied to a base palette. [[#8176](https://github.com/openra/openra/pull/8176)]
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

**Utility and Packaging:**

* Fixed the documentation not showing all traits. [[#8078](https://github.com/OpenRA/OpenRA/pull/8078)]
* Added an [*Appstream*](http://www.freedesktop.org/software/appstream/docs/index.html) metadata file to Linux packages. [[#7938](https://github.com/openra/openra/pull/7938)]
* Added registering file associations for `.orarep` replay files and the `openra://` URL handler for joining servers to packages on all supported operating systems. [[#7933](https://github.com/OpenRA/OpenRA/pull/7933), [#7934](https://github.com/OpenRA/OpenRA/pull/7934), [#8208](https://github.com/OpenRA/OpenRA/pull/8208)]
* Improved dependency fetching, build and packaging scripts. [[#7907](https://github.com/OpenRA/OpenRA/pull/7907), [#7953](https://github.com/OpenRA/OpenRA/pull/7953), [#8083](https://github.com/OpenRA/OpenRA/pull/8083), [#8229](https://github.com/openra/openra/pull/8229)]
* Improved OS X integration. Minimum supported OS X version is now 10.6. [[#7933](https://github.com/OpenRA/OpenRA/pull/7933), [#8037](https://github.com/openra/openra/pull/8037)]
* Removed the `configure` script. Use `make linux-native-dependencies`, `make dependencies` or just `make all` instead. [[#8082](https://github.com/OpenRA/OpenRA/pull/8082), [#8083](https://github.com/OpenRA/OpenRA/pull/8083)]