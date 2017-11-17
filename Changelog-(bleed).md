This is the **changelog for the development branch**, not the [changelog for the current stable release](https://github.com/OpenRA/OpenRA/wiki/Changelog). Archived changelogs from previous releases can be found on the [historical changelogs](https://github.com/OpenRA/OpenRA/wiki/Historical-Changelogs) page.

**Next + 1**
-------

**General Improvements**
-------
* Fixed an issue that could cause the AI to build more structures of certain types than it should. [[#14025](https://github.com/OpenRA/OpenRA/pull/14025)]
* Fixed a potential crash related to yaml overrides. [[#14090](https://github.com/OpenRA/OpenRA/pull/14090)]
* Fixed editor crashing on invisible actors. [[#14122](https://github.com/OpenRA/OpenRA/pull/14122)]
* Fixed that blocked reinforcements wouldn't look for alternative landing spots. [[#13785](https://github.com/OpenRA/OpenRA/pull/13785)]
* Added chat commands to toggle the different visualization overlays. [[#13328](https://github.com/OpenRA/OpenRA/pull/13328)]
* Added 'Enable debug commands in replays' option under Advanced settings. [[#13813](https://github.com/OpenRA/OpenRA/pull/13813)]
* Added check for invalid default gamespeed when loading mod or map rules. [[#14149](https://github.com/OpenRA/OpenRA/pull/14149)]
* Added chat panel to the in-game menu. [[#13408](https://github.com/OpenRA/OpenRA/pull/13408)]
* Added Statistics options hotkeys. [[#13781](https://github.com/OpenRA/OpenRA/pull/13781)]
* Added support for loading replays from sub-directories. [[#13818](https://github.com/OpenRA/OpenRA/pull/13818)]
* Refactored order interaction with targets. [[#13995](https://github.com/OpenRA/OpenRA/pull/13995), [#14189](https://github.com/OpenRA/OpenRA/pull/14189), [#14295](https://github.com/OpenRA/OpenRA/pull/14295)]
* Refactored GPS dot code. [[#14117](https://github.com/OpenRA/OpenRA/pull/14117)]
* Improved AI handling of naval vessels by separating it from land units. [[#13605](https://github.com/OpenRA/OpenRA/pull/13605)]
* Improved performance. [[#13777](https://github.com/OpenRA/OpenRA/pull/13777), [#13603](https://github.com/OpenRA/OpenRA/pull/13603), [#13797](https://github.com/OpenRA/OpenRA/pull/13797), [#13979](https://github.com/OpenRA/OpenRA/pull/13979), [#14043](https://github.com/OpenRA/OpenRA/pull/14043), [#14048](https://github.com/OpenRA/OpenRA/pull/14048)]

**Red Alert**
-------
* Fixed "Secure the convoy's path" objective being completed without securing a path on Allies 02 mission. [[#14123](https://github.com/OpenRA/OpenRA/pull/14123)]
* Fixed General Stavros run animation and made him take cover when under fire. [[#13787](https://github.com/OpenRA/OpenRA/pull/13787)]
* Fixed that disabled Tesla Coils could still detect stealthed units. [[#14370](https://github.com/OpenRA/OpenRA/pull/14370)]
* Fixed that unarmed vehicles could rank up. [[#14125](https://github.com/OpenRA/OpenRA/pull/14125)]
* Fixed the atomic bomb missile delay and offsets. [[#13874](https://github.com/OpenRA/OpenRA/pull/13874)]
* Fixed chronoshifting an actor multiple times overriding the original return location. [[#14155](https://github.com/OpenRA/OpenRA/pull/14155)]
* Fixed inconsistencies with `AcceptsDeliveredCash`. [[#14269](https://github.com/OpenRA/OpenRA/pull/14269)]
* Fixed chronoshift being able to target areas outside the map. [[#14200](https://github.com/OpenRA/OpenRA/issues/14200)]
* Added "Reinforcements arrived" notification when paratroopers land. [[#14161](https://github.com/OpenRA/OpenRA/pull/14161)]
* Added missing red wall tiles to Interior tileset. [[#13793](https://github.com/OpenRA/OpenRA/pull/13793)]
* Added "Limit ConYard Area" checkbox to lobby options. [[#14209](https://github.com/OpenRA/OpenRA/pull/14209)]
* Added a random visual (only) explosion on Flamethrower death. [[#14107](https://github.com/OpenRA/OpenRA/pull/14107)]
* Changed aircraft crash explosions. [[#14106](https://github.com/OpenRA/OpenRA/pull/14106)]
* Cleaned up Bomber John yaml files. [[#13845](https://github.com/OpenRA/OpenRA/pull/13845)]
* Cleaned up all campaign mission yaml files. [[#14326](https://github.com/OpenRA/OpenRA/pull/14326)]
* Changed "V2 Rocket" name to "V2 Rocket Launcher". [[#14296](https://github.com/OpenRA/OpenRA/pull/14296)]
* Balancing:
  * Changed Gunboat and Submarine to be available at Low tech level. [[#14188](https://github.com/OpenRA/OpenRA/pull/14188)]
  * Reduced Pillbox damage vs Light armor. [[#14244](https://github.com/OpenRA/OpenRA/pull/14244)]

**Tiberian Dawn**
-------
* Added the nuclear missile smoke animation to the Temple of Nod. [[#13874](https://github.com/OpenRA/OpenRA/pull/13874)]
* Added "Limit ConYard Area" checkbox to lobby options. [[#14209](https://github.com/OpenRA/OpenRA/pull/14209)]
* Mission changes:
  * Fixed reinforcements in Nod06a not playing a notification. [[#14354](https://github.com/OpenRA/OpenRA/pull/14354)]
  * Fixed GDI07 secondary objective description. [[#14344](https://github.com/OpenRA/OpenRA/pull/14344)]
  * Removed enemy airstrike from Normal difficulty on Nod06a [[#14343](https://github.com/OpenRA/OpenRA/pull/14343)]

**Dune 2000**
-------
* Fixed the Thumper deploy animation. [[#13737](https://github.com/OpenRA/OpenRA/pull/13737)]
* Fixed that unarmed vehicles could rank up. [[#14125](https://github.com/OpenRA/OpenRA/pull/14125)]
* Added mission Harkonnen 6a. [[#14164](https://github.com/OpenRA/OpenRA/pull/14164)]
* Added global script for campaign missions and fixed a few mission script bugs. [[#13592](https://github.com/OpenRA/OpenRA/pull/13592)]
* Added the Harkonnen death hand launch animation. [[#13874](https://github.com/OpenRA/OpenRA/pull/13874)]
* Added devastator self destruct upon deployment. [[#13884](https://github.com/OpenRA/OpenRA/pull/13884), [#14137](https://github.com/OpenRA/OpenRA/pull/14137)]
* Changed houses to use original colors in missions and on shellmap. [[#13655](https://github.com/OpenRA/OpenRA/pull/13655)]
* Removed most cloak/uncloak sounds to match original D2k. [[#13872](https://github.com/OpenRA/OpenRA/pull/13872)]

**Engine/Modding**
-------
* Fixed an AI crash when a faction has an undeployable MCV actor. [[#13886](https://github.com/OpenRA/OpenRA/pull/13886)]
* Fixed height calculations in custom terrain layers. [[#14038](https://github.com/OpenRA/OpenRA/pull/14038)]
* Fixed `FacingTolerance` of `AttackFrontal` not working properly. [[#13530](https://github.com/OpenRA/OpenRA/pull/13530), [#13794](https://github.com/OpenRA/OpenRA/pull/13794)]
* Fixed custom animations not being canceled always. [[#13745](https://github.com/OpenRA/OpenRA/pull/13745)]
* Fixed `WithShadow` making the whole actor invisible when disabled. [[#13952](https://github.com/OpenRA/OpenRA/pull/13952)]
* Fixed crash if mod doesn't use `ResourceLayer`. [[#14088](https://github.com/OpenRA/OpenRA/pull/14088)]
* Fixed SHP(TS) sprites starting with an empty frame not getting loaded. [[#13882](https://github.com/OpenRA/OpenRA/pull/13882)]
* Fixed `Cargo` implicitly requiring the `ConditionManager` trait. [[#14113](https://github.com/OpenRA/OpenRA/pull/14113)]
* Fixed `AttackMove` ignoring `MoveIntoShroud` settings. [[#13935](https://github.com/OpenRA/OpenRA/pull/13935)]
* Fixed the `Refund` tooltip showing when the `Sellable` trait is currently disabled. [[#14285](https://github.com/OpenRA/OpenRA/pull/14285)]
* Added YamlException if traits like `Explodes` don't find the defined weapon(s). [[#14111](https://github.com/OpenRA/OpenRA/pull/14111)]
* Added `InitialDelay` to `CashTrickler` and added `CashTricklerBar` trait. [[#14026](https://github.com/OpenRA/OpenRA/pull/14026)]
* Added `ValidStances`, `TargetTypes`, and `RevealDisguiseType` `Move` to `Disguise` trait. [[#14236](https://github.com/OpenRA/OpenRA/pull/14236)]
* Added support for multiple `(External)Capturable` types. [[#14230](https://github.com/OpenRA/OpenRA/pull/14230)]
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
* Added support for disabling display of remaining build time. [[#14268](https://github.com/OpenRA/OpenRA/pull/14268)]
* Added `ShowTicks` to `Sellable`. [[#14287](https://github.com/OpenRA/OpenRA/pull/14287)]
* Added a `GrantConditionOnAttack` trait. [[#13736](https://github.com/OpenRA/OpenRA/pull/13736)]
* Added `CaptureTypes` filter to `TransformOnCapture`. [[#13523](https://github.com/OpenRA/OpenRA/pull/13523)]
* Added `ReloadAmmoPool` and reworked the way that limited ammunition works. [[#13538](https://github.com/OpenRA/OpenRA/pull/13538)]
* Added `DisguisedAsCondition` to `Disguise` to support disguise-specific conditions. [[#14059](https://github.com/OpenRA/OpenRA/pull/14059)]
* Changed rally point indicator to be optional (no sequences required). [[#14266](https://github.com/OpenRA/OpenRA/pull/14266)]
* Changed RallyPoint cursor to be customisable. [[#14267](https://github.com/OpenRA/OpenRA/pull/14267)]
* Changed `DefaultSpriteSequence` to allow derived classes to enhance `sprites`. [[#14147](https://github.com/OpenRA/OpenRA/pull/14147)]
* Changed `Land` activity to support landing mid-air. [[#13701](https://github.com/OpenRA/OpenRA/pull/13701)]
* Removed PlayerPaletteFromCurrentTileset. [[#13944](https://github.com/OpenRA/OpenRA/pull/13944)]
* Improved overridability of Armament.CheckFire aspects. [[#13597](https://github.com/OpenRA/OpenRA/pull/13597)]
* Replaced the `Mobile.OnRails` flag used by the TD Gunboat with dedicated traits. [[#13635](https://github.com/OpenRA/OpenRA/pull/13635)]
* Refactored `Move` activity in preparation of future improvements. [[#13749](https://github.com/OpenRA/OpenRA/pull/13749)]
* Refactored power-related traits. [[#13998](https://github.com/OpenRA/OpenRA/pull/13998)]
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
* Changed `--check-yaml` utility command / `make test` to not check custom maps by default. [[#14136](https://github.com/OpenRA/OpenRA/pull/14136)]
* Updated the openSUSE Linux Installation documentation. [[#14172](https://github.com/OpenRA/OpenRA/pull/14172)]
* Increased performance during mod lint checks. [[#13938](https://github.com/OpenRA/OpenRA/pull/13938)]