This is the changelog for the _upcoming stable release_. The [changelog for the development branch](Changelog (bleed)) can be found separately.  Additionally, changes from earlier releases can be found on the [historical changelogs](https://github.com/OpenRA/OpenRA/wiki/Historical-Changelogs) page.

Next Release
------------

**General Improvements**

* Fixed floating text being visible above the shroud with fog disabled. [[#12144](https://github.com/OpenRA/OpenRA/pull/12144)]
* Fixed the Audio Device settings showing unknown characters. [[#12167](https://github.com/OpenRA/OpenRA/pull/12167)]
* Fixed health bars being visible for actors that should not have them. [[#12169](https://github.com/OpenRA/OpenRA/pull/12169)]
* Fixed range circles being invisible when related traits are ordered unconventionally. [[#12168](https://github.com/OpenRA/OpenRA/pull/12168)]
* Fixed AI failing to deploy MCVs if there are no construction yards left. [[#12214](https://github.com/OpenRA/OpenRA/pull/12214)]

**Tiberian Dawn**

* Removed the AI's ability to use engineers. [[#12212](https://github.com/OpenRA/OpenRA/pull/12212)]

**Red Alert**

* Fixed range circles being invisible on Desert Rats. [[#12168](https://github.com/OpenRA/OpenRA/pull/12168)]
* Fixed crash in some missions caused by yaks trying to attack invalid targets. [[#12160](https://github.com/OpenRA/OpenRA/pull/12160), [#12220](https://github.com/OpenRA/OpenRA/pull/12220)]
* Fixed units captured by the player still acting out scripted orders in the Evacuation mission. [[#1298](https://github.com/OpenRA/OpenRA/pull/12198)]
* Removed the AI's ability to use engineers, mechanics and medic. [[#12212](https://github.com/OpenRA/OpenRA/pull/12212)]

**Dune 2000**

* Added support for installation from an older/alternative D2k release. [[#12219](https://github.com/OpenRA/OpenRA/pull/12219)]

Playtest-20161001
------------------

**General Improvements**

* Fixed an issue with the income graph display in the observer stats window. [[#11970](https://github.com/OpenRA/OpenRA/pull/11970)]
* Fixed missing support power speech notifications. [[#11989](https://github.com/OpenRA/OpenRA/pull/11989)]
* Fixed spacing on the score screen player list across all mods. [[#11990](https://github.com/OpenRA/OpenRA/pull/11990)]
* Fixed TFD disc not being detected on OS X. [[#12030](https://github.com/OpenRA/OpenRA/pull/12030)]
* Fixed hotkeys for closing the chat window in replays. [[#12036](https://github.com/OpenRA/OpenRA/pull/12036)]
* Fixed an issue that could make helipads and service depots un-sellable. [[#12051](https://github.com/OpenRA/OpenRA/pull/12051)]
* Fixed some issues related to aircraft reloading. [[#11982](https://github.com/OpenRA/OpenRA/pull/11982), [#12102](https://github.com/OpenRA/OpenRA/pull/12102)]
* Fixed an issue that could cause music tracks to stop/skip. [[#12041](https://github.com/OpenRA/OpenRA/pull/12041)]
* Fixed a number of issues affecting game servers. [[#12026](https://github.com/OpenRA/OpenRA/pull/12026), [#12066](https://github.com/OpenRA/OpenRA/pull/12066), [#12074](https://github.com/OpenRA/OpenRA/pull/12074), [#12075](https://github.com/OpenRA/OpenRA/pull/12075), [#12076](https://github.com/OpenRA/OpenRA/pull/12076)]
* Fixed crash when launching from a different directory than the game binary. [[#12027](https://github.com/OpenRA/OpenRA/pull/12027)]
* Fixed crash when attempting to load a replay with incorrect permissions. [[#12038](https://github.com/OpenRA/OpenRA/pull/12038)]
* Fixed not being able to cancel the beacon placement mode. [[#12071](https://github.com/OpenRA/OpenRA/pull/12071)]
* Fixed sprite control group decoration position. [[#12079](https://github.com/OpenRA/OpenRA/pull/12079)]
* Fixed being able to repair stuck units from long distance. [[#12085](https://github.com/OpenRA/OpenRA/pull/12085)]
* Fixed a desync related to smudges. [[#12094](https://github.com/OpenRA/OpenRA/pull/12094)]
* Fixed an integer overflow during 3D coordinate calculations. [[#12107](https://github.com/OpenRA/OpenRA/pull/12107)]
* Fixed a crash when the client receives an unknown order. [[#12116](https://github.com/OpenRA/OpenRA/pull/12116)]
* Added timestamps to the filenames of exception and syncreport logfiles. [[#11985](https://github.com/OpenRA/OpenRA/pull/11985), [#12056](https://github.com/OpenRA/OpenRA/pull/12056), [#12077](https://github.com/OpenRA/OpenRA/pull/12077)]
* Added a chat notification reporting (co-op) mission briefings to the multiplayer lobby. [[#11993](https://github.com/OpenRA/OpenRA/pull/11993)]
* Changed the names of the two fullscreen modes to clarify their purpose. [[#12050](https://github.com/OpenRA/OpenRA/pull/12050)]

**Tiberian Dawn**

* Fixed some sandbag and chainlink walls being owned by the neutral player in GDI07. [[#11994](https://github.com/OpenRA/OpenRA/pull/11994)]
* Fixed "Jump to last radar event" hotkey not working for spectators. [[#12021](https://github.com/OpenRA/OpenRA/pull/12021)]
* Fixed AI to not produce units with captured factories in Nod missions. [[#12084](https://github.com/OpenRA/OpenRA/pull/12084)]
* Removed unused `Paradrop` trait from the C17 cargo plane. [[#11992](https://github.com/OpenRA/OpenRA/pull/11992)]

**Red Alert**

* Fixed a crash when spies are evacuated in the "Exodus" mission. [[#12046](https://github.com/OpenRA/OpenRA/pull/12046)]
* Fixed enemy missiles not being deflected by Mobile Radar Jammers. [[#11983](https://github.com/OpenRA/OpenRA/pull/11983)]
* Changed Balancing:
  * Reduced Camo pillbox health from 600 to 450. [[#12040](https://github.com/OpenRA/OpenRA/pull/12040)]
  * Increased mammoth tank speed from 42 to 50. [[#12040](https://github.com/OpenRA/OpenRA/pull/12040)]
  * Reduced Missile Sub price from 2400 to 2000. [[#12106](https://github.com/OpenRA/OpenRA/pull/12106)]
  * Reduced Missile Sub turn speed from 3 to 2. [[#12106](https://github.com/OpenRA/OpenRA/pull/12106)]
  * Reduced Missile Sub ground missile damage from 300 to 250. [[#12106](https://github.com/OpenRA/OpenRA/pull/12106)]
  * Increased Missile Sub ground missile speed and lowered angle. [[#12106](https://github.com/OpenRA/OpenRA/pull/12106)]
  * Added AA missile to Missile Sub for basic AA capability. [[#12106](https://github.com/OpenRA/OpenRA/pull/12106)]
  * Added ability for spies to infiltrate and reveal fake buildings. [[#12086](https://github.com/OpenRA/OpenRA/pull/12086)]

**Dune 2000**

* Changed Balancing:
  * Fixed the `Sardaukar`'s prerequisites. [[#12003](https://github.com/OpenRA/OpenRA/pull/12003)]
* Fixed the admin indicator in the lobby being cut off. [[#12080](https://github.com/OpenRA/OpenRA/pull/12080)]

**Engine / Modding**

* Fixed chevrons being invisible in mods with heightmap terrain. [[#12070](https://github.com/OpenRA/OpenRA/pull/12070)]
* Changed `AttackBomber` to be heightmap-aware. [[#11916](https://github.com/OpenRA/OpenRA/pull/11916)]
* Renamed the `campaign-disable-experience.yaml` files to `disable-player-experience.yaml`. [[#12037](https://github.com/OpenRA/OpenRA/pull/12037)]

**Packaging & Utility**

* Fixed --check-yaml failing for packaged maps. [[#12029](https://github.com/OpenRA/OpenRA/pull/12029)]

Playtest-20160904
------------------

**General Improvements**

* Fixed a persistent crash-on-start after selecting the "Output disabled" audio device option. [[11757](https://github.com/OpenRA/OpenRA/pull/11757), [#11878](https://github.com/OpenRA/OpenRA/pull/11878)]
* Fixed a crash when opening the in-game menu (hitting `ESC` very often). [[#11404](https://github.com/OpenRA/OpenRA/pull/11404)]
* Fixed a crash when opening the settings menu on systems that have audio devices containing special characters. [[#11183](https://github.com/OpenRA/OpenRA/pull/11183)]
* Fixed a crash in the replay browser when a player manually installs replays from a different mod. [[#11241](https://github.com/OpenRA/OpenRA/pull/11241)]
* Fixed a crash when hovering over a players name in the score screen after the player has disconnected. [[#11447](https://github.com/OpenRA/OpenRA/pull/11447)]
* Fixed the screen border and other UI disappearing prematurely when starting a mission or replay. [[#11370](https://github.com/OpenRA/OpenRA/pull/11370)]
* Fixed an exploit that allowed C4 demolition to be cancelled by packup a construction yard. [[#11257](https://github.com/OpenRA/OpenRA/pull/11257)]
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
* Added a new game content installer, with support for FMVs, expansion disks, and the Origin digital installs. [[#11375](https://github.com/OpenRA/OpenRA/pull/11375), [#11458](https://github.com/OpenRA/OpenRA/pull/11458), [#11461](https://github.com/OpenRA/OpenRA/pull/11461), [#11462](https://github.com/OpenRA/OpenRA/pull/11462), [#11467](https://github.com/OpenRA/OpenRA/pull/11467), [#11475](https://github.com/OpenRA/OpenRA/pull/11475), [#11522](https://github.com/OpenRA/OpenRA/pull/11522), [#11536](https://github.com/OpenRA/OpenRA/pull/11536), [#11545](https://github.com/OpenRA/OpenRA/pull/11545), [#11623](https://github.com/OpenRA/OpenRA/pull/11623), [#11654](https://github.com/OpenRA/OpenRA/pull/11654), [#11745](https://github.com/OpenRA/OpenRA/pull/11745), [#11771](https://github.com/OpenRA/OpenRA/pull/11771), [#11842](https://github.com/OpenRA/OpenRA/pull/11842), [#11890](https://github.com/OpenRA/OpenRA/pull/11890), [#11961](https://github.com/OpenRA/OpenRA/pull/11961)]
* Added hotkeys for the music player, map-position bookmarks, moving to map edges, and queuing five units at once. [[#11118](https://github.com/OpenRA/OpenRA/pull/11118), [#11136](https://github.com/OpenRA/OpenRA/pull/11136), [#11130](https://github.com/OpenRA/OpenRA/pull/11130), [#11298](https://github.com/OpenRA/OpenRA/pull/11298), [#11604](https://github.com/OpenRA/OpenRA/pull/11604)]
* Added support for configuring the scroll behavior for middle- and right-mouse buttons. [[#11148](https://github.com/OpenRA/OpenRA/pull/11148)]
* Added timestamps to exception logs. [[#11589](https://github.com/OpenRA/OpenRA/pull/11589)]
* Added a ready checkbox for spectating admins in the lobby. [[#11559](https://github.com/OpenRA/OpenRA/pull/11559)]
* Added support for player experience ("score" based on more than just kills/deaths) tracking. [[#11627](https://github.com/OpenRA/OpenRA/pull/11627/), [#11723](https://github.com/OpenRA/OpenRA/pull/11723), [#11902](https://github.com/OpenRA/OpenRA/pull/11902)]
* Added spectators to the player list. [[#11952](https://github.com/OpenRA/OpenRA/pull/11952)]
/pull/11605)]
* Improved behaviour of the lobby options: improved notifications and customizations persist between map changes. [[#11152](https://github.com/OpenRA/OpenRA/pull/11152), [#11176](https://github.com/OpenRA/OpenRA/pull/11176), [#11364](https://github.com/OpenRA/OpenRA/pull/11364), [#11451](https://github.com/OpenRA/OpenRA/pull/11451), [#11556](https://github.com/OpenRA/OpenRA/pull/11556), [#11705](https://github.com/OpenRA/OpenRA/pull/11705), [#11838](https://github.com/OpenRA/OpenRA/pull/11838)]
* Improved behaviour of the server password dialog. [[#11533](https://github.com/OpenRA/OpenRA/pull/11533)]
* Improved unit pathfinding and movement behaviour. [[#11470](https://github.com/OpenRA/OpenRA/pull/11470), [#11776](https://github.com/OpenRA/OpenRA/pull/11776), [#11788](https://github.com/OpenRA/OpenRA/pull/11788), [#11889](https://github.com/OpenRA/OpenRA/pull/11889)]
* Improved behaviour of civilians and other wandering units. [[#11515](https://github.com/OpenRA/OpenRA/pull/11515)]
* Improved aircraft reloading behaviour. [[#11393](https://github.com/OpenRA/OpenRA/pull/11393), [#11956](https://github.com/OpenRA/OpenRA/pull/11956)]
* Improved AI behaviour of MCVs and production. [[#11463](https://github.com/OpenRA/OpenRA/pull/11463), [#11807](https://github.com/OpenRA/OpenRA/pull/11807)]
* Improved UPnP support for hosting local servers. [[#11286](https://github.com/OpenRA/OpenRA/pull/11286), [#11535](https://github.com/OpenRA/OpenRA/pull/11535), [#11580](https://github.com/OpenRA/OpenRA/pull/11580), [#11602](https://github.com/OpenRA/OpenRA/pull/11602), [#11694](https://github.com/OpenRA/OpenRA/pull/11694), [#11783](https://github.com/OpenRA/OpenRA/pull/11783), [#11832](https://github.com/OpenRA/OpenRA/pull/11832)]
* Improved shading around player-colored text to improve contrast. [[#11693](https://github.com/OpenRA/OpenRA/pull/11693)]
* Changed smudges/craters to not spawn under structures or vehicles. [[#11592](https://github.com/OpenRA/OpenRA/pull/11592), [#11207](https://github.com/OpenRA/OpenRA/pull/11207), [#11721](https://github.com/OpenRA/OpenRA/pull/11721), [#11924](https://github.com/OpenRA/OpenRA/pull/11924)]
* Changed tactical overlays (beacons, rallypoints etc.) to draw above the fog and shroud when spawned on a revealed cell. [[#11862](https://github.com/OpenRA/OpenRA/pull/11862), [#11888](https://github.com/OpenRA/OpenRA/pull/11888), [#11901](https://github.com/OpenRA/OpenRA/pull/11901)]
* Changed the hide map crate to not be available when explored map is enabled. [[#11473](https://github.com/OpenRA/OpenRA/pull/11473)]
* Changed `Basic` and `Combat` observer stats to include `Assets Destroyed/Lost` instead of the `K/D` ratio. [[#11645](https://github.com/OpenRA/OpenRA/pull/11645)]
* Changed screenshot filenames to include milliseconds. [[#11790](https://github.com/OpenRA/OpenRA/pull/11790)]

**Tiberian Dawn**

* Fixed the AI not building repair pads, preventing it from building replacement MCVs. [[#11059](https://github.com/OpenRA/OpenRA/pull/11059)]
* Fixed incorrect player color in the guard tower make animation. [[#11245](https://github.com/OpenRA/OpenRA/pull/11245)]
* Fixed a collection of mission script and polish issues. [[#11302](https://github.com/OpenRA/OpenRA/pull/11302), [#11303](https://github.com/OpenRA/OpenRA/pull/11303), [#11328](https://github.com/OpenRA/OpenRA/pull/11328), [#11329](https://github.com/OpenRA/OpenRA/pull/11329), [#11399](https://github.com/OpenRA/OpenRA/pull/11399), [#11634](https://github.com/OpenRA/OpenRA/pull/11634), [#11680](https://github.com/OpenRA/OpenRA/pull/11680)]
* Fixed Nod delivery aircraft circling at the edge of the map. [[#11871](https://github.com/OpenRA/OpenRA/pull/11871)]
* Fixed the artillery explosion sound. [[#11592](https://github.com/OpenRA/OpenRA/pull/11592)]
* Fixed incorrect position of the "sound muted" label in the music player. [[#11906](https://github.com/OpenRA/OpenRA/pull/11906)]
* Added missions GDI 7 and Nod 7a, 7b, 7c, 8a, 8b and 9 [[#11090](https://github.com/OpenRA/OpenRA/pull/11090), [#11094](https://github.com/OpenRA/OpenRA/pull/11094), [#11235](https://github.com/OpenRA/OpenRA/pull/11235), [#11368](https://github.com/OpenRA/OpenRA/pull/11368) [#11281](https://github.com/OpenRA/OpenRA/pull/11281), [#11280](https://github.com/OpenRA/OpenRA/pull/11280), [#11283](https://github.com/OpenRA/OpenRA/pull/11283), [#11306](https://github.com/OpenRA/OpenRA/pull/11306), [#11347](https://github.com/OpenRA/OpenRA/pull/11347), [#11471](https://github.com/OpenRA/OpenRA/pull/11471)]
* Added support for flame weapons igniting trees. [[#11180](https://github.com/OpenRA/OpenRA/pull/11180)]
* Added civilian actors Moebius, Chan and Delphi for use in missions. [[#11397](https://github.com/OpenRA/OpenRA/pull/11397)]
* Added ability to capture buildings to the "Cabal" AI. [[#11417](https://github.com/OpenRA/OpenRA/pull/11417), [#11812](https://github.com/OpenRA/OpenRA/pull/11812), [#11814](https://github.com/OpenRA/OpenRA/pull/11814)]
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

**Red Alert**

* Fixed a crash when loading/unloading pillboxes while they force fire. [[#11577](https://github.com/OpenRA/OpenRA/pull/11577)]
* Fixed the prerequisite of the supply truck being displayed. [[#11231](https://github.com/OpenRA/OpenRA/pull/11231/)]
* Fixed minelayer reloading sound being heard by everyone. [[#11236](https://github.com/OpenRA/OpenRA/issues/11236)]
* Fixed sound of exploding V2 rocket launchers. [[#11292](https://github.com/OpenRA/OpenRA/pull/11292)]
* Fixed giant ants and zombies being able to be trained from kennel. [[#11944](https://github.com/OpenRA/OpenRA/pull/11944)]
* Fixed dogs being able to instantly kill giant ants. [[#11945](https://github.com/OpenRA/OpenRA/pull/11945)]
* Fixed footprints of several tall structures. [[#11373](https://github.com/OpenRA/OpenRA/pull/11373)]
* Fixed a collection of mission script and polish issues. [[#11361](https://github.com/OpenRA/OpenRA/pull/11361), [#11666](https://github.com/OpenRA/OpenRA/pull/11666), [#11800](https://github.com/OpenRA/OpenRA/pull/11800), [#11930](https://github.com/OpenRA/OpenRA/pull/11930), [#11636](https://github.com/OpenRA/OpenRA/pull/11636)]
* Fixed incorrect GPS icon positions for units inside transports. [[#11867](https://github.com/OpenRA/OpenRA/pull/11867)]
* Fixed incorrectly displayed bounty values for units inside transports. [[#11868](https://github.com/OpenRA/OpenRA/pull/11868)]
* Added support for flame weapons igniting trees. [[#11377](https://github.com/OpenRA/OpenRA/pull/11377), [#11408](https://github.com/OpenRA/OpenRA/pull/11408), [#11696](https://github.com/OpenRA/OpenRA/pull/11696)]
* Added a "Lonestar AI" to Fort Lonestar. [[#10946](https://github.com/OpenRA/OpenRA/pull/10946/)]
* Added gate actors for mappers. [[#10613](https://github.com/OpenRA/OpenRA/pull/10613), [#11369](https://github.com/OpenRA/OpenRA/pull/11369)]
* Added the co-op missions "Evacuation", "Exodus" and "Infiltration" (ported to Lua). [[#11316](https://github.com/OpenRA/OpenRA/pull/11316), [#11679](https://github.com/OpenRA/OpenRA/pull/11679), [#11702](https://github.com/OpenRA/OpenRA/pull/11702)]
* Added a fake service depot to France. [[#11379](https://github.com/OpenRA/OpenRA/pull/11379)]
* Added ability to capture buildings to the "Rush" AI. [[#11417](https://github.com/OpenRA/OpenRA/pull/11417), [#11812](https://github.com/OpenRA/OpenRA/pull/11812), [#11814](https://github.com/OpenRA/OpenRA/pull/11814)]
* Added group order support to mine layers. [[#11801](https://github.com/OpenRA/OpenRA/pull/11801)]
* Added new singleplayer mission Allies 04. [[#11658](https://github.com/OpenRA/OpenRA/pull/11658)]
* Added new GPS icons for the oil derrick, hospital and biolab tech buildings. [[#11883](https://github.com/OpenRA/OpenRA/pull/11883)]
* Added showing the accumulated bounty for transports carrying passengers. [[#11868](https://github.com/OpenRA/OpenRA/pull/11868)]
* Improved smoothness of keyboard and screen-edge scrolling. [[#11605](https://github.com/OpenRA/OpenRA/pull/11605)]
* Changed shroud to get explored on first GPS launch, ignoring power/radar. [[#11968](https://github.com/OpenRA/OpenRA/pull/11968)]
* Changed the order of fake buildings in the build palette to match their real counterparts. [[#11379](https://github.com/OpenRA/OpenRA/pull/11379)]
* Changed RA grenadier UI ordering. [[#11330](https://github.com/OpenRA/OpenRA/pull/11330/)]
* Changed the 'Training' sound to 'Building' for all queues except Infantry. [[#11635](https://github.com/OpenRA/OpenRA/pull/11635)]
* Changed the flak truck's weapon to use the flak explosion animation against ground targets. [[#11411](https://github.com/OpenRA/OpenRA/pull/11411)]
* Changed civilians to slowly wander around the map. [[#11520](https://github.com/OpenRA/OpenRA/pull/11520)]
* Improved visibility of support power times for dark player colors. [[#11647](https://github.com/OpenRA/OpenRA/pull/11647)]
* Removed some unused sprite sequence definitions. [[#11680](https://github.com/OpenRA/OpenRA/pull/11680)]
* Removed some unused actors from a couple of missions. [[#11704](https://github.com/OpenRA/OpenRA/pull/11704)]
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

**Dune 2000**

* Fixed the grenadier's attack and stand animations. [[#11965](https://github.com/OpenRA/OpenRA/pull/11965/)]
* Fixed the creeps base on the Dune 2000 shellmap being in low power mode. [[#11342](https://github.com/OpenRA/OpenRA/pull/11342/)]
* Fixed a crash when loading the shellmap in the map editor. [[#11290](https://github.com/OpenRA/OpenRA/pull/11290)]
* Fixed craters not appearing on top of concrete slabs. [[#11207](https://github.com/OpenRA/OpenRA/pull/11207)]
* Fixed tiling errors in the map "Desert Twister". [[#11780](https://github.com/OpenRA/OpenRA/pull/11780)]
* Fixed Starport dropship circling at the edge of the map. [[#11871](https://github.com/OpenRA/OpenRA/pull/11871)]
* Fixed errors in the infantry sprite sequences. [[#11949](https://github.com/OpenRA/OpenRA/pull/11949)]
* Added the new maps "Lynch Pass" and "Cliffmaze". [[#11390](https://github.com/OpenRA/OpenRA/pull/11390), [#11511](https://github.com/OpenRA/OpenRA/pull/11511)]
* Added support for using a Gruntmods installation as a source for asset installation on Windows. [[#11587](https://github.com/OpenRA/OpenRA/pull/11587)]
* Added new mission Atreides 03b. [[#11706](https://github.com/OpenRA/OpenRA/pull/11706)]
* Improved the "Primary Building" tag rendering. [[#11565](https://github.com/OpenRA/OpenRA/pull/11565/)]
* Changed assets to require data from the v1.06 patch. [[#11587](https://github.com/OpenRA/OpenRA/pull/11587), [#11872](https://github.com/OpenRA/OpenRA/pull/11872)]
* Changed the trajectory of large missiles to be more ballistic. [[#11293](https://github.com/OpenRA/OpenRA/pull/11293/)]
* Changed balancing:
  * Increased elite unit healing rate [[#11586](https://github.com/OpenRA/OpenRA/pull/11586)]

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
* Improved customization options for support power speech notifications. [[#11483](https://github.com/OpenRA/OpenRA/pull/11483), [#11560](https://github.com/OpenRA/OpenRA/pull/11560)]
* Removed update rules for versions older than `release-20160508`. [[#11381](https://github.com/OpenRA/OpenRA/pull/11381)]
* Trait changes (use OpenRA.Utility to automatically update your mod rules):
  * Split `WithSpriteControlGroup` from `SelectionDecorations` and added a new `WithTextControlGroup` trait. [[#11621](https://github.com/OpenRA/OpenRA/pull/11621)]
  * Added a `WithTextDecoration` trait. [[#11565](https://github.com/OpenRA/OpenRA/pull/11565), [#11583](https://github.com/OpenRA/OpenRA/pull/11583)]
  * Renamed `C4Demolition` to `Demolition` and made the cursor configurable. [[#11294](https://github.com/OpenRA/OpenRA/pull/11294)]
  * Renamed `WithSmoke` to `WithDamageOverlay` and made the sequence not play in reverse. [[#11180](https://github.com/OpenRA/OpenRA/pull/11180)]
  * Renamed `FriendlyFire` on `GivesExperience` and `Stances` on `GivesBounty` to `ValidStances` [[#11561](https://github.com/OpenRA/OpenRA/pull/11561)]
  * Replaced `PoisonedByTiberium` and `DamagedWithoutFoundations` with a more general `DamagedByTerrain` trait. [[#11499](https://github.com/OpenRA/OpenRA/pull/11499), [#11653](https://github.com/OpenRA/OpenRA/pull/11653), [#11634](https://github.com/OpenRA/OpenRA/pull/11634)]
  * Replaced the `CustomBuildTimeValue` trait with `BuildDuration` and `BuildDurationModifier` fields on the `Buildable` trait. [[#11311](https://github.com/OpenRA/OpenRA/pull/11311)]
  * Replaced the `AlliedMissiles` boolean on `JamsMissiles` by a Stances field (`DeflectionStances`). [[#11900](https://github.com/OpenRA/OpenRA/pull/11900)]
  * Changed `Missile.RangeLimit` from duration (ticks) to distance (`WDist`). [[#11205](https://github.com/OpenRA/OpenRA/pull/11205)]
  * Changed the `ParticleDensityFactor` property of the `WeatherOverlay` trait from a floating-point number to an integer. [[#11641](https://github.com/OpenRA/OpenRA/pull/11641)]
  * Removed the `WithSpriteRotorOverlay` trait. `WithIdleOverlay` in conjunction with upgrades can be used to do the same thing.  There is no full upgrade rule, please have a look at the PR to see the necessary changes. [[#11435](https://github.com/OpenRA/OpenRA/pull/11435)]
  * Removed the legacy `PathfinderDebugOverlay` trait. [[#11882](https://github.com/OpenRA/OpenRA/pull/11882)]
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