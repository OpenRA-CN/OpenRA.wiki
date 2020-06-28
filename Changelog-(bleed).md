This is the **changelog for the development branch**, not the [changelog for the current stable release](https://github.com/OpenRA/OpenRA/wiki/Changelog). Archived changelogs from previous releases can be found on the [historical changelogs](https://github.com/OpenRA/OpenRA/wiki/Historical-Changelogs) page.

**Development Branch**
-------------------------

**General Improvements**

* Fixed a crash with attempted out-of-bounds movement. [[#18083](https://github.com/OpenRA/OpenRA/pull/18083)]
* Fixed bots not working after game adminship in the lobby was transferred. [[#18184](https://github.com/OpenRA/OpenRA/pull/18184)]
* Fixed spies ignoring the target's faction. [[#17811](https://github.com/OpenRA/OpenRA/pull/17811)]
* Fixed aircraft not correctly staying on/re-entering map. [[#18108](https://github.com/OpenRA/OpenRA/pull/18108)]
* Fixed airstrike and paratrooper powers not removing cameras at the map edge. [[#18294](https://github.com/OpenRA/OpenRA/pull/18294)]
* Fixed unit repair/resupply orders not displaying target lines correctly [[#18141](https://github.com/OpenRA/OpenRA/pull/18141), [#18159](https://github.com/OpenRA/OpenRA/pull/18159)]
* Fixed camera issues when jumping to control group actors that are passengers. [[#18076](https://github.com/OpenRA/OpenRA/pull/18076)]
* Fixed filters in the editor not being reset after selected text was removed. [[#18037](https://github.com/OpenRA/OpenRA/pull/18037)]
* Fixed the public key being copied to the clipboard for already linked forum accounts. [[#18257](https://github.com/OpenRA/OpenRA/pull/18257)]
* Fixed a crash in the attack logic. [[#17781](https://github.com/OpenRA/OpenRA/pull/17781)]
* Fixed map editor radar ignoring color from terrain. [[#18283](https://github.com/OpenRA/OpenRA/pull/18283)]
* Increased the default UPnP device discovery timeout. [[#18216](https://github.com/OpenRA/OpenRA/pull/18216)]
* Added IPv6 support for server and direct connect. [[#18026](https://github.com/OpenRA/OpenRA/pull/18026)]
* Added player status to the spectator visibility selector. [[#18143](https://github.com/OpenRA/OpenRA/pull/18143)]
* Hide selection decorations when spectators zoom too far out. [[#17992](https://github.com/OpenRA/OpenRA/pull/17992)]
* Improved performance. [[#17763](https://github.com/OpenRA/OpenRA/pull/17763), [#17472](https://github.com/OpenRA/OpenRA/pull/17472), [#18126](https://github.com/OpenRA/OpenRA/pull/18126), [#18205](https://github.com/OpenRA/OpenRA/pull/18205), [#18207](https://github.com/OpenRA/OpenRA/pull/18207), [#18180](https://github.com/OpenRA/OpenRA/pull/18180)]
* Added Undo/Redo to Flood fill brush in the Map Editor. [[#18131](https://github.com/OpenRA/OpenRA/pull/18131)]
* Made infantry always turn in place instead of moving in a curve. [[#18293](https://github.com/OpenRA/OpenRA/pull/18293)]

**Red Alert**

* Fixed a crash in mission Evacuation when paratroopers are deployed. [[#18204](https://github.com/OpenRA/OpenRA/pull/18204)]
* Fixed aircraft sometimes getting stuck in campaign missions. [[#18308](https://github.com/OpenRA/OpenRA/pull/18308)]
* Fixed issues in 'Soviet Soldier Volkov and Chitzkoi'. [[#18195](https://github.com/OpenRA/OpenRA/pull/18195)]
* Fixed civilian artwork. [[#18099](https://github.com/OpenRA/OpenRA/pull/18099)]
* Fixed Minelayers trying to lay mines outside of the map bounds. [[#18101](https://github.com/OpenRA/OpenRA/pull/18101)]
* Cleaned up shellmap rules. [[#18049](https://github.com/OpenRA/OpenRA/pull/18049)]
* Cleaned up target types, separated terrain and actors. [[#18068](https://github.com/OpenRA/OpenRA/pull/18068), [#18307](https://github.com/OpenRA/OpenRA/pull/18307)]
* Made fake building tags always visible (to self and allies). [[#17812](https://github.com/OpenRA/OpenRA/pull/17812)]
* Made the Chronosphere, Iron Curtain, Nuke Silo and Allied Tech Center infiltratable to reset the support power timer. [[#17783](https://github.com/OpenRA/OpenRA/pull/17783)]
* Fixed sprite facings to better match the original. [[#18020](https://github.com/OpenRA/OpenRA/pull/18020), [#18200](https://github.com/OpenRA/OpenRA/pull/18200)]
* Changed submarine stances to default to `Defend` for players and `AttackAnything` for AI. [[#18237](https://github.com/OpenRA/OpenRA/pull/18237)]
* Changed dying ships to show both an explosion and a splash (implying sinking). [[#18068](https://github.com/OpenRA/OpenRA/pull/18068)]
* Changed DepthCharge effects: [[#18068](https://github.com/OpenRA/OpenRA/pull/18068)]
  * Shows slightly larger explosion when hitting a surfaced sub.
  * Only plays h2obomb sound when hitting submerged sub, plays normal splash on empty water.
* Use a modular AI in Soviet campaign mission number 5. [[#17129](https://github.com/OpenRA/OpenRA/pull/17129)]
* Restored regular nuke damage warheads efficiency vs. trees. [[#18126](https://github.com/OpenRA/OpenRA/pull/18126)]
* Fixed nuke damage propagation against trees. [[#18126](https://github.com/OpenRA/OpenRA/pull/18126)]

**Tiberian Dawn**

* Fixed a scripting bug in Nod04b. [[#18070](https://github.com/OpenRA/OpenRA/pull/18070)]
* N64 Special Ops - GDI 1
  * Fixed a crash when a harvester is rebuilt by the AI. [[#18152](https://github.com/OpenRA/OpenRA/pull/18152)]
  * Fixed not all harvesters being rebuilt. [[#18152](https://github.com/OpenRA/OpenRA/pull/18152)]
* Fixed the Gunboat triggers in GDI09. [[#18043](https://github.com/OpenRA/OpenRA/pull/18043)]
* Fixed sprite facings to better match the original. [[#18020](https://github.com/OpenRA/OpenRA/pull/18020), [#18200](https://github.com/OpenRA/OpenRA/pull/18200)]
* Fixed that some weapons couldn't force-fire on water. [[#18066](https://github.com/OpenRA/OpenRA/pull/18066), [#18128](https://github.com/OpenRA/OpenRA/pull/18128)]
* Matched APC turret artwork to in-game video footage. [[#18193](https://github.com/OpenRA/OpenRA/pull/18193)]

**Dune 2000**

* Added missing turret build animations. [[#17817](https://github.com/OpenRA/OpenRA/pull/17817)]
* Changed weapon inaccuracy and spread to better match the original game. [[#18010](https://github.com/OpenRA/OpenRA/pull/18010)]
* Changed Bots to no longer hunt down Worms. [[#17835](https://github.com/OpenRA/OpenRA/pull/17835)]
* Made mission AIs consider Creeps an enemy faction. [[#17809](https://github.com/OpenRA/OpenRA/pull/17809)]
* Fixed AI auto-targetting focussing on sandworms. [[#17829](https://github.com/OpenRA/OpenRA/pull/17829)]
* Fixed the Death Hand launch notification to play for the enemy. [[#18214](https://github.com/OpenRA/OpenRA/pull/18214)]
* Fixed the way damage is calculated. [[#18023](https://github.com/OpenRA/OpenRA/pull/18023)]
* Fixed actor build times being off. [[#18120](https://github.com/OpenRA/OpenRA/pull/18120)]

**Engine and Modding**

* Added a map reveal trait. [#17718](https://github.com/OpenRA/OpenRA/pull/17718)
* Added a shared parallel production queue. [[#17822](https://github.com/OpenRA/OpenRA/pull/17822)]
* Added basic frame error handling to PNG metadata writing [[#17923](https://github.com/OpenRA/OpenRA/pull/17923)]
* Added Drop Pod reinforcements power to TS. [[#17876](https://github.com/OpenRA/OpenRA/pull/17876)]
* Added visual pitching and rolling to TS aircraft. [[#18231](https://github.com/OpenRA/OpenRA/pull/18231)] 
* Added lint testing to `WithProductionDoorOverlay`'s `Sequence`. [[#17914](https://github.com/OpenRA/OpenRA/pull/17914)]
* Added missing actor references to MPSpawn `BaseActor` and `SupportActors` fields. [[#18229](https://github.com/OpenRA/OpenRA/pull/18229)]
* Added loadtime error message on missing production queue to `ProductionBar`. [[#17896](https://github.com/OpenRA/OpenRA/pull/17896)]
* Added additional notification support to infiltration. [[#17815](https://github.com/OpenRA/OpenRA/pull/17815)]
* Added an option to allow placing buildings on resources. [[#17838](https://github.com/OpenRA/OpenRA/pull/17838)]
* Added DamageTypes to Repairing. [[#17721](https://github.com/OpenRA/OpenRA/pull/17721)]
* Added remappable support to production icons. [[#17620](https://github.com/OpenRA/OpenRA/pull/17620)]
* Added a Panic function to the Lua API. [[#18243](https://github.com/OpenRA/OpenRA/pull/18243)]
* Added blend modes `LowAdditive`, `Screen` and `Translucent`. [[#17722](https://github.com/OpenRA/OpenRA/pull/17722)]
* Added more context when crashing during .png sheet loading [[#17588](https://github.com/OpenRA/OpenRA/pull/17588)]
* Added `InfiltrateForSupportPowerReset`. [[#17783](https://github.com/OpenRA/OpenRA/pull/17783), [#18031](https://github.com/OpenRA/OpenRA/pull/18031)]
* Added target checks for ChangeOwnerWarhead. [[#17976](https://github.com/OpenRA/OpenRA/pull/17976)]
* Added `BounceSound` support to `Bullet` projectile. [[#18133](https://github.com/OpenRA/OpenRA/pull/18133)]
* Added a `TurnOnIdle` trait. [[#17758](https://github.com/OpenRA/OpenRA/pull/17758)]
* Added support for new ways to calculate damage on impact. [[#18023](https://github.com/OpenRA/OpenRA/pull/18023)]
* Added `TargetTypeAir` and `AirThreshold` to weapons so that they don't ignore the altitude of the target. [[#18166](https://github.com/OpenRA/OpenRA/pull/18166)]
* Added a damage parameter to the `Trigger.OnDamage` Lua Api callback. [[#18323](https://github.com/OpenRA/OpenRA/pull/18323)]
* Added support for defining randomness for the interval of `WithIdleAnimation`. [[#18326](https://github.com/OpenRA/OpenRA/pull/18326)]
* Changed all the dependencies to using Nuget system. [[#17744](https://github.com/OpenRA/OpenRA/pull/17744)]
* Changed the default value of `SpawnActorPower.EffectSequence` from "idle" to unset. [[#17953](https://github.com/OpenRA/OpenRA/pull/17953)]
* Converted support power actor selection ranges to footprints. [[#17786](https://github.com/OpenRA/OpenRA/pull/17786)]
* Fixed `LeavesTrails` when out of bounds. [[#17965](https://github.com/OpenRA/OpenRA/pull/17965)]
* Fixed `PickupUnit` not always validating cargo on first run. [[#18302](https://github.com/OpenRA/OpenRA/pull/18302)]
* Fixed querying the PlayerActor in Created causing crashes. [[#18182](https://github.com/OpenRA/OpenRA/pull/18182)]
* Fixed crash when putting `AmbientSound` on the World actor. [[#18148](https://github.com/OpenRA/OpenRA/pull/18148)]
* Fixed lint checks for weapons and voicesets by ignoring OS language. [[#17957](https://github.com/OpenRA/OpenRA/pull/17957)]
* Fixed support power icons not being exposed to documentation and tests. [[#17826](https://github.com/OpenRA/OpenRA/pull/17826)]
* Fixed that `JamsMissiles` could cause crash if `Chance` was set to zero. [[#17770](https://github.com/OpenRA/OpenRA/pull/17770)]
* Fixed that `ScaredyCat` could cause crash if `AttackPanicChance` was set to zero. [[#17770](https://github.com/OpenRA/OpenRA/pull/17770)]
* Fixed the `AttackPanicChance` description of `ScaredyCat` and added `PanicChance`. [[#17785](https://github.com/OpenRA/OpenRA/pull/17785)]
* Fixed selection decorations disappearing at the screen edges prematurely (included them in ScreenMap bounds calculations). [[#17991](https://github.com/OpenRA/OpenRA/pull/17991)]
* Fixed `LeaveSmudgeWarhead` causing a crash by querying invalid targets. [[#17966](https://github.com/OpenRA/OpenRA/pull/17966)]
* Fixed a crash in `GrantConditionOnTerrain`. [[#18014](https://github.com/OpenRA/OpenRA/pull/18014)]
* Fixed cell height on slopes. [[#17990](https://github.com/OpenRA/OpenRA/pull/17990), [#18209](https://github.com/OpenRA/OpenRA/pull/18209), [#18224](https://github.com/OpenRA/OpenRA/pull/18224)]
* Fixed PNG frame count calculation [[#18021](https://github.com/OpenRA/OpenRA/pull/18021)]
* Fixed range modifiers not being initialized by SpiceBloom. [[#18041](https://github.com/OpenRA/OpenRA/pull/18041)]
* Fixed `DisplaySystemMessage` writing messages twice. [[#18286](https://github.com/OpenRA/OpenRA/pull/18286)]
* Implemented isometric selection boxes and overhauled decoration traits. [[#17808](https://github.com/OpenRA/OpenRA/pull/17808)] [[#17862](https://github.com/OpenRA/OpenRA/pull/17862), [#18223](https://github.com/OpenRA/OpenRA/pull/18223)]
* Improved the AI squad behaviour. [[#17986](https://github.com/OpenRA/OpenRA/pull/17986)]
* Made the AI able to place plugs. [[#18196](https://github.com/OpenRA/OpenRA/pull/18196)]
* Made `EngineerRepairable` conditional. [[#17791](https://github.com/OpenRA/OpenRA/pull/17791)]
* Made `GlobalLightingPaletteEffect` publicly accessible. [[#17799](https://github.com/OpenRA/OpenRA/pull/17799)]
* Made the default player color configurable in `mod.yaml`. [[#17908](https://github.com/OpenRA/OpenRA/pull/17908)]
* Made more target cursors customizable. [[#18110](https://github.com/OpenRA/OpenRA/pull/18110)]
* Merged `ConditionManager` into `Actor`. [[#17959](https://github.com/OpenRA/OpenRA/pull/17959), [#18215](https://github.com/OpenRA/OpenRA/pull/18215)]
* Refactored facing code to use `WAngle` (WIP). [[#18067](https://github.com/OpenRA/OpenRA/pull/18067), [#18211](https://github.com/OpenRA/OpenRA/pull/18211), [#18213](https://github.com/OpenRA/OpenRA/pull/18213), [#18228](https://github.com/OpenRA/OpenRA/pull/18228), [#18271](https://github.com/OpenRA/OpenRA/pull/18271)]
* Moved 'UseClassicFacingFudge' to Mods.Cnc and its own traits. [[#17641](https://github.com/OpenRA/OpenRA/pull/17641)]
* Moved `RenderJammerCircle` and `RenderShroudCircle` to Mods.Common. [[#17968](https://github.com/OpenRA/OpenRA/pull/17968)]
* Renamed `WithNukeLaunchAnimation` and `WithNukeLaunchOverlay` to `WithSupportPowerActivationAnimation` and `WithSupportPowerActivationOverlay` as they now work on every support power. [[#17787](https://github.com/OpenRA/OpenRA/pull/17787)]
* Renamed `HealUnitsCrateAction` to `HealActorsCrateAction`. [[#17913](https://github.com/OpenRA/OpenRA/pull/17913)]
* Transformations keep actor experience. [[#17789](https://github.com/OpenRA/OpenRA/pull/17789)]
* Fixed a crash when multiple `ResourceRenderer` traits are used. [[#17902](https://github.com/OpenRA/OpenRA/pull/17902)]
* Fixed the TS/RA2 `LegacyTilesetImporter`. [[#17720](https://github.com/OpenRA/OpenRA/pull/17720)]
* Removed update rules for releases older than `release-20191117`. [[#18038](https://github.com/OpenRA/OpenRA/pull/18038)]
* Reworked `ActorInit` logic (WIP). [[#18123](https://github.com/OpenRA/OpenRA/pull/18123), [#18164](https://github.com/OpenRA/OpenRA/pull/18164), [#18201](https://github.com/OpenRA/OpenRA/pull/18201), [#18271](https://github.com/OpenRA/OpenRA/pull/18271), [#18264](https://github.com/OpenRA/OpenRA/pull/18264)]
* Reworked the warhead classes. [[#18011](https://github.com/OpenRA/OpenRA/pull/18011), [#18059](https://github.com/OpenRA/OpenRA/pull/18059), [#18054](https://github.com/OpenRA/OpenRA/pull/18054)]
* Trait Changes:
   * `PlayerHighlightPalette`: Added `TransparentIndex` field to support artwork that uses a different transparent palette index. [#18097]

**Packaging**

* Removed `OpenRA.PostProcess.exe`. [[#18019](https://github.com/OpenRA/OpenRA/pull/18019)]
