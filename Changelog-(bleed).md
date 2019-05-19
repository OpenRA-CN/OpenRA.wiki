This is the **changelog for the development branch**, not the [changelog for the current stable release](https://github.com/OpenRA/OpenRA/wiki/Changelog). Archived changelogs from previous releases can be found on the [historical changelogs](https://github.com/OpenRA/OpenRA/wiki/Historical-Changelogs) page.

**Development Branch**
-------------------------

### General improvements

* Added singleplayer and skirmish savegame support. [[#16411](https://github.com/OpenRA/OpenRA/pull/16411), [#16419](https://github.com/OpenRA/OpenRA/pull/16419)]
* Added a new hotkey - unbound by default - to quickly remove units from control groups. [[#15990](https://github.com/OpenRA/OpenRA/pull/15990)]
* Added ability to choose approach direction for airstrikes and paradrops via mouse drag. [[#15226](https://github.com/OpenRA/OpenRA/pull/15226), [#16414](https://github.com/OpenRA/OpenRA/pull/16414)]
* Added a time limit lobby option. [[#16317](https://github.com/OpenRA/OpenRA/pull/16317)]
* Fixed server list map preview polish issues. [[#16237](https://github.com/OpenRA/OpenRA/pull/16237)]
* Fixed harvesters sometimes collecting resources that should be uncollectable. [[#16430](https://github.com/OpenRA/OpenRA/pull/16430)]
* Fixed that capture could restart after capturer got killed. [[#16556](https://github.com/OpenRA/OpenRA/pull/16556)]
* Fixed visual glitches such as units jumping and moving on top of each other after moving to attack. [[#16217](https://github.com/OpenRA/OpenRA/pull/16217)]
* Fixed not being able to queue attack-move commands, thereby also fixing a host of related issues. [[#16105](https://github.com/OpenRA/OpenRA/pull/16105), [#16346](https://github.com/OpenRA/OpenRA/pull/16346)]
* Fixed a crash when an actor dies while in a transport. [[#16295](https://github.com/OpenRA/OpenRA/pull/16295), [#16358](https://github.com/OpenRA/OpenRA/pull/16358)]
* Fixed keyboard multi-tap detection ignoring modifier keys. [[#16351](https://github.com/OpenRA/OpenRA/pull/16351)]
* Fixed map actors (like trees) not appearing on map previews. [[#15731](https://github.com/OpenRA/OpenRA/pull/15731), [#16448](https://github.com/OpenRA/OpenRA/pull/16448)]
* Fixed issues with team and spectator chat when players are killed or surrender. [[#15615](https://github.com/OpenRA/OpenRA/pull/15615)]
* Fixed AutoTarget overriding demoted targets. [[#16551](https://github.com/OpenRA/OpenRA/pull/16551)]
* Changed several orders to be queueable. [[#16060](https://github.com/OpenRA/OpenRA/pull/16060), [#16065](https://github.com/OpenRA/OpenRA/pull/16065), [#16129](https://github.com/OpenRA/OpenRA/pull/16129), [#16313](https://github.com/OpenRA/OpenRA/pull/16313), [#16193](https://github.com/OpenRA/OpenRA/pull/16193), [#16207](https://github.com/OpenRA/OpenRA/pull/16207), [#16387](https://github.com/OpenRA/OpenRA/pull/16387), [#16241](https://github.com/OpenRA/OpenRA/pull/16241)] 
* Changed stance hotkey order in settings to match command bar. [[#15996](https://github.com/OpenRA/OpenRA/pull/15996)]
* Changed coloring of system messages to yellow. [[#16355](https://github.com/OpenRA/OpenRA/pull/16355), [#16456](https://github.com/OpenRA/OpenRA/pull/16456)]
* Removed periods from lobby option tooltips. [[#16452](https://github.com/OpenRA/OpenRA/pull/16452)]
* Improved sending of immediate orders to server. [[#16052](https://github.com/OpenRA/OpenRA/pull/16052)]
* Improved performance. [[#15981](https://github.com/OpenRA/OpenRA/pull/15981), [#16064](https://github.com/OpenRA/OpenRA/pull/16064), [#16468](https://github.com/OpenRA/OpenRA/pull/16468), [#16490](https://github.com/OpenRA/OpenRA/pull/16490)]
* Improved aircraft:
  * Added support for 'Scatter' command. [[#15395](https://github.com/OpenRA/OpenRA/pull/15395)]
  * Fixed aircraft ignoring 'ReturnToBase/Enter/Repair' order if target was reserved for same aircraft. [[#16055](https://github.com/OpenRA/OpenRA/pull/16055)]
  * Fixed aircraft reload/repair being interruptible by 'Stop' command. [[#16321](https://github.com/OpenRA/OpenRA/pull/16321), [#16372](https://github.com/OpenRA/OpenRA/pull/16372), [#16241](https://github.com/OpenRA/OpenRA/pull/16241)]
  * Fixed aircraft to now ignore 'ReturnToBase' order if already landed. [[#16241](https://github.com/OpenRA/OpenRA/pull/16241)]
  * Fixed aircraft not landing at free resupplier on RTB order if ammo is full. [[#16241](https://github.com/OpenRA/OpenRA/pull/16241)]
  * Fixed landed aircraft to block space. [[#16315](https://github.com/OpenRA/OpenRA/pull/16315)]

### Red Alert

* Fixed not being able to queue Chrono Tank teleports. [[#16129](https://github.com/OpenRA/OpenRA/pull/16129)]
* Fixed that upper corners of ore/gem mines would overlap other actors. [[#16392](https://github.com/OpenRA/OpenRA/pull/16392)]
* Fixed that veterancy was visible on shellmap. [[#16314](https://github.com/OpenRA/OpenRA/pull/16314)]
* Fixed some graphical glitches on desert rocks and civilian buildings. [[#16500](https://github.com/OpenRA/OpenRA/pull/16500)]
* Fixed "Sarin Gas: Crackdown" not ending after losing all units. [[#16544](https://github.com/OpenRA/OpenRA/pull/16544)]
* Removed unsolvable cash steal objectives from allied missions 6a/6b. [[#16426](https://github.com/OpenRA/OpenRA/pull/16426)]
* Added new Counterstrike missions "Sarin Gas 2: Down Under" and "Top o' the World". [[#15952](https://github.com/OpenRA/OpenRA/pull/15952), [#16167](https://github.com/OpenRA/OpenRA/pull/16167)]
* Changed civilians to use the normal 'stand' animation while panicking. [[#16280](https://github.com/OpenRA/OpenRA/pull/16280)]
* Changed Chinook to be able to crush infantry and collect crates. [[#16315](https://github.com/OpenRA/OpenRA/pull/16315)]
* Changed armed aircraft to be capable of opportunity fire depending on stance. [[#16369](https://github.com/OpenRA/OpenRA/pull/16369)]
* Clarified mission objectives on `Infiltration` mission. [[#16178](https://github.com/OpenRA/OpenRA/pull/16178)]
* Improved mission failure trigger on `Monster Tank Madness` mission. [[#16177](https://github.com/OpenRA/OpenRA/pull/16177)]
* Balancing:
  * Mines will no longer damage each other. [[#16514](https://github.com/OpenRA/OpenRA/pull/16514)]

### Tiberian Dawn

* Improved visuals and layout of in-game UI. [[#16359](https://github.com/OpenRA/OpenRA/pull/16359), [#16545](https://github.com/OpenRA/OpenRA/pull/16545), [#16562](https://github.com/OpenRA/OpenRA/pull/16562)]
* Changed civilians to use the normal 'stand' animation while panicking. [[#16280](https://github.com/OpenRA/OpenRA/pull/16280)]
* Changed Chinook to be able to crush infantry and collect crates. [[#16315](https://github.com/OpenRA/OpenRA/pull/16315)]

### Dune 2000

* Fixed a visual glitch with the Death Hand missile launch. [[#16013](https://github.com/OpenRA/OpenRA/pull/16013)]
* Changed bots to delay C. Yard upgrade by (at least) 2.5 minutes. [[#16091](https://github.com/OpenRA/OpenRA/pull/16091)]
* Added original Death Hand Missile cluster logic and animations. [[16363](https://github.com/OpenRA/OpenRA/pull/16363), [#16399](https://github.com/OpenRA/OpenRA/pull/16399)]

### Engine/Modding

* Fixed that actors would not always stay on correct movement layer when stopped. [[#15949](https://github.com/OpenRA/OpenRA/pull/15949)]
* Fixed `FrozenUnderFog` visibility calculation when fog is disabled. [[#16458](https://github.com/OpenRA/OpenRA/pull/16458)]
* Fixed production of dummy actors from producers without Exit trait. [[#16416](https://github.com/OpenRA/OpenRA/pull/16416)]
* Fixed behavior when `Attack*` trait is paused or disabled. [[#15651](https://github.com/OpenRA/OpenRA/pull/15651)]
* Fixed exceptions in `VocLoader`. [[#15975](https://github.com/OpenRA/OpenRA/pull/15975)]
* Fix the `givecashall` debug command. [[#15945](https://github.com/OpenRA/OpenRA/pull/15945)]
* Improved Lua's `Beacon` API. [[#15785](https://github.com/OpenRA/OpenRA/pull/15785)]
* Improved `ActorTags` debug option to show child activities as well. [[#16401](https://github.com/OpenRA/OpenRA/pull/16401)]
* Improved font size calculation and use it for default LabelWidget `VAlign`. [[#16485](https://github.com/OpenRA/OpenRA/pull/16485)]
* Added `--refresh-map` utility command. [[#16448](https://github.com/OpenRA/OpenRA/pull/16448)]
* Added `playerexperience` developer cheat. [[#16471](https://github.com/OpenRA/OpenRA/pull/16471)]
* Added `IPreventMapSpawn` interface to allow traits to prevent specific map-placed actors from spawning. [[#15929](https://github.com/OpenRA/OpenRA/pull/15929)]
* Added support for custom selection rollover effects. [[#15805](https://github.com/OpenRA/OpenRA/pull/15805)]
* Added faction specific tooltip backgrounds. [[#16359](https://github.com/OpenRA/OpenRA/pull/16359)]
* Added `AddFactionSuffixLogic` support for `ProductionTabsWidget` and `BackgroundWidget`. [[#16359](https://github.com/OpenRA/OpenRA/pull/16359)]
* Added support for arbitrary objective type names. [[#16277](https://github.com/OpenRA/OpenRA/pull/16277)]
* Added Sound.Play overloads that play a random sound from a list. [[#16391](https://github.com/OpenRA/OpenRA/pull/16391)]
* Added support for delaying bots building specific buildings or units. [[#16091](https://github.com/OpenRA/OpenRA/pull/16091)]
* Added a `SpawnActorEffect`. [[#16015](https://github.com/OpenRA/OpenRA/pull/16015)]
* Added `OnAnyProduction` and `OnSold` lua triggers. [[#16300](https://github.com/OpenRA/OpenRA/pull/16300)]
* Added the authentication fingerprint to replay metadata. [[#16293](https://github.com/OpenRA/OpenRA/pull/16293)]
* Added `INotifyMoving` interface that allows traits to be notified about actor movement. [[#15675](https://github.com/OpenRA/OpenRA/pull/15675), [#16385](https://github.com/OpenRA/OpenRA/pull/16385)]
* Added `FireClusterWarhead` for cluster weapons. [[16363](https://github.com/OpenRA/OpenRA/pull/16363)]
* Added Lua API endpoints for time limits. [[#16317](https://github.com/OpenRA/OpenRA/pull/16317)]
* Merged `AnimatedBeacon` effect into `Beacon` effect. [[#16006](https://github.com/OpenRA/OpenRA/pull/16006)]
* Changed minimum required .NET version to 4.7.2 (on Windows). [[#16324](https://github.com/OpenRA/OpenRA/pull/16324)]
* Removed System.Drawing and SharpFont dependencies. [[#15930](https://github.com/OpenRA/OpenRA/pull/15930), [#16218](https://github.com/OpenRA/OpenRA/pull/16218), [#15973](https://github.com/OpenRA/OpenRA/pull/15973), [#16281](https://github.com/OpenRA/OpenRA/pull/16281), [#16264](https://github.com/OpenRA/OpenRA/pull/16015), [#16291](https://github.com/OpenRA/OpenRA/pull/16291), [#16286](https://github.com/OpenRA/OpenRA/pull/16286), [#16272](https://github.com/OpenRA/OpenRA/pull/16272), [#16279](https://github.com/OpenRA/OpenRA/pull/16279)]
* Removed deprecated `TargetLocation` from `Order`. [[#15891](https://github.com/OpenRA/OpenRA/pull/15891), [#16288](https://github.com/OpenRA/OpenRA/pull/16288)]
* Changed many Actor activities to be internally consistent and remove many bugs. [[#16206](https://github.com/OpenRA/OpenRA/pull/16206), [#16246](https://github.com/OpenRA/OpenRA/pull/16246), [#16348](https://github.com/OpenRA/OpenRA/pull/16348), [#16349](https://github.com/OpenRA/OpenRA/pull/16349), [#16352](https://github.com/OpenRA/OpenRA/pull/16352), [#16354](https://github.com/OpenRA/OpenRA/pull/16354), [#16364](https://github.com/OpenRA/OpenRA/pull/16364), [#16365](https://github.com/OpenRA/OpenRA/pull/16365), [#16374](https://github.com/OpenRA/OpenRA/pull/16374), [#16379](https://github.com/OpenRA/OpenRA/pull/16379), [#16476](https://github.com/OpenRA/OpenRA/pull/16476), [#16382](https://github.com/OpenRA/OpenRA/pull/16382), [#16417](https://github.com/OpenRA/OpenRA/pull/16417)]
* Trait Changes:
   * `Aircraft`: Added support for crushing and collecting crates, occupy space when landed. [[#16315](https://github.com/OpenRA/OpenRA/pull/16315)]
   * `AnnounceOnSeen`: Updated description to document the dependency on `EnemyWatcher`. [[#16029](https://github.com/OpenRA/OpenRA/pull/16029)]
   * `AppearsOnMapPreview `: Added trait. [[#15731](https://github.com/OpenRA/OpenRA/pull/15731)]
   * `AttackAircraft`: Refactored, added opportunity fire support. [[#16369](https://github.com/OpenRA/OpenRA/pull/16369)]
   * `AutoTargetPriority`: Added `ValidStances` field. [[#16343](https://github.com/OpenRA/OpenRA/pull/16343)]
   * `CapturableProgressBar`: Fixed filename, made trait conditional. [[#16303](https://github.com/OpenRA/OpenRA/pull/16303)]
   * `CapturableProgressBlink`: Fixed filename, made trait conditional. [[#16303](https://github.com/OpenRA/OpenRA/pull/16303)]
   * `CaptureProgressBar`: Fixed filename, made trait conditional. [[#16303](https://github.com/OpenRA/OpenRA/pull/16303)]
   * `ClassicProductionQueue`: Now supports queue groups. [[#16415](https://github.com/OpenRA/OpenRA/pull/16415)]
   * `EngineerRepair`: Fixed stances support, made trait conditional, added `Types`, `RepairSounds`, `Cursor` and `RepairBlockedCursor` properties. [[#16407](https://github.com/OpenRA/OpenRA/pull/16407)]
   * `EngineerRepairable`: Added `Types` for matching with `EngineerRepair`. [[#16407](https://github.com/OpenRA/OpenRA/pull/16407)]
   * `ExperienceTrickler`: Added trait. [[#16228](https://github.com/OpenRA/OpenRA/pull/16228)]
   * `GrantConditionOnDeploy`: Changed `DeploySound` and `UndeploySound` to `DeploySounds` and `UndeploySounds` to support random variations. [[#16255](https://github.com/OpenRA/OpenRA/pull/16255), [#16301](https://github.com/OpenRA/OpenRA/pull/16301)]
   * `GrantConditionOnDeploy`: Added support for voice on deploy order. [[#16431](https://github.com/OpenRA/OpenRA/pull/16431)]
   * `GrantConditionOnHealth`: Added trait. [[#16224](https://github.com/OpenRA/OpenRA/pull/16224)]
   * `GrantConditionOnMovement`: Replaced `ConsiderVerticalMovement` with `ValidMovementTypes`. [[#15675](https://github.com/OpenRA/OpenRA/pull/15675)]
   * `GrantExternalConditionCrateAction`: Added ability to grant condition multiple times. [[#15899](https://github.com/OpenRA/OpenRA/pull/15899)]
   * `Harvester`: Added `BaleUnloadAmount` to provide additional control to unload speed. [[#16226](https://github.com/OpenRA/OpenRA/pull/16226)]
   * `Hovers`: Polished code and added several configuration options. [[#16261](https://github.com/OpenRA/OpenRA/pull/16261)]
   * `JamsMissiles`: Added `RequiresCondition` support to disable jamming. [[#16225](https://github.com/OpenRA/OpenRA/pull/16225)]
   * `Mobile`: Changed from conditional to pausable-conditional. [[#16262](https://github.com/OpenRA/OpenRA/pull/16262), [#16410](https://github.com/OpenRA/OpenRA/pull/16410)]
   * `Mobile`: Removed `AlwaysConsiderTurnAsMove` in favour of setting `ValidMovementTypes` on `WithMoveAnimation` and `GrantConditionOnMovement`. [[#15675](https://github.com/OpenRA/OpenRA/pull/15675)]
   * `NukePower`: Added `Trail*` properties to support sprite trails. [[#16399](https://github.com/OpenRA/OpenRA/pull/16399), [#16546](https://github.com/OpenRA/OpenRA/pull/16546)]
   * `NukePower`: Added `DetonationAltitude` and `RemoveMissileOnDetonation`. [[16363](https://github.com/OpenRA/OpenRA/pull/16363)]
   * `PlaceSimpleBeacon`: Merged into `PlaceBeacon`. [[#16006](https://github.com/OpenRA/OpenRA/pull/16006)]
   * `ProductionCostMultiplier`: Added trait. [[#15305](https://github.com/OpenRA/OpenRA/pull/15305)]
   * `ProductionTimeMultiplier`: Added trait. [[#15305](https://github.com/OpenRA/OpenRA/pull/15305)]
   * `Repairable`: Renamed the `RepairBuildings` field to `RepairActors`. [[#16266](https://github.com/OpenRA/OpenRA/pull/16266)]
   * `RepairableNear`: Renamed the `Buildings` field to `RepairActors`. [[#16266](https://github.com/OpenRA/OpenRA/pull/16266)]
   * `Sellable`: Added `ShowTooltipText` to hide "Refund" tooltip text. [[#16227](https://github.com/OpenRA/OpenRA/pull/16227)]
   * `TakeCover`: Changed to be conditional. [[#15809](https://github.com/OpenRA/OpenRA/pull/15809)]
   * `WitHarvestAnimation`: Repaced `PrefixByFullness` with a new `WithHarvesterSpriteBody` trait. [[#16298](https://github.com/OpenRA/OpenRA/pull/16298)]
   * `WithRangeCircle`: Changed to be conditional. [[#16223](https://github.com/OpenRA/OpenRA/pull/16223)]

### Compiling
* Refactored and unified Windows and mono build systems. [[#16451](https://github.com/OpenRA/OpenRA/pull/16451), [#16537](https://github.com/OpenRA/OpenRA/pull/16537), [#16529](https://github.com/OpenRA/OpenRA/pull/16529), [#16345](https://github.com/OpenRA/OpenRA/pull/16345), [#16511](https://github.com/OpenRA/OpenRA/pull/16511), [#16527](https://github.com/OpenRA/OpenRA/pull/16527)]
* Fixed `make check` crash when compiled using `msbuild`-based tools on macOS/Linux. [[#16196](https://github.com/OpenRA/OpenRA/pull/16196), [#16248](https://github.com/OpenRA/OpenRA/pull/16248)]
* Improved reliability of NuGet dependency fetching on Windows. [[#16276](https://github.com/OpenRA/OpenRA/pull/16276)]
* Replaced legacy StyleCop(Plus) with StyleCopAnalyzers. [[#16506](https://github.com/OpenRA/OpenRA/pull/16506), [#16521](https://github.com/OpenRA/OpenRA/pull/16521)]

### Packaging
* Added a minimal mono runtime environment to the Linux Appimages and OS X DMG files. [[#16316](https://github.com/OpenRA/OpenRA/pull/16316), [#16319](https://github.com/OpenRA/OpenRA/pull/16319)]
* Added support for finding native Lua libraries on PPC64 and ARM64 architectures. [[#16329](https://github.com/OpenRA/OpenRA/pull/16329)]
* Updated the bundled SharpZipLib library to version 1.1.0. [[#16366](https://github.com/OpenRA/OpenRA/pull/16366)]

### Documentation
* Fixed auto-generation of wiki documents. [[#16333](https://github.com/OpenRA/OpenRA/pull/16333)]
* Added references to Code of Conduct. [[#16487](https://github.com/OpenRA/OpenRA/pull/16487)]