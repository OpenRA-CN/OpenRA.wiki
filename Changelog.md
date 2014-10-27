Next Release
------------
**General Improvements (all mods):**

* Fixed a crash when double-clicking a replay with an unknown map. [#6800]
* Fixed missing slider thumb button. [#6814]
* Fixed being able to start missions with invalid rules. [#6832]
* Fixed passengers revealing shroud at their original position when exiting from a transport. [#6838]

**Red Alert:**

* Added mission Allies03a. [#6748]
* Added new KOTH map "Hopes Anchor". [#6841]
* Removed a number of maps that had various issues. [#6842]

**Tiberian Dawn:**

* Added more polishing to scripted missions. [#6835]
* Changed Recon Bike cost from 500$ to 600$. [#6825]

**Dune 2000:**

* Added new maps. [#6844]

**Utility and Packaging**

* Fixed breakage in the --png command. [#6847]

**Map editor:**

* Fixed crashes when encountering unknown tile templates. [#6824]

playtest-20141020
-----------------
**General Improvements (all mods):**

* Fixed tanks not crushing sandbags, fences etc. when driving over them at certain angles. [#6767]
* Fixed the loss of CTRL+NUMBER control groups when transforming units such as MCVs. [#6765]
* Overhauled the observer sidebar. [#6737]

**Red Alert:**
* Added objectives to the Intervention mission. [#6762]
* Added Monster Tank Madness mission. [#6552]
* Added additional sound effects. [#6799]

**Tiberian Dawn:**

* Fixed unsellable comm centers on missions nod03a and nod03b. [#6769]
* Fixed graphics glitches with the gunboat. [#6772]
* Added objectives to GDI04 missions. [#6762]

**Engine / Modding:**

* Fixed maps with invalid rules not being recognized as such and crashing the game. They will be flagged in the lobby as incompatible instead. [#6788]
* Improved memory usage. [#6758] 
* Improved Lua error handling and logging. [#6776]
* Added Lua API methods for building repairs, patrols, owner changes and unit production. [#6762]
* Removed the legacy Lua API. [#6786]

**Utility and Packaging**

* Added a new `--generate-dps-table` command that will calculate damage per second data for each type of actor and export it to a .csv file. [#6534]
* Added a `utility.cmd` script for better usability of the command line tool on Windows. [#6764]
* Move the crash-detection into external launchers. [#6791] 

playtest-20141012
-----------------
**General Improvements (all mods):**

* Fixed mine and explosion crate damage. [#6606]
* Fixed units teleporting into transports. [#6528, #6662]
* Fixed transport helicopters ignoring an unload order while they are flying. [#6690]
* Added a dynamic search field to the map chooser. [#6504, #6676]
* Added a button click sounds when operating scrollbars and dismissing drop-down panels. [#6621, #6623]
* Added a simpler tooltip display for single-player missions. [#6613]
* Added a new force-move order for entering transports that will cause units to enter nearby transports if the selected one is already full. [#6528]
* Improved the handling of unresponsive clients, who will now be dropped after 90 seconds without network traffic. [#6546]
* Changed turreted units to move their turret to face forward after they have finished attacking. [#6503]
* Changed harvesters to start harvesting when they are built from a factory. [#6634]
* Added a notification when new single-player objectives are added. [#6699]

**Red Alert:**

* Added mission objectives to single-player missions. [#6377, #6379]
* Added an invulnerability crate. [#6556]
* Changed demolition trucks to explode when targeted with an Iron Curtain. [#6556]
* Removed Tanya's ability to plant C4 on vehicles (for real this time). [#6607]
* Removed Tanya's ability to auto-target on her own in mission allies-01. [#6722]
* Added briefing videos to the campaign mission selector. [#6706]

**Tiberian Dawn:**

* Reduced volume of cash tick sounds. [#6627]
* Reduced Commando hit points from 200 to 150. [#6649]
* Added briefing videos to the campaign mission selector. [#6706]

**Engine / Modding:**

* Fixed issues with the new Lua API. [#6598, #6650, #6736]
* Fixed upgrade-disabled units being able to move. [#6653]
* Improved memory usage. [#6698] 
* Added Lua API methods for cell triggers and unit upgrades. [#6556, #6574]
* Added support for FMV (full-motion video) playback to the asset browser. [#6643]
* Added support for mods to add their own sprite format parsers in their mod dll. [#6673]
* Added additional trait documentation. [#6675, #6681]

**Utility and Packaging**

* Removed the obsolete `--transpose` command from the utility program. [#6673]

playtest-20140927
-----------------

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
* Fixed the AI using support powers on cloaked units that it can't see. [#6488]
* Fixed crashes that occurred on maps with a very small cordon. [#6334, #6548, #6550]
* Improved in-game menus. [#6059, #6335, #6360]
* Added a flashing effect to actors before they are demolished by C4. [#5904]
* Added notifications when the lobby options are changed. [#6108, #6217, #6446]
* Added configuration settings for the build palette hotkeys. [#6129]
* Added tab completion for player names and console commands. [#6281, #6347]
* Added weapon reload times decreasing and weapon accuracy increasing with rising experience/veterancy. [#6079, #6344, #6510]
* Added checks to prevent players from selecting colors that are too similar to other players or the terrain. [#6239, #6512]
* Added a debug option to show the amount of damage received by actors during attacks. [#6388]
* Added support for pasting text into input fields. [#6441]
* Added a setting to also zoom the mouse cursor when pixel doubling is enabled. [#6266]
* Changed replay maximum playback speed. [#5850]
* Changed the download dialog to scale units of measurement. [#6399]
* Changed the default lobby text focus to the chat text field. [#6053]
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
* Added updated versions of the maps Blitzkrieg and Poland Raid. [#6477]
* Added desert and snow variants for the gem mine. [#6477]
* Added cloak detection to all defensive buildings. [#6414]
* Changed planes/helicopters to build from the same production queue. [#6035]
* Players will now lose when they only have support buildings left on the map. [#6414]
* Changed price (and build time) of Yak and Hind from $1000 to $1350. [#6414]
* Changed Longbow hit points from 150 to 120. [#6414]
* Changed Hind hit points from 150 to 100. [#6414]
* Changed projectile speed of AA gun so it misses less often. [#6414]
* Removed Tanya's ability to plant C4 on vehicles. [#6414]
* Removed the ability to add bots to the Poland Raid and Burlesca maps, where they can have serious performance issues. [#6215]
* Changed defense queue production bar from sky blue to grey. [#6557]

**Tiberian Dawn:**

* Fixed a map glitch in Sea & Cake. [#6088]
* Fixed Apache's guns being blocked by walls. [#6194]
* Fixed a crash in single-player missions when a visceroid was spawned. [#6306]
* Fixed duplicated click sounds when selecting production tabs. [#6321]
* Added mission objectives to single-player missions. [#6284, #6324, #6325, #6326, #6327, #6328]
* Added statistics window, which will become available once a game has ended. [#6397]
* Added a "Civilian building captured" EVA notification. [#6451]
* Changed Flame Tank balance. [#6009]
* Changed Stealth Tank balance. [#6010]
* Changed damage within the hit area for Ion Cannon. [#5941]
* Changed the advanced power plant's footprint to match the original game. [#6230]
* Players will now lose when they only have support buildings left on the map. [#6414]

**Dune 2000:**

* Fixed some broken tiles, added another original map. [#6026]
* Fixed Atreides barracks build animation. [#6042]
* Fixed errors in infantry animations. [#6331, #6371, #6418]
* Added a new Arrakis logo for load screen and mod chooser. [#6091]
* Added tech level prerequisites to certain crates. [#6189]
* Added support for capturable technology. [#5891]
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
* Improved compression of all loose SHPs. [#5997]
* Improved configurability of infantry sequences. [#5973, #6396]
* Improved configurability of explosion effects. [#5937]
* Improved support for units dropping crates on death [#6152]
* Improved performance. [#5851, #5853, #5985]
* Improved the new Lua API. [#6059, #6188, #6201]
* Improved trait documentation. [#5999]
* Improved error messages when asset-download connections fail. [#6489]
* Added more flexibility to Missile logic. [#6471]
* Added much more flexibility to crate rewards. [#5921]
* Added support for an actor upgrade system to allow purchasing unit and building upgrades. [#6110, #6474]
* Added support for selling non-building actors. [#6065]
* Added support for IMA ADPCM audio. [#6173]
* Added support for the C&C Generals .big package format. [#6255]
* Added BuildAtProductionType parameter to restrict production to a specific factory. [#6035]
* Added MaxSpread parameter to warheads for more control over maximum area of damage. [#5941]
* Added `ClonesProducedUnits` trait that implements the RA2 cloning vat logic. [#5910]
* Added a `MovesToShroud` property to Mobile, Helicopter, and Plane to prevent move orders into the shroud. [#6022]
* Added a dedicated `Power` trait for specifying power usage / generation. [#6133]
* Added support for custom warhead types. [#6030]
* Added support for configurable infantry sub-cells in `mod.yaml`. [#6100]
* Added smarter and more configurable decisions on where the AI should place support powers. [#5867]
* Added diplomatic stance checks to weapons and warheads to control friendly fire. [#6162]
* Replaced `RemoveImmediately` trait with `RemoveOnConditions`, which can optionally also remove actors after a delay and/or when prerequisites are met. [#6109]
* Changed weapon versus definitions to use integer percentages (50 instead of 50%). [#6265]
* Renamed InfDeath attributes to DeathTypes. [#6372]
* Moved SellSounds from Building to Sellable. [#6362]
* Removed special case RenderInfantryProne and RenderInfantryPanic.  RenderInfantry now provides the required functionality. [#6224]

**Utility and Packaging**

* Fixed a crash when importing legacy maps. [#6143]
* Improved the OSX application package. [#6300, #6307, #6438, #6452]

release-20140722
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
* Changed ramps to be infantry only like