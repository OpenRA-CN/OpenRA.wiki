This is the **changelog for the development branch**, not the [changelog for the current stable release](https://github.com/OpenRA/OpenRA/wiki/Changelog). Archived changelogs from previous releases can be found on the [historical changelogs](https://github.com/OpenRA/OpenRA/wiki/Historical-Changelogs) page.

**Next + 1**
-------

**General Improvements**
-------
* Fixed no icons appearing on task bar in Windows and re-added error dialog. [[#14435](https://github.com/OpenRA/OpenRA/pull/14435)]
* Fixed helicopters facing the target's center instead of the attacked position. [[#14180](https://github.com/OpenRA/OpenRA/pull/14180)]
* Fixed "Unit Ready" notification playing when a production structure is sold while waiting to produce a blocked unit. [[#14221](https://github.com/OpenRA/OpenRA/pull/14221)]
* Fixed in-game text overlays not changing owner color when owner changed through lua script. [[#14391](https://github.com/OpenRA/OpenRA/pull/14391)]
* Fixed players retaining their team when switching to a spectator in the lobby. [[#14213](https://github.com/OpenRA/OpenRA/pull/14213)]
* Fixed ingame mod switching not working on macOS 10.13. [[#14246](https://github.com/OpenRA/OpenRA/pull/14246)]
* Fixed an issue that could cause the AI to build more structures of certain types than it should. [[#14025](https://github.com/OpenRA/OpenRA/pull/14025)]
* Fixed editor crashing on invisible actors. [[#14122](https://github.com/OpenRA/OpenRA/pull/14122)]
* Fixed that blocked reinforcements wouldn't look for alternative landing spots. [[#13785](https://github.com/OpenRA/OpenRA/pull/13785)]
* Fixed an issue that required a game restart in order to download a map if the download failed once. [[#14410](https://github.com/OpenRA/OpenRA/pull/14410)]
* Fixed empty UI elements interfering with user mouse input to underlying elements. [[#14418](https://github.com/OpenRA/OpenRA/pull/14418)]
* Added chat commands to toggle the different visualization overlays. [[#13328](https://github.com/OpenRA/OpenRA/pull/13328)]
* Added 'Enable debug commands in replays' option under Advanced settings. [[#13813](https://github.com/OpenRA/OpenRA/pull/13813)]
* Added chat panel to the in-game menu. [[#13408](https://github.com/OpenRA/OpenRA/pull/13408)]
* Added Statistics options hotkeys. [[#13781](https://github.com/OpenRA/OpenRA/pull/13781)]
* Added support for loading replays from sub-directories. [[#13818](https://github.com/OpenRA/OpenRA/pull/13818)]
* Improved AI handling of naval vessels by separating it from land units. [[#13605](https://github.com/OpenRA/OpenRA/pull/13605)]
* Improved performance and memory usage. [[#13777](https://github.com/OpenRA/OpenRA/pull/13777), [#13603](https://github.com/OpenRA/OpenRA/pull/13603), [#13797](https://github.com/OpenRA/OpenRA/pull/13797), [#13979](https://github.com/OpenRA/OpenRA/pull/13979), [#14043](https://github.com/OpenRA/OpenRA/pull/14043), [#14048](https://github.com/OpenRA/OpenRA/pull/14048), [#14167](https://github.com/OpenRA/OpenRA/pull/14167), [#14374](https://github.com/OpenRA/OpenRA/pull/14374), [#14376](https://github.com/OpenRA/OpenRA/pull/14376), [#14375](https://github.com/OpenRA/OpenRA/pull/14375), [#14441](https://github.com/OpenRA/OpenRA/pull/14441)]

**Red Alert**
-------
* Fixed Submarines not auto-targeting submerged enemy subs when detected by sensors. [[#14198](https://github.com/OpenRA/OpenRA/pull/14198)]
* Fixed Spy voices on Move and Disguise orders. [[#14322](https://github.com/OpenRA/OpenRA/pull/14322)]
* Fixed badgers showing owner row on campaign. [[#14400](https://github.com/OpenRA/OpenRA/pull/14400)]
* Fixed tile errors on several maps. [[#14128](https://github.com/OpenRA/OpenRA/pull/14128), [#14127](https://github.com/OpenRA/OpenRA/pull/14127), [#14318](https://github.com/OpenRA/OpenRA/pull/14318)]
* Fixed some bridge tiles being categorized as road tiles. [[#14132](https://github.com/OpenRA/OpenRA/pull/14132)]
* Fixed name of Fake Naval Yard. [[#14299](https://github.com/OpenRA/OpenRA/pull/14299)]
* Fixed excessive damage to structures from exploding barrels. [[#14314](https://github.com/OpenRA/OpenRA/pull/14314)]
* Fixed that disabled Tesla Coils could still detect stealthed units. [[#14370](https://github.com/OpenRA/OpenRA/pull/14370)]
* Fixed various tooltips. [[#14371](https://github.com/OpenRA/OpenRA/pull/14371)]
* Fixed that unarmed vehicles could rank up. [[#14125](https://github.com/OpenRA/OpenRA/pull/14125)]
* Fixed the atomic bomb missile delay and offsets. [[#13874](https://github.com/OpenRA/OpenRA/pull/13874)]
* Fixed chronoshifting an actor multiple times overriding the original return location. [[#14155](https://github.com/OpenRA/OpenRA/pull/14155)]
* Fixed inconsistencies with `AcceptsDeliveredCash`. [[#14269](https://github.com/OpenRA/OpenRA/pull/14269)]
* Fixed chronoshift being able to target areas outside the map. [[#14200](https://github.com/OpenRA/OpenRA/issues/14200)]
* Fixed desert tree husks using the wrong color palette. [[#14373](https://github.com/OpenRA/OpenRA/pull/14373)]
* Fixed various issues with custom minigames. [[#13845](https://github.com/OpenRA/OpenRA/pull/13845), [#14377](https://github.com/OpenRA/OpenRA/pull/14377), [#14353](https://github.com/OpenRA/OpenRA/pull/14353)]
* Fixed waypoints on Survival 01 and Evacuation, which also fixed the latter not ending. [[#14452](https://github.com/OpenRA/OpenRA/pull/14452)]
* Added GPS dots for Communications Center and Forward Command. [[#14274](https://github.com/OpenRA/OpenRA/pull/14274)]
* Added "Reinforcements arrived" notification when paratroopers land. [[#14161](https://github.com/OpenRA/OpenRA/pull/14161)]
* Added missing red wall tiles to Interior tileset. [[#13793](https://github.com/OpenRA/OpenRA/pull/13793)]
* Added "Limit ConYard Area" checkbox to lobby options. [[#14209](https://github.com/OpenRA/OpenRA/pull/14209), [#14417](https://github.com/OpenRA/OpenRA/pull/14417)]
* Added a random visual (only) explosion on Flamethrower death. [[#14107](https://github.com/OpenRA/OpenRA/pull/14107)]
* Added "Real tough guy" difficulty to Allies04. [[#14394](https://github.com/OpenRA/OpenRA/pull/14394)]
* Changed aircraft crash explosions. [[#14106](https://github.com/OpenRA/OpenRA/pull/14106)]
* Changed "V2 Rocket" name to "V2 Rocket Launcher". [[#14296](https://github.com/OpenRA/OpenRA/pull/14296)]
* Removed raised launcher animation from V2 Launcher due to glitches. [[#14393](https://github.com/OpenRA/OpenRA/pull/14393)]
* Campaign fixes:
  * Fixed faction colors in all missions to match original. [[#14277](https://github.com/OpenRA/OpenRA/pull/14277)]
  * Fixed "Secure the convoy's path" objective being completed without securing a path on Allies 02 mission. [[#14123](https://github.com/OpenRA/OpenRA/pull/14123)]
  * Fixed some minor issues on Allies 03a and 03b missions. [[#14121](https://github.com/OpenRA/OpenRA/pull/14121)]
  * Fixed General Stavros run animation and made him take cover when under fire. [[#13787](https://github.com/OpenRA/OpenRA/pull/13787)]
  * General code quality fixes for campaign mission yaml files. [[#14326](https://github.com/OpenRA/OpenRA/pull/14326), [#14386](https://github.com/OpenRA/OpenRA/pull/14386)]
  * The enemy base is now revealed after capturing radar dome in Allies 06a. [[#14328](https://github.com/OpenRA/OpenRA/pull/14328)]
  * The enemy base is now revealed after capturing radar dome in Soviet 05. [[#14329](https://github.com/OpenRA/OpenRA/pull/14329)]
* Balancing:
  * Changed Gunboat and Submarine to be available at Low tech level. [[#14188](https://github.com/OpenRA/OpenRA/pull/14188)]
  * Reduced Pillbox damage vs Light armor. [[#14244](https://github.com/OpenRA/OpenRA/pull/14244)]
  * Improved Soviet faction crate bonuses to match Allies. [[#14204](https://github.com/OpenRA/OpenRA/pull/14204)]
* Balance changes [[#14471](https://github.com/OpenRA/OpenRA/pull/14471)]:
  * `Light Tank` damage versus wood increased by 10%. Reload delay reduced from 22 to 21.
  * Minimum range of `Artillery` and `V2 Rocket Launcher` increased by 2 cells (5c0).
  * `Grenadier` explosion changed to small explosion. Explode chance now 100%.
  * `Pillbox` and `Camo Pillbox` power consumption increased to 20 from 15.
  * Fake Building DamageThreshold changed to 70% from 90%.
  * `MiG` damage versus heavy increased by 15%. HP increased to 75 from 70.
  * `Cruiser` and `Missile Sub` range increased from 16c0 to 20c0.
  * `Cruiser` inaccuracy decreased from 2c938 to 1c938.
  * `Missile Sub` inaccuracy decreased from 2c938 to 0c614.
  * `Depth Charge` speed increased from 85 to 125.
  * `Submarine` vision increased by 2 (8c0)

**Tiberian Dawn**
-------
* Added the nuclear missile smoke animation to the Temple of Nod. [[#13874](https://github.com/OpenRA/OpenRA/pull/13874)]
* Added "Limit ConYard Area" checkbox to lobby options. [[#14209](https://github.com/OpenRA/OpenRA/pull/14209)]
* Fixed Rocket Launchers' launcher glitching up and down when turning while aiming. [[#14425](https://github.com/OpenRA/OpenRA/pull/14425)]
* Fixed that "north-facing" cliffs on tilesets other than desert were partially passable. [[#14413](https://github.com/OpenRA/OpenRA/pull/14413)]
* Fixed structures without power still detecting cloaked units. [[#14368](https://github.com/OpenRA/OpenRA/pull/14368)]
* Fixed `t09.husk` being available on the wrong tilesets. [[#14372](https://github.com/OpenRA/OpenRA/pull/14372)]
* Removed `TilesetOverride` for the desert tree `t08.husk`. [[#14369](https://github.com/OpenRA/OpenRA/pull/14369)]
* Mission changes:
  * Fixed reinforcements in Nod06a not playing a notification. [[#14354](https://github.com/OpenRA/OpenRA/pull/14354)]
  * Fixed GDI07 secondary objective description. [[#14344](https://github.com/OpenRA/OpenRA/pull/14344)]
  * Removed enemy airstrike from Normal difficulty on Nod06a [[#14343](https://github.com/OpenRA/OpenRA/pull/14343)]

**Dune 2000**
-------
* Fixed the Thumper deploy animation. [[#13737](https://github.com/OpenRA/OpenRA/pull/13737)]
* Fixed that unarmed vehicles could rank up. [[#14125](https://github.com/OpenRA/OpenRA/pull/14125)]
* Fixed and improved vehicle husk tooltips. [[#14401](https://github.com/OpenRA/OpenRA/pull/14401)]
* Fixed passability of tile 1060 (dead sandworm). [[#14456](https://github.com/OpenRA/OpenRA/pull/14456)]
* Added support for 3 more game disc versions to from-CD installer. [[#14446](https://github.com/OpenRA/OpenRA/pull/14446)]
* Added missions Harkonnen 5, 6a and 6b. [[#14164](https://github.com/OpenRA/OpenRA/pull/14164), [#14288](https://github.com/OpenRA/OpenRA/pull/14288), [#14388](https://github.com/OpenRA/OpenRA/pull/14388)]
* Added global script for campaign missions and fixed a few mission script bugs. [[#13592](https://github.com/OpenRA/OpenRA/pull/13592)]
* Added the Harkonnen death hand launch animation. [[#13874](https://github.com/OpenRA/OpenRA/pull/13874)]
* Added devastator self destruct upon deployment. [[#13884](https://github.com/OpenRA/OpenRA/pull/13884), [#14137](https://github.com/OpenRA/OpenRA/pull/14137)]
* Changed houses to use original colors in missions and on shellmap. [[#13655](https://github.com/OpenRA/OpenRA/pull/13655)]
* Removed most cloak/uncloak sounds to match original D2k. [[#13872](https://github.com/OpenRA/OpenRA/pull/13872)]

**Engine/Modding**
-------
* Fixed an AI crash when a faction has an undeployable MCV actor. [[#13886](https://github.com/OpenRA/OpenRA/pull/13886)]
* Fixed crash when `ProvidesPrerequisite` is defined on the player. [[#14428](https://github.com/OpenRA/OpenRA/pull/14428)]
* Fixed height calculations in custom terrain layers. [[#14038](https://github.com/OpenRA/OpenRA/pull/14038)]
* Fixed `FacingTolerance` of `AttackFrontal` not working properly. [[#13530](https://github.com/OpenRA/OpenRA/pull/13530), [#13794](https://github.com/OpenRA/OpenRA/pull/13794)]
* Fixed custom animations not being canceled always. [[#13745](https://github.com/OpenRA/OpenRA/pull/13745)]
* Fixed `WithShadow` making the whole actor invisible when disabled. [[#13952](https://github.com/OpenRA/OpenRA/pull/13952)]
* Fixed crash if mod doesn't use `ResourceLayer`. [[#14088](https://github.com/OpenRA/OpenRA/pull/14088)]
* Fixed SHP(TS) sprites starting with an empty frame not getting loaded. [[#13882](https://github.com/OpenRA/OpenRA/pull/13882)]
* Fixed `Cargo` implicitly requiring the `ConditionManager` trait. [[#14113](https://github.com/OpenRA/OpenRA/pull/14113)]
* Fixed `AttackMove` ignoring `MoveIntoShroud` settings. [[#13935](https://github.com/OpenRA/OpenRA/pull/13935)]
* Fixed the `Refund` tooltip showing when the `Sellable` trait is currently disabled. [[#14285](https://github.com/OpenRA/OpenRA/pull/14285)]
* Fixed a potential crash related to yaml overrides. [[#14090](https://github.com/OpenRA/OpenRA/pull/14090)]
* Fixed a crash caused by using bogus text. [[#14176](https://github.com/OpenRA/OpenRA/pull/14199)]
* Added 'Show ScreenMap' debug option. [[#14473](https://github.com/OpenRA/OpenRA/pull/14473)]
* Added `AutoRenderSize` und `CustomRenderSize` traits for more flexibility in determining when sprite actors are considered 'off-screen'. [[#13899](https://github.com/OpenRA/OpenRA/pull/13899)], [[#14398](https://github.com/OpenRA/OpenRA/pull/14398)]
* Added YamlException if traits like `Explodes` don't find the defined weapon(s). [[#14111](https://github.com/OpenRA/OpenRA/pull/14111)]
* Added `InitialDelay` to `CashTrickler` and added `CashTricklerBar` trait. [[#14026](https://github.com/OpenRA/OpenRA/pull/14026)]
* Added `ValidStances`, `TargetTypes`, and `RevealDisguiseType` `Move` to `Disguise` trait. [[#14236](https://github.com/OpenRA/OpenRA/pull/14236)]
* Added support for multiple `(External)Capturable` types. [[#14230](https://github.com/OpenRA/OpenRA/pull/14230)]
* Added support for custom sell cursors. [[#14364](https://github.com/OpenRA/OpenRA/pull/14364)]
* Added `Railgun` projectile type. [[#13463](https://github.com/OpenRA/OpenRA/pull/13463)]
* Added support for playing sound on delivered/accepted donation and playing animation on receiving actor. [[#13717](https://github.com/OpenRA/OpenRA/pull/13717)]
* Added support for disabling adjacency on the `Building` trait. [[#13845](https://github.com/OpenRA/OpenRA/pull/13845)]
* Added support for per-burst delays and renamed `BurstDelay` to `BurstDelays`. [[#13684](https://github.com/OpenRA/OpenRA/pull/13684)]
* Added more RevealDisguiseOn types and unhardcoded some events. [[#13639](https://github.com/OpenRA/OpenRA/pull/13639)]
* Added support for by-passing resource storage and directly adding resources to cash balance. [[#13800](https://github.com/OpenRA/OpenRA/pull/13800)]
* Added `VTOL`, `TakeOffOnResupply` and `TakeOffOnCreation` to `Aircraft`. [[#13865](https://github.com/OpenRA/OpenRA/pull/13865)]
* Added `WithNukeLaunchAnimation` and `WithNukeLaunchOverlay` to complement `NukePower`. [[#13874](https://github.com/OpenRA/OpenRA/pull/13874)]
* Added `ShowTicks` to `InfiltrateForCash`. [[#14361](https://github.com/OpenRA/OpenRA/pull/14361)]
* Added `LandOnCondition` Boolean expression to `Aircraft` trait which forces landing and prevents takeoffs. [[#13434](https://github.com/OpenRA/OpenRA/pull/13434), [#13811](https://github.com/OpenRA/OpenRA/pull/13811)]
* Added support for granting a condition while performing an external capture. [[#13854](https://github.com/OpenRA/OpenRA/pull/13854)]
* Added `DeliversExperience` and `AcceptsDeliveredExperience` traits ("Generals pilot logic"). [[#13623](https://github.com/OpenRA/OpenRA/pull/13623)]
* Added `StartSequence` and `EndSequence` fields to `WithRepairOverlay`. [[#13940](https://github.com/OpenRA/OpenRA/pull/13940)]
* Added `RequiresCondition` support to `ProvidesPrerequisite`. [[#13842](https://github.com/OpenRA/OpenRA/pull/13842)]
* Added support for a percentual chance to play the `ImpactSound` of a `CreateEffectWarhead`. [[#14089](https://github.com/OpenRA/OpenRA/pull/14089)]
* Added check for invalid default gamespeed when loading mod or map rules. [[#14149](https://github.com/OpenRA/OpenRA/pull/14149)]
* Added support for disabling display of remaining build time. [[#14268](https://github.com/OpenRA/OpenRA/pull/14268)]
* Added `ShowTicks` to `Sellable`. [[#14287](https://github.com/OpenRA/OpenRA/pull/14287)]
* Added a `GrantConditionOnAttack` trait. [[#13736](https://github.com/OpenRA/OpenRA/pull/13736)]
* Added `CaptureTypes` filter to `TransformOnCapture`. [[#13523](https://github.com/OpenRA/OpenRA/pull/13523)]
* Added `ReloadAmmoPool` and reworked the way that limited ammunition works. [[#13538](https://github.com/OpenRA/OpenRA/pull/13538)]
* Added `DisguisedAsCondition` to `Disguise` to support disguise-specific conditions. [[#14059](https://github.com/OpenRA/OpenRA/pull/14059), [#14383](https://github.com/OpenRA/OpenRA/pull/14383)]
* Added a temporary `RenderBeforeBuildComplete` option to `WithIdleOverlay` to force the overlay to display during make animations. [[#14271](https://github.com/OpenRA/OpenRA/pull/14271)]
* Added `RequiresBuildableArea` trait and `AreaTypes` filter on both `GivesBuildableArea` and `RequiresBuildableArea`. [[#13641](https://github.com/OpenRA/OpenRA/pull/13641)]
* Changed rally point indicator to be optional (no sequences required). [[#14266](https://github.com/OpenRA/OpenRA/pull/14266)]
* Changed RallyPoint cursor to be customisable. [[#14267](https://github.com/OpenRA/OpenRA/pull/14267)]
* Changed `DefaultSpriteSequence` to allow derived classes to enhance `sprites`. [[#14147](https://github.com/OpenRA/OpenRA/pull/14147)]
* Changed `Land` activity to support landing mid-air. [[#13701](https://github.com/OpenRA/OpenRA/pull/13701)]
* Refactored order interaction with targets. [[#13995](https://github.com/OpenRA/OpenRA/pull/13995), [#14189](https://github.com/OpenRA/OpenRA/pull/14189), [#14295](https://github.com/OpenRA/OpenRA/pull/14295)]
* Refactored GPS dot code. [[#14117](https://github.com/OpenRA/OpenRA/pull/14117)]
* Removed PlayerPaletteFromCurrentTileset. [[#13944](https://github.com/OpenRA/OpenRA/pull/13944)]
* Removed most `Actor.IsDisabled` checks in favor of `IsTraitPaused` or `IsTraitDisabled` checks. [[#14202](https://github.com/OpenRA/OpenRA/pull/14202)]
* Improved overridability of Armament.CheckFire aspects. [[#13597](https://github.com/OpenRA/OpenRA/pull/13597)]
* Replaced the `Mobile.OnRails` flag used by the TD Gunboat with dedicated traits. [[#13635](https://github.com/OpenRA/OpenRA/pull/13635)]
* Refactored `Move` activity in preparation of future improvements. [[#13749](https://github.com/OpenRA/OpenRA/pull/13749)]
* Refactored power-related traits. [[#13998](https://github.com/OpenRA/OpenRA/pull/13998), [#14416](https://github.com/OpenRA/OpenRA/pull/14416)]
* Moved several trait interfaces to the OpenRA.Mods.Common library. [[#13991](https://github.com/OpenRA/OpenRA/pull/13991)]
* Made `Captures` conditional. [[#13010](https://github.com/OpenRA/OpenRA/pull/13010)]
* Made `Capturable` and `ExternalCapturable` conditional. [[#13516](https://github.com/OpenRA/OpenRA/pull/13516)]
* Made `AppearsOnRadar` conditional and player-stance-aware. [[#13386](https://github.com/OpenRA/OpenRA/pull/13386)]
* Made `WithSpriteTurret.TurretOffset` overridable. [[#14061](https://github.com/OpenRA/OpenRA/pull/14061)]
* Unhardcoded several hotkeys and related logic. [[#13706](https://github.com/OpenRA/OpenRA/pull/13706), [#13711](https://github.com/OpenRA/OpenRA/pull/13711), [#13966](https://github.com/OpenRA/OpenRA/pull/13966), [#13974](https://github.com/OpenRA/OpenRA/pull/13974)]
* Renamed `WithTurretedSpriteBody` to `WithEmbeddedTurretSpriteBody`. [[#14023](https://github.com/OpenRA/OpenRA/pull/14023)]

**Packaging/Utilities**
-------
* Added auto-generated settings documentation deployment. [[#11722](https://github.com/OpenRA/OpenRA/pull/11722)]
* Added versioned tarball, generated during package creation. [[#14226](https://github.com/OpenRA/OpenRA/pull/14226)]
* Changed `--check-yaml` utility command / `make test` to not check custom maps by default. [[#14136](https://github.com/OpenRA/OpenRA/pull/14136)]
* Changed macOS builds to 64 bit and updated SDL2 dependency. [[#14378](https://github.com/OpenRA/OpenRA/pull/14378)]
* Updated the openSUSE Linux Installation documentation. [[#14172](https://github.com/OpenRA/OpenRA/pull/14172)]
* Increased performance during mod lint checks. [[#13938](https://github.com/OpenRA/OpenRA/pull/13938)]