This is the changelog for the **next stable release**. The [[changelog for the development branch|Changelog (bleed)]] can be found separately.  Additionally, changes from earlier releases can be found on the [historical changelogs](https://github.com/OpenRA/OpenRA/wiki/Historical-Changelogs) page.

**Upcoming Hotfix Release**
-------------------------

### Gameplay Improvements

* Fixed a regression with queued deploy orders. [[#17614](https://github.com/OpenRA/OpenRA/pull/17614)]

### Red Alert

* Mission Fixes:
   * Fixed missing prerequisites structures are captured in Allies-05 and Monster Tank Madness. [[#17626](https://github.com/OpenRA/OpenRA/pull/17626)]

**Playtest 20200118**
-------------------------

### Gameplay Improvements

* Fixed an issue that could allow units to attack hidden targets. [[#17150](https://github.com/OpenRA/OpenRA/pull/17150)]
* Fixed a crash when loading a saved game. [[#17512](https://github.com/OpenRA/OpenRA/pull/17512)]
* Fixed Skirmish/Mission games failing to start if there are network connection issues. [[#17542](https://github.com/OpenRA/OpenRA/pull/17542)]
* Fixed missing team chat display in replays. [[#17381](https://github.com/OpenRA/OpenRA/pull/17381)]
* Fixed incorrect text color for (un)mute notifications. [[#17550](https://github.com/OpenRA/OpenRA/pull/17550)]
* Fixed harvester target line colors. [[#17576](https://github.com/OpenRA/OpenRA/pull/17576)]
* Fixed issues with aircraft targeting behaviour. [[#17524](https://github.com/OpenRA/OpenRA/pull/17524), [#17573](https://github.com/OpenRA/OpenRA/pull/17573)]
* Fixed attack move hotkey presses sometimes not registering. [[#17552](https://github.com/OpenRA/OpenRA/pull/17552)]
* Fixed issues with "Hardware" cursors on macOS and Windows. [[#17517](https://github.com/OpenRA/OpenRA/pull/17517)]
* Fixed line-building mode revealing the presence of walls under the shroud / fog. [[#17233](https://github.com/OpenRA/OpenRA/pull/17233)]
* Fixed a crash when launching the game without any sound outputs. [[#17245](https://github.com/OpenRA/OpenRA/pull/17245), [#17470](https://github.com/OpenRA/OpenRA/pull/17470)]
* Fixed a serious performance issue related to aircraft vision. [[#17397](https://github.com/OpenRA/OpenRA/pull/17397)]
* Improved the layout of the in-game menu. [[#16672](https://github.com/OpenRA/OpenRA/pull/16672)]
* AI improvements:
  * Fixed units endlessly shooting at dead buildings under the fog. [[#17298](https://github.com/OpenRA/OpenRA/pull/17298)]
  * Improved MCV control behaviour. [[#17276](https://github.com/OpenRA/OpenRA/pull/17276), [#17321](https://github.com/OpenRA/OpenRA/pull/17321)]
  * Improved naval unit control behaviour. [[#17309](https://github.com/OpenRA/OpenRA/pull/17309)]

### Red Alert

* Fixed gap-generation-related performance issues. [[#17449](https://github.com/OpenRA/OpenRA/pull/17449)]
* Fixed a rendering glitch with burning trees on Desert maps. [[#17372](https://github.com/OpenRA/OpenRA/pull/17372)]
* Fixed Forward Commands providing building radius while being captured. [[#17364](https://github.com/OpenRA/OpenRA/pull/17364)]
* Fixed Chronoshift "misfires" when units move out of the selection area. [[#17166](https://github.com/OpenRA/OpenRA/pull/17166)]
* Mission Fixes:
   * Fixed ant spawn location in the first Ants mission. [[#17451](https://github.com/OpenRA/OpenRA/pull/17451)]
   * Fixed that cell triggers could fire multiple times in Sarin Gas 2. [[#17420](https://github.com/OpenRA/OpenRA/pull/17420)]
   * Fixed missing prerequisites structures are captured in Allies-05 and Monster Tank Madness. [[#17626](https://github.com/OpenRA/OpenRA/pull/17626)]
* Changed sidebar build icon order. [[#16958](https://github.com/OpenRA/OpenRA/pull/16958)]
* Changed unit selection priorities. [[#16760](https://github.com/OpenRA/OpenRA/pull/16760)]

### Tiberian Dawn

* Removed stray "Hotkeys" label in the Input Settings panel. [[#17432](https://github.com/OpenRA/OpenRA/pull/17432)]
* Changed unit selection priorities. [[#16760](https://github.com/OpenRA/OpenRA/pull/16760)]

### Dune 2000

* Changed sidebar build icon order. [[#16966](https://github.com/OpenRA/OpenRA/pull/16966)]
* Changed unit selection priorities. [[#16760](https://github.com/OpenRA/OpenRA/pull/16760)]

### Engine and Modding

* Fixed crash in AutoTarget.HasValidTargetPriority. [[#17415](https://github.com/OpenRA/OpenRA/pull/17415)]
* Fixed mod-switching compatibility with older releases. [[#17557](https://github.com/OpenRA/OpenRA/pull/17557)]
* Fixed potential crashes in the Carryall logic. [[#17353](https://github.com/OpenRA/OpenRA/pull/17353), [#17363](https://github.com/OpenRA/OpenRA/pull/17363)]
* Changed support powers to be disabled after their owner is defeated. [[#17463](https://github.com/OpenRA/OpenRA/pull/17463)]
* Added MinRange support to AffectsShroud. [[#17449](https://github.com/OpenRA/OpenRA/pull/17449)]

### Packaging

* Removed the automatic GeoIP download from the build scripts. [[#17530](https://github.com/OpenRA/OpenRA/pull/17530), [#17535](https://github.com/OpenRA/OpenRA/pull/17535)]

**Release 20191117**
-------------------------

### UI and Gameplay Improvements

* Added support for saving and loading games in missions and skirmish. [[#16411](https://github.com/OpenRA/OpenRA/pull/16411), [#16419](https://github.com/OpenRA/OpenRA/pull/16419), [#16563](https://github.com/OpenRA/OpenRA/pull/16563), [#16979](https://github.com/OpenRA/OpenRA/pull/16979), [#17060](https://github.com/OpenRA/OpenRA/pull/17060), [#17068](https://github.com/OpenRA/OpenRA/pull/17068), [#17168](https://github.com/OpenRA/OpenRA/pull/17168), [#17179](https://github.com/OpenRA/OpenRA/pull/17179)]
* Added new building placement previews. [[#16553](https://github.com/OpenRA/OpenRA/pull/16553), [#16629](https://github.com/OpenRA/OpenRA/pull/16629), [#16724](https://github.com/OpenRA/OpenRA/pull/16724)]
* Added trees, rocks, and other map decorations to the lobby map previews. [[#15731](https://github.com/OpenRA/OpenRA/pull/15731), [#16448](https://github.com/OpenRA/OpenRA/pull/16448)]
* Added/Fixed/Changed most of the logic that controls unit behaviour. [[#15395](https://github.com/OpenRA/OpenRA/pull/15395), [#16055](https://github.com/OpenRA/OpenRA/pull/16055), [#16060](https://github.com/OpenRA/OpenRA/pull/16060), [#16065](https://github.com/OpenRA/OpenRA/pull/16065), [#16105](https://github.com/OpenRA/OpenRA/pull/16105), [#16129](https://github.com/OpenRA/OpenRA/pull/16129), [#16206](https://github.com/OpenRA/OpenRA/pull/16206), [#16217](https://github.com/OpenRA/OpenRA/pull/16217), [#16193](https://github.com/OpenRA/OpenRA/pull/16193), [#16207](https://github.com/OpenRA/OpenRA/pull/16207), [#16241](https://github.com/OpenRA/OpenRA/pull/16241), [#16246](https://github.com/OpenRA/OpenRA/pull/16246), [#16313](https://github.com/OpenRA/OpenRA/pull/16313), [#16315](https://github.com/OpenRA/OpenRA/pull/16315), [#16321](https://github.com/OpenRA/OpenRA/pull/16321), [#16346](https://github.com/OpenRA/OpenRA/pull/16346), [#16348](https://github.com/OpenRA/OpenRA/pull/16348), [#16349](https://github.com/OpenRA/OpenRA/pull/16349), [#16352](https://github.com/OpenRA/OpenRA/pull/16352), [#16354](https://github.com/OpenRA/OpenRA/pull/16354), [#16364](https://github.com/OpenRA/OpenRA/pull/16364), [#16365](https://github.com/OpenRA/OpenRA/pull/16365), [#16372](https://github.com/OpenRA/OpenRA/pull/16372), [#16374](https://github.com/OpenRA/OpenRA/pull/16374), [#16379](https://github.com/OpenRA/OpenRA/pull/16379), [#16382](https://github.com/OpenRA/OpenRA/pull/16382), [#16387](https://github.com/OpenRA/OpenRA/pull/16387), [#16400](https://github.com/OpenRA/OpenRA/pull/16400), [#16417](https://github.com/OpenRA/OpenRA/pull/16417), [#16430](https://github.com/OpenRA/OpenRA/pull/16430), [#16476](https://github.com/OpenRA/OpenRA/pull/16476), [#16481](https://github.com/OpenRA/OpenRA/pull/16481), [#16509](https://github.com/OpenRA/OpenRA/pull/16509), [#16549](https://github.com/OpenRA/OpenRA/pull/16549), [#16551](https://github.com/OpenRA/OpenRA/pull/16551), [#16556](https://github.com/OpenRA/OpenRA/pull/16556), [#16559](https://github.com/OpenRA/OpenRA/pull/16559), [#16564](https://github.com/OpenRA/OpenRA/pull/16564), [#16566](https://github.com/OpenRA/OpenRA/pull/16566), [#16567](https://github.com/OpenRA/OpenRA/pull/16567), [#16574](https://github.com/OpenRA/OpenRA/pull/16574), [#16584](https://github.com/OpenRA/OpenRA/pull/16584), [#16607](https://github.com/OpenRA/OpenRA/pull/16607), [#16626](https://github.com/OpenRA/OpenRA/pull/16626), [#16641](https://github.com/OpenRA/OpenRA/pull/16641), [#16660](https://github.com/OpenRA/OpenRA/pull/16660), [#16677](https://github.com/OpenRA/OpenRA/pull/16677), [#16719](https://github.com/OpenRA/OpenRA/pull/16719), [#16721](https://github.com/OpenRA/OpenRA/pull/16721), [#16723](https://github.com/OpenRA/OpenRA/pull/16723), [#16741](https://github.com/OpenRA/OpenRA/pull/16741), [#16743](https://github.com/OpenRA/OpenRA/pull/16743), [#16748](https://github.com/OpenRA/OpenRA/pull/16748), [#16778](https://github.com/OpenRA/OpenRA/pull/16778), [#16787](https://github.com/OpenRA/OpenRA/pull/16787), [#16788](https://github.com/OpenRA/OpenRA/pull/16788), [#16789](https://github.com/OpenRA/OpenRA/pull/16789), [#16805](https://github.com/OpenRA/OpenRA/pull/16805), [#16806](https://github.com/OpenRA/OpenRA/pull/16806), [#16807](https://github.com/OpenRA/OpenRA/pull/16807), [#16823](https://github.com/OpenRA/OpenRA/pull/16823), [#16825](https://github.com/OpenRA/OpenRA/pull/16825), [#16852](https://github.com/OpenRA/OpenRA/pull/16852), [#16853](https://github.com/OpenRA/OpenRA/pull/16853), [#16860](https://github.com/OpenRA/OpenRA/pull/16860), [#16876](https://github.com/OpenRA/OpenRA/pull/16876), [#16878](https://github.com/OpenRA/OpenRA/pull/16878), [#16879](https://github.com/OpenRA/OpenRA/pull/16879), [#16822](https://github.com/OpenRA/OpenRA/pull/16822), [#16893](https://github.com/OpenRA/OpenRA/pull/16893), [#16894](https://github.com/OpenRA/OpenRA/pull/16894), [#16896](https://github.com/OpenRA/OpenRA/pull/16896), [#16903](https://github.com/OpenRA/OpenRA/pull/16903), [#16906](https://github.com/OpenRA/OpenRA/pull/16906), [#16908](https://github.com/OpenRA/OpenRA/pull/16908), [#16909](https://github.com/OpenRA/OpenRA/pull/16909), [#16915](https://github.com/OpenRA/OpenRA/pull/16915), [#16917](https://github.com/OpenRA/OpenRA/pull/16917), [#16918](https://github.com/OpenRA/OpenRA/pull/16918), [#16920](https://github.com/OpenRA/OpenRA/pull/16920), [#16921](https://github.com/OpenRA/OpenRA/pull/16921), [#16931](https://github.com/OpenRA/OpenRA/pull/16931), [#16941](https://github.com/OpenRA/OpenRA/pull/16941), [#16942](https://github.com/OpenRA/OpenRA/pull/16942), [#16945](https://github.com/OpenRA/OpenRA/pull/16945), [#16954](https://github.com/OpenRA/OpenRA/pull/16954), [#16938](https://github.com/OpenRA/OpenRA/pull/16938), [#16877](https://github.com/OpenRA/OpenRA/pull/16877), [#16897](https://github.com/OpenRA/OpenRA/pull/16897), [#16935](https://github.com/OpenRA/OpenRA/pull/16935), [#16964](https://github.com/OpenRA/OpenRA/pull/16964), [#16969](https://github.com/OpenRA/OpenRA/pull/16969), [#16972](https://github.com/OpenRA/OpenRA/pull/16972), [#16978](https://github.com/OpenRA/OpenRA/pull/16978), [#16983](https://github.com/OpenRA/OpenRA/pull/16983), [#17007](https://github.com/OpenRA/OpenRA/pull/17007), [#17017](https://github.com/OpenRA/OpenRA/pull/17017), [#17045](https://github.com/OpenRA/OpenRA/pull/17045), [#17061](https://github.com/OpenRA/OpenRA/pull/17061), [#17139](https://github.com/OpenRA/OpenRA/pull/17139), [#17169](https://github.com/OpenRA/OpenRA/pull/17169), [#17187](https://github.com/OpenRA/OpenRA/pull/17187), [#17189](https://github.com/OpenRA/OpenRA/pull/17189), [#17235](https://github.com/OpenRA/OpenRA/pull/17235), [#17253](https://github.com/OpenRA/OpenRA/pull/17253), [#17257](https://github.com/OpenRA/OpenRA/pull/17257), [#17263](https://github.com/OpenRA/OpenRA/pull/17263)]
  * All unit commands can now be queued by holding the Waypoint key (Shift)
  * Order target lines now show for all queued orders, and by default only appear while Waypoint mode is active (Shift key)
  * Added an option to the game settings to restore previous target line behaviour
  * Improved Harvester behaviour
  * Improved unit targeting and Attack-move behaviour
  * Improved aircraft / airfield / rally point interactions
  * Improved unit repair/resupply behaviour
  * Units drop their targets when switched to a more restrictive stance
  * Helicopters can be ordered to land by holding the Force Move key (Alt), and can now collect crates, crush infantry, and block space
  * Construction yards can be undeployed and moved in a single order by holding the Force Move key (Alt)
  * Aircraft can be ordered to scatter using the Scatter hotkey (Ctrl + x)
  * Aircraft can automatically fire on enemy units when placed in the Defend or Attack Anything stances
  * Units returning for repairs or reload prefer their owner's facilities over their allies'
  * Fixed many other long-standing bugs and glitches
* Added a time limit lobby option. [[#16317](https://github.com/OpenRA/OpenRA/pull/16317), [#16926](https://github.com/OpenRA/OpenRA/pull/16926)]
* Added a new hotkey remapping panel to the game settings. [[#15996](https://github.com/OpenRA/OpenRA/pull/15996), [#16552](https://github.com/OpenRA/OpenRA/pull/16552), [#16744](https://github.com/OpenRA/OpenRA/pull/16744), [#16744](https://github.com/OpenRA/OpenRA/pull/16744), [#16816](https://github.com/OpenRA/OpenRA/pull/16816), [#17079](https://github.com/OpenRA/OpenRA/pull/17079), [#17161](https://github.com/OpenRA/OpenRA/pull/17161)]
* Added unit selection hotkey (Q, W, double-click) support for spectators. [[#15813](https://github.com/OpenRA/OpenRA/pull/15813)]
* Added new selection modifiers (Ctrl and Alt) to select all units and support units in the selected area. [[#15839](https://github.com/OpenRA/OpenRA/pull/15839), [#16746](https://github.com/OpenRA/OpenRA/pull/16746)]
* Added a new hotkey option (unbound by default) to quickly remove units from control groups. [[#15990](https://github.com/OpenRA/OpenRA/pull/15990)]
* Added a new spectator UI. [[#16406](https://github.com/OpenRA/OpenRA/pull/16406), [#16583](https://github.com/OpenRA/OpenRA/pull/16583), [#16589](https://github.com/OpenRA/OpenRA/pull/16589), [#16622](https://github.com/OpenRA/OpenRA/pull/16622), [#16702](https://github.com/OpenRA/OpenRA/pull/16702), [#16749](https://github.com/OpenRA/OpenRA/pull/16749), [#16832](https://github.com/OpenRA/OpenRA/pull/16832), [#16939](https://github.com/OpenRA/OpenRA/pull/16939), [#16858](https://github.com/OpenRA/OpenRA/pull/16858), [#17003](https://github.com/OpenRA/OpenRA/pull/17003), [#17022](https://github.com/OpenRA/OpenRA/pull/17022), [#17055](https://github.com/OpenRA/OpenRA/pull/17055), [#17182](https://github.com/OpenRA/OpenRA/pull/17182), [#17188](https://github.com/OpenRA/OpenRA/pull/17188)]
* Fixed a crash when an actor dies while in a transport. [[#16295](https://github.com/OpenRA/OpenRA/pull/16295), [#16358](https://github.com/OpenRA/OpenRA/pull/16358)]
* Fixed support power icons appearing based on build order. [[#16645](https://github.com/OpenRA/OpenRA/pull/16645)]
* Fixed/Changed behaviour of team and spectator chat when players are killed or surrender. [[#15615](https://github.com/OpenRA/OpenRA/pull/15615), [#16531](https://github.com/OpenRA/OpenRA/pull/16531), [#16949](https://github.com/OpenRA/OpenRA/pull/16949)]
* Fixed several other minor UI polish and usability issues. [[#16237](https://github.com/OpenRA/OpenRA/pull/16237), [#16452](https://github.com/OpenRA/OpenRA/pull/16452), [#16590](https://github.com/OpenRA/OpenRA/pull/16590), [#16601](https://github.com/OpenRA/OpenRA/pull/16601), [#16643](https://github.com/OpenRA/OpenRA/pull/16643),  [#16828](https://github.com/OpenRA/OpenRA/pull/16828), [#16927](https://github.com/OpenRA/OpenRA/pull/16927), [#16986](https://github.com/OpenRA/OpenRA/pull/16986)]
* Fixed a connection bug that could cause multiple admins at the same time in a Dedicated Server. [[#16550](https://github.com/OpenRA/OpenRA/pull/16550)]
* Fixed unit visibility lagging behind their current position. [[#16953](https://github.com/OpenRA/OpenRA/pull/16953)]
* Fixed several issues with left-mouse orders. [[#17291](https://github.com/OpenRA/OpenRA/pull/17291)]
* Fixed several pathfinder/movement issues. [[#17032](https://github.com/OpenRA/OpenRA/pull/17032), [#17037](https://github.com/OpenRA/OpenRA/pull/17037), [#17114](https://github.com/OpenRA/OpenRA/pull/17114), [#17133](https://github.com/OpenRA/OpenRA/pull/17133), [#17135](https://github.com/OpenRA/OpenRA/pull/17135), [#17159](https://github.com/OpenRA/OpenRA/pull/17159), [#17223](https://github.com/OpenRA/OpenRA/pull/17223), [#17292](https://github.com/OpenRA/OpenRA/pull/17292)]
* Fixed a veterancy-related crash. [[#17178](https://github.com/OpenRA/OpenRA/pull/17178)]
* Fixed crashes caused by dead units in transports. [[#17016](https://github.com/OpenRA/OpenRA/pull/17016)]
* Fixed a crash caused by dead transports. [[#17143](https://github.com/OpenRA/OpenRA/pull/17143)]
* Changed coloring of system messages to yellow. [[#16355](https://github.com/OpenRA/OpenRA/pull/16355), [#16456](https://github.com/OpenRA/OpenRA/pull/16456)]
* Changed the default edge scroll speed to `medium scroll speed`. [[#17206](https://github.com/OpenRA/OpenRA/pull/17206)]
* Improved performance. [[#15981](https://github.com/OpenRA/OpenRA/pull/15981), [#16064](https://github.com/OpenRA/OpenRA/pull/16064), [#16468](https://github.com/OpenRA/OpenRA/pull/16468), [#16490](https://github.com/OpenRA/OpenRA/pull/16490), [#16536](https://github.com/OpenRA/OpenRA/pull/16536), [#16588](https://github.com/OpenRA/OpenRA/pull/16588), [#16698](https://github.com/OpenRA/OpenRA/pull/16698), [#16846](https://github.com/OpenRA/OpenRA/pull/16846), [#16840](https://github.com/OpenRA/OpenRA/pull/16840), [#16861](https://github.com/OpenRA/OpenRA/pull/16861), [#16923](https://github.com/OpenRA/OpenRA/pull/16923), [#16957](https://github.com/OpenRA/OpenRA/pull/16957)]


### Red Alert

* Added ability to select Parabomb and Paradrop aircraft direction (drag while selecting target). [[#15226](https://github.com/OpenRA/OpenRA/pull/15226), [#16414](https://github.com/OpenRA/OpenRA/pull/16414), [#16479](https://github.com/OpenRA/OpenRA/pull/16479), [#17075](https://github.com/OpenRA/OpenRA/pull/17075)]
* Added Black Hawk to Allies to replace the Hind. [[#16613](https://github.com/OpenRA/OpenRA/pull/16613), [#16777](https://github.com/OpenRA/OpenRA/pull/16777)]
* Added visible range circle for MAD Tank. [[#16803](https://github.com/OpenRA/OpenRA/pull/16803)]
* Fixed mechanics attempting to repair undamaged MAD tanks. [[#16639](https://github.com/OpenRA/OpenRA/pull/16639)]
* Fixed visual glitch where ore/gem mines overlap other actors. [[#16392](https://github.com/OpenRA/OpenRA/pull/16392)]
* Fixed that crates do not spawn on water. [[#16720](https://github.com/OpenRA/OpenRA/pull/16720)]
* Fixed visual glitches with incorrect/missing colour effects on desert rocks and civilian buildings. [[#16500](https://github.com/OpenRA/OpenRA/pull/16500)]
* Fixed boxes not being placeable in Interior maps in the map editor. [[#16847](https://github.com/OpenRA/OpenRA/pull/16847)]
* Fixed civilian animations while panicking. [[#16280](https://github.com/OpenRA/OpenRA/pull/16280)]
* Fixed shellmap infantry triggers. [[#16964](https://github.com/OpenRA/OpenRA/pull/16964)]
* Fixed visual glitch where the flare animation did not loop correctly. [[#16987](https://github.com/OpenRA/OpenRA/pull/16987)]
* Fixed errors in the zombie sequences and artwork. [[#17225](https://github.com/OpenRA/OpenRA/pull/17225)]
* Added map Climax. [[#16990](https://github.com/OpenRA/OpenRA/pull/16990)]
* Removed veterancy symbols from the shellmap. [[#16314](https://github.com/OpenRA/OpenRA/pull/16314)]
* Removed player radar/minimap color from walls. [[#16980](https://github.com/OpenRA/OpenRA/pull/16980)]
* Mission changes:
  * Added new Counterstrike missions `Sarin Gas 2: Down Under` and `Top o' the World`. [[#15952](https://github.com/OpenRA/OpenRA/pull/15952), [#16167](https://github.com/OpenRA/OpenRA/pull/16167)]
  * Fixed dogs not being buildable on `Fort Lonestar`. [[#16561](https://github.com/OpenRA/OpenRA/pull/16561)]
  * Fixed a scripting error if Tanya is rescued without capturing the truck in `Tanya's Tale`. [[#16859](https://github.com/OpenRA/OpenRA/pull/16859)]
  * Fixed `Sarin Gas: Crackdown` not ending after losing all units. [[#16544](https://github.com/OpenRA/OpenRA/pull/16544)]
  * Removed unsolvable cash steal objectives from allied missions 6a/6b (`Cripple Iron Curtain Reasearch`). [[#16426](https://github.com/OpenRA/OpenRA/pull/16426)]
  * Clarified mission objectives on `Infiltration` mission. [[#16178](https://github.com/OpenRA/OpenRA/pull/16178)]
  * Improved mission failure trigger on `Monster Tank Madness` mission. [[#16177](https://github.com/OpenRA/OpenRA/pull/16177)]
  * Fixed potential crashes and freezes in some missions. [[#17065](https://github.com/OpenRA/OpenRA/pull/17065), [#17205](https://github.com/OpenRA/OpenRA/pull/17205)]
  * Fixed idling MiGs on `Intervention`. [[#17030](https://github.com/OpenRA/OpenRA/pull/17030)]
  * Fixed idling harvesters and a bug on `Infiltration`. [[#17174](https://github.com/OpenRA/OpenRA/pull/17174)]
  * Fixed bug in `Distant Thunder`. [[#17122](https://github.com/OpenRA/OpenRA/pull/17122), [#17124](https://github.com/OpenRA/OpenRA/pull/17124)]
  * Fixed mission failure in `Sarin Gas 1` when a truck is destroyed by a mine near the exit. [[#16841](https://github.com/OpenRA/OpenRA/pull/16841)]
  * Changed difficulty on Allies06b (`Cripple Iron Curtain Reasearch`). [[#17226](https://github.com/OpenRA/OpenRA/pull/17226)]
* <a name="ra-balance-changes"></a>Balance changes:  [[#16803](https://github.com/OpenRA/OpenRA/pull/16803), [#17077](https://github.com/OpenRA/OpenRA/pull/17077), [#17147](https://github.com/OpenRA/OpenRA/pull/17147), [[#16734](https://github.com/OpenRA/OpenRA/pull/16734)], [[#17146](https://github.com/OpenRA/OpenRA/pull/17146)], [[#16514](https://github.com/OpenRA/OpenRA/pull/16514)], [[#16745](https://github.com/OpenRA/OpenRA/pull/16745)], [[#16795](https://github.com/OpenRA/OpenRA/pull/16795)]]
  * Changed unit veterancy:
    * Removed accuracy improvements
    * Changed Elite health regeneration to 5% every 4 seconds
    * Ranks are now visible to all players
  * Reduced production speed bonus from high-tech units (Mammoth Tank, Tesla Tank, Mobile Gap Generator, Mobile Radar Jammer, Chrono Tank, Phase Transport, MiG, Longbow, Missile Submarine, Cruiser)
  * Changed cloaked units (Thief, Camo Pillbox, Phase Transport) to be detected by Infantry (1 cell radius) and anti-ground defenses (6 cell radius). Detection removed from all other units and structures
  * Phase Transport cost from 1350 to 1000, health from 30000 to 35000
  * APC health from 30000 to 35000
  * Mobile Flak Speed from 128 to 118, removed ability to shoot over walls at ground-based targets
  * Tesla Tank health from 45000 to 40000
  * Mammoth Tank missile range reduced from 8 to 6.5 cells, vision reduced from 7 to 6 cells
  * Thief prerequisites changed from Service Depot to Radar
  * Light Tank weapon range increased from 4 to 4.75 cells. Speed reduced from 128 to 118
  * Ranger light-armor damage reduced by 10%
  * Tesla coil range reduced from 8.5 to 8 cells
  * Spy regained the ability to steal money from refineries
  * Kennel cost raised from 100 to 200
  * Mobile Gap Generator cost from 1200 to 1000
  * Minelayer health from 15000 to 30000
  * Sandbag and Wire Fence cost from 50 to 30
  * Badger bomber speed increased from 149 to 180 
  * Mig attack-pass length reduced
  * Parabomb fall speed halved to compensate for the directional targeting
  * Added Fake Allied Barracks to France
  * Changed Mines to not damage each other when detonating
  * Changed Construction Yard cost to be equal to the MCV
  * Changed Heavy Tank cannon burst delay to be equal to the Mammoth Tank


### Tiberian Dawn

* Added ability to select Airstrike direction (drag while selecting target). [[#15226](https://github.com/OpenRA/OpenRA/pull/15226), [#16414](https://github.com/OpenRA/OpenRA/pull/16414), [#16479](https://github.com/OpenRA/OpenRA/pull/16479), [#17075](https://github.com/OpenRA/OpenRA/pull/17075)]
* Added new side and command bar UI. [[#16359](https://github.com/OpenRA/OpenRA/pull/16359), [#16545](https://github.com/OpenRA/OpenRA/pull/16545), [#16562](https://github.com/OpenRA/OpenRA/pull/16562), [#16625](https://github.com/OpenRA/OpenRA/pull/16625), [#16644](https://github.com/OpenRA/OpenRA/pull/16644)]
* Fixed civilian animations while panicking. [[#16280](https://github.com/OpenRA/OpenRA/pull/16280)]
* Fixed visual glitch where the flare animation did not loop correctly. [[#16987](https://github.com/OpenRA/OpenRA/pull/16987)]
* Removed player radar/minimap color from walls. [[#16980](https://github.com/OpenRA/OpenRA/pull/16980)]
* <a name="td-balance-changes"></a>Balance changes: [[#16794](https://github.com/OpenRA/OpenRA/pull/16794)]
  * Reduced AGT spread damage from 683 to 483.
  * Increased AGT infantry damage from 48 to 52.
  * Increased Refinery tiberium holding from 700 to 1000.
  * Reduced Silo cost from 300 to 100.
* Remove the gunboat from Lost Souls. [[#16956](https://github.com/OpenRA/OpenRA/pull/16956)] 

### Dune 2000

* Added original Death Hand Missile cluster logic and animations. [[#16013](https://github.com/OpenRA/OpenRA/pull/16013), [16363](https://github.com/OpenRA/OpenRA/pull/16363), [#16399](https://github.com/OpenRA/OpenRA/pull/16399)]
* Added building placement indication for cells that will take damage on rock. [[#16553](https://github.com/OpenRA/OpenRA/pull/16553)]
* Fixed Frigate landing animation at the Starport. [[#16685](https://github.com/OpenRA/OpenRA/pull/16685)]
* <a name="d2k-balance-changes"></a>Balance changes:
  * AI delays construction yard upgrades by (at least) 2.5 minutes. [[#16091](https://github.com/OpenRA/OpenRA/pull/16091)]

### Engine and Modding

* Added/Fixed/Changed new unified build system for all platforms. [[#16196](https://github.com/OpenRA/OpenRA/pull/16196), [#16248](https://github.com/OpenRA/OpenRA/pull/16248), [#16276](https://github.com/OpenRA/OpenRA/pull/16276), [#16345](https://github.com/OpenRA/OpenRA/pull/16345), [#16451](https://github.com/OpenRA/OpenRA/pull/16451), [#16529](https://github.com/OpenRA/OpenRA/pull/16529), [#16537](https://github.com/OpenRA/OpenRA/pull/16537), [#16511](https://github.com/OpenRA/OpenRA/pull/16511), [#16506](https://github.com/OpenRA/OpenRA/pull/16506), [#16521](https://github.com/OpenRA/OpenRA/pull/16521), [#16527](https://github.com/OpenRA/OpenRA/pull/16527), [#16575](https://github.com/OpenRA/OpenRA/pull/16575), [#16716](https://github.com/OpenRA/OpenRA/pull/16716), [#16718](https://github.com/OpenRA/OpenRA/pull/16718)]
* Added support for SHA1 verification on package downloads. [[#16491](https://github.com/OpenRA/OpenRA/pull/16491)]
* Added `--refresh-map` utility command for regenerating map previews and reformatting yaml. [[#16448](https://github.com/OpenRA/OpenRA/pull/16448)]
* Added `playerexperience` developer cheat. [[#16471](https://github.com/OpenRA/OpenRA/pull/16471)]
* Added `AddFactionSuffixLogic` support for `ProductionTabsWidget` and `BackgroundWidget`. [[#16359](https://github.com/OpenRA/OpenRA/pull/16359)]
* Added a `SpawnActorEffect`. [[#16015](https://github.com/OpenRA/OpenRA/pull/16015)]
* Added the authentication fingerprint to replay metadata. [[#16293](https://github.com/OpenRA/OpenRA/pull/16293)]
* Added a cell coordinate overlay to the terrain geometry debug overlay. [[#16442](https://github.com/OpenRA/OpenRA/pull/16442), [#16578](https://github.com/OpenRA/OpenRA/pull/16578)]
* Added support for writing benchmark data at the end of the game. [[#16328](https://github.com/OpenRA/OpenRA/pull/16328)]
* Added support for directly launching a map. [[#16328](https://github.com/OpenRA/OpenRA/pull/16328)]
* Added actor name to "Actor does not have trait of type" exception message. [[#16771](https://github.com/OpenRA/OpenRA/pull/16771)]
* Added timestamps to server log messages. [[#16731](https://github.com/OpenRA/OpenRA/pull/16731)]
* Added child activity support to `ActorTags` debug display. [[#16401](https://github.com/OpenRA/OpenRA/pull/16401)]
* Fixed the RNG not being reseeded when restarting a game. [[#16653](https://github.com/OpenRA/OpenRA/pull/16653)]
* Fixed that actors would not always stay on correct movement layer when stopped. [[#15949](https://github.com/OpenRA/OpenRA/pull/15949)]
* Fixed `FrozenUnderFog` visibility calculation when fog is disabled. [[#16458](https://github.com/OpenRA/OpenRA/pull/16458)]
* Fixed production of dummy actors from producers without Exit trait. [[#16416](https://github.com/OpenRA/OpenRA/pull/16416)]
* Fixed potential crash in `Railgun` projectile. [[#16536](https://github.com/OpenRA/OpenRA/pull/16536)]
* Fixed behavior when `Attack*` trait is paused or disabled. [[#15651](https://github.com/OpenRA/OpenRA/pull/15651)]
* Fixed exceptions in `VocLoader`. [[#15975](https://github.com/OpenRA/OpenRA/pull/15975)]
* Fixed the `givecashall` debug command. [[#15945](https://github.com/OpenRA/OpenRA/pull/15945)]
* Fixed a number of issues caused by conditional traits overriding INotifyCreated. [[#16770](https://github.com/OpenRA/OpenRA/pull/16770)]
* Fixed potential crash related to frozen actors. [[#16929](https://github.com/OpenRA/OpenRA/pull/16929)]
* Fixed keyboard multi-tap detection ignoring modifier keys. [[#16351](https://github.com/OpenRA/OpenRA/pull/16351)]
* Fixed a memory leak in the server implementation. [[#16944](https://github.com/OpenRA/OpenRA/pull/16944)]
* Improved font size calculation and use it for default LabelWidget `VAlign`. [[#16485](https://github.com/OpenRA/OpenRA/pull/16485), [#16592](https://github.com/OpenRA/OpenRA/pull/16592), [#17025](https://github.com/OpenRA/OpenRA/pull/17025)]
* Improved linting of weapon and trait yaml removals. [[#16497](https://github.com/OpenRA/OpenRA/pull/16497)]
* Improved sending of immediate orders to server. [[#16052](https://github.com/OpenRA/OpenRA/pull/16052)]
* Updated the shipped `global mix database.dat`. [[#16691](https://github.com/OpenRA/OpenRA/pull/16691)]
* Removed System.Drawing and SharpFont dependencies. [[#15930](https://github.com/OpenRA/OpenRA/pull/15930), [#16218](https://github.com/OpenRA/OpenRA/pull/16218), [#15973](https://github.com/OpenRA/OpenRA/pull/15973), [#16281](https://github.com/OpenRA/OpenRA/pull/16281), [#16264](https://github.com/OpenRA/OpenRA/pull/16015), [#16291](https://github.com/OpenRA/OpenRA/pull/16291), [#16286](https://github.com/OpenRA/OpenRA/pull/16286), [#16272](https://github.com/OpenRA/OpenRA/pull/16272), [#16279](https://github.com/OpenRA/OpenRA/pull/16279)]
* Lua API changes:
  * Added support for arbitrary objective type names. [[#16277](https://github.com/OpenRA/OpenRA/pull/16277)]
  * Added `Trigger.OnAnyProduction` and `Trigger.OnSold`. [[#16300](https://github.com/OpenRA/OpenRA/pull/16300)]
  * Added `Trigger.OnTimerExpired`, `DateTime.TimeLimit`, `DateTime.TimeLimitNotification` to integrate with the new Time Limit feature. [[#16317](https://github.com/OpenRA/OpenRA/pull/16317)]
  * Added `Media.DisplaySystemMessage` to integrate with the new system message feature. [[#16667](https://github.com/OpenRA/OpenRA/pull/16667)]
* Trait changes:
   * `Aircraft`:
      * Added support for crushing and collecting crates, occupy space when landed. [[#16315](https://github.com/OpenRA/OpenRA/pull/16315)]
      * Added a `CanSlide` flag. [[#16685](https://github.com/OpenRA/OpenRA/pull/16685), [#16768](https://github.com/OpenRA/OpenRA/pull/16768)]
      * Added a `CanForceLand` flag to disable explicit landing orders. [[#16764](https://github.com/OpenRA/OpenRA/pull/16764)]
      * Added `IdleBehavior`. [[#16695](https://github.com/OpenRA/OpenRA/pull/16695)]
   * `AnnounceOnSeen`: Updated description to document the dependency on `EnemyWatcher`. [[#16029](https://github.com/OpenRA/OpenRA/pull/16029)]
   * `AppearsOnMapPreview`: New trait that is used to display the actor on the lobby map preview. [[#15731](https://github.com/OpenRA/OpenRA/pull/15731)]
   * `AttackAircraft`: Added `AttackType` field and support for opportunity fire. [[#16369](https://github.com/OpenRA/OpenRA/pull/16369), [#16671](https://github.com/OpenRA/OpenRA/pull/16671)]
   * `AutoTargetPriority`: Added `ValidStances` field to allow finer control. [[#16343](https://github.com/OpenRA/OpenRA/pull/16343)]
   * `CapturableProgressBar`: Added `RequiresCondition` support. [[#16303](https://github.com/OpenRA/OpenRA/pull/16303)]
   * `CapturableProgressBlink`: Added `RequiresCondition` support. [[#16303](https://github.com/OpenRA/OpenRA/pull/16303)]
   * `CaptureProgressBar`: Added `RequiresCondition` support. [[#16303](https://github.com/OpenRA/OpenRA/pull/16303)]
   * `Carryable`: Added support for triggering `GrantConditionOnDeploy` to undeploy an actor before pickup. [[#17254](https://github.com/OpenRA/OpenRA/pull/17254), [#17287](https://github.com/OpenRA/OpenRA/pull/17287), [#17342](https://github.com/OpenRA/OpenRA/pull/17342)]
   * `ClassicProductionQueue`: Added `Group` support in the sidebar UI. [[#16415](https://github.com/OpenRA/OpenRA/pull/16415)]
   * `ClonesProducedUnits`: Added `RequiresCondition` support. [[#16504](https://github.com/OpenRA/OpenRA/pull/16504)]
   * `DeliversCash`: Fixed voice line overriding other traits. [[#16783](https://github.com/OpenRA/OpenRA/pull/16783)]
   * `DeliversExperience`: Fixed voice line overriding other traits. [[#16783](https://github.com/OpenRA/OpenRA/pull/16783)]
   * `DetectCloakedMultiplier`: New trait that can be used to modify the range of `DetectCloaked`. [[#16708](https://github.com/OpenRA/OpenRA/pull/16708)]
   * `EngineerRepair`: Fixed stances support, added `RequiresCondition` support, added `Types`, `RepairSounds`, `Cursor` and `RepairBlockedCursor` properties. [[#16407](https://github.com/OpenRA/OpenRA/pull/16407)]
   * `EngineerRepairable`: Added `Types` field to match `EngineerRepair`. [[#16407](https://github.com/OpenRA/OpenRA/pull/16407)]
   * `ExperienceTrickler`: New trait that grants experience to an actor over time. [[#16228](https://github.com/OpenRA/OpenRA/pull/16228)]
   * `GrantConditionOnDeploy`: Changed `DeploySound` and `UndeploySound` to `DeploySounds` and `UndeploySounds` to support random variations. [[#16255](https://github.com/OpenRA/OpenRA/pull/16255), [#16301](https://github.com/OpenRA/OpenRA/pull/16301)]
   * `GrantConditionOnDeploy`: Added support for deploy `Voice`. [[#16431](https://github.com/OpenRA/OpenRA/pull/16431)]
   * `GrantConditionOnHealth`: New trait that grants a condition while the actor health is between defined minimum and maximum values. [[#16224](https://github.com/OpenRA/OpenRA/pull/16224)]
   * `GrantConditionOnMovement`: Replaced `ConsiderVerticalMovement` with `ValidMovementTypes`. [[#15675](https://github.com/OpenRA/OpenRA/pull/15675)]
   * `GrantExternalConditionCrateAction`: Added support for granting conditions multiple times. [[#15899](https://github.com/OpenRA/OpenRA/pull/15899)]
   * `Harvester`: Added `BaleUnloadAmount` to provide additional control to unload speed. [[#16226](https://github.com/OpenRA/OpenRA/pull/16226)]
   * `Hovers`: Added `Ticks`, `RiseTicks`, `FallTicks`, `InitialHeight` to provide finer control. [[#16261](https://github.com/OpenRA/OpenRA/pull/16261), [#16496](https://github.com/OpenRA/OpenRA/pull/16496)]
   * `JamsMissiles`: Added `RequiresCondition` support. [[#16225](https://github.com/OpenRA/OpenRA/pull/16225)]
   * `MadTank`: Fixed voice line overriding other traits. [[#16783](https://github.com/OpenRA/OpenRA/pull/16783)]
   * `Mobile`: Added `PauseOnCondition` support (replacing the previous `RequiresCondition` behaviour). [[#16262](https://github.com/OpenRA/OpenRA/pull/16262), [#16410](https://github.com/OpenRA/OpenRA/pull/16410)]
   * `Mobile`: Removed `AlwaysConsiderTurnAsMove` in favour of setting `ValidMovementTypes` on `WithMoveAnimation` and `GrantConditionOnMovement`. [[#15675](https://github.com/OpenRA/OpenRA/pull/15675), [#16640](https://github.com/OpenRA/OpenRA/pull/16640)]
   * `NukePower`: Added `Trail*` properties to support sprite trails. [[#16399](https://github.com/OpenRA/OpenRA/pull/16399), [#16546](https://github.com/OpenRA/OpenRA/pull/16546), [#16594](https://github.com/OpenRA/OpenRA/pull/16594)]
   * `NukePower`: Added `DetonationAltitude` and `RemoveMissileOnDetonation`. [[16363](https://github.com/OpenRA/OpenRA/pull/16363)]
   * `PlaceAlternateBuilding`: New trait that allows the player to switch actor variants when placing a structure. [[#16510](https://github.com/OpenRA/OpenRA/pull/16510)]
   * `PlaceSimpleBeacon`: Removed in favour of using `PlaceBeacon`. [[#16006](https://github.com/OpenRA/OpenRA/pull/16006)]
   * `ProductionCostMultiplier`: New trait that can be used to modify the production cost of a buildable actor. [[#15305](https://github.com/OpenRA/OpenRA/pull/15305)]
   * `ProductionTimeMultiplier`: New trait that can be used to modify the production time of a buildable actor. [[#15305](https://github.com/OpenRA/OpenRA/pull/15305)]
   * `ReloadAmmoDelayMultiplier`: New trait that can be used to modify the reload delay. [[#16707](https://github.com/OpenRA/OpenRA/pull/16707)]
   * `Repairable`: Renamed the `RepairBuildings` field to `RepairActors`. [[#16266](https://github.com/OpenRA/OpenRA/pull/16266)]
   * `RepairableNear`: Renamed the `Buildings` field to `RepairActors`. [[#16266](https://github.com/OpenRA/OpenRA/pull/16266)]
   * `Selection`: New required trait that implements the previously hardcoded unit selection logic. [[#16547](https://github.com/OpenRA/OpenRA/pull/16547)]
   * `Sellable`: Added `ShowTooltipText` to hide "Refund" tooltip text. [[#16227](https://github.com/OpenRA/OpenRA/pull/16227)]
   * `TakeCover`: Added `RequiresCondition` support. [[#15809](https://github.com/OpenRA/OpenRA/pull/15809)]
   * `TransformsInto*`: Added several new traits that allow actors with `Transforms`+`Building` to undeploy and then perform another action. [[#16607](https://github.com/OpenRA/OpenRA/pull/16607), [#16677](https://github.com/OpenRA/OpenRA/pull/16677)]
   * `WithHarvestAnimation`: Repaced `PrefixByFullness` with a new `WithHarvesterSpriteBody` trait. [[#16298](https://github.com/OpenRA/OpenRA/pull/16298)]
   * `WithRangeCircle`: Added `RequiresCondition` support. [[#16223](https://github.com/OpenRA/OpenRA/pull/16223)]
   * `With*SpriteBody`: Fixed `StartSequence` not playing when the trait is reenabled using conditions. [[#16535](https://github.com/OpenRA/OpenRA/pull/16535), [#16610](https://github.com/OpenRA/OpenRA/pull/16610)]
* Weapon changes:
  * Added `FireClusterWarhead` for cluster weapons. [[16363](https://github.com/OpenRA/OpenRA/pull/16363)]
  * Added `LockOnInaccuracy` to Missiles. [[#16535](https://github.com/OpenRA/OpenRA/pull/16535)]
  * Fixed the `InstantHit` projectile crashing if it was `Blockable` and the target dead. [[#16756](https://github.com/OpenRA/OpenRA/pull/16756)]
* C# API changes:
  * Added several resource modifiers. [[#15798](https://github.com/OpenRA/OpenRA/pull/15798)]
  * Added `IPreventMapSpawn` interface to allow traits to prevent specific map-placed actors from spawning. [[#15929](https://github.com/OpenRA/OpenRA/pull/15929)]
  * Added support for delaying bots building specific buildings or units. [[#16091](https://github.com/OpenRA/OpenRA/pull/16091)]
  * Added support for custom selection rollover effects. [[#15805](https://github.com/OpenRA/OpenRA/pull/15805)]
  * Added Sound.Play overloads to play a random sound from a list. [[#16391](https://github.com/OpenRA/OpenRA/pull/16391)]
  * Added `INotifyMoving` interface that allows traits to be notified about actor movement. [[#15675](https://github.com/OpenRA/OpenRA/pull/15675), [#16385](https://github.com/OpenRA/OpenRA/pull/16385), [#16813](https://github.com/OpenRA/OpenRA/pull/16813)]
  * Activity base class has been completely rewritten to properly support child activities and queueing. [PR list in General Discussion section]
  * Added `Activity.ActivitiesImplementing<T>` method and `IActivityInterface` to simplify queries against the activity queue. [[#16559](https://github.com/OpenRA/OpenRA/pull/16559)]
  * Removed deprecated `TargetLocation` from `Order`. [[#15891](https://github.com/OpenRA/OpenRA/pull/15891), [#16288](https://github.com/OpenRA/OpenRA/pull/16288)]
  * Changed `StoresResources` visibility to public. [[#16582](https://github.com/OpenRA/OpenRA/pull/16582)]
  * Changed `Crate` visibility to public. [[#16632](https://github.com/OpenRA/OpenRA/pull/16632)]
  * Removed `AnimatedBeacon` in favour of using `Beacon`. [[#16006](https://github.com/OpenRA/OpenRA/pull/16006)]

### Packaging
* Added a minimal mono runtime environment to the Linux Appimages and macOS DMG files. [[#16316](https://github.com/OpenRA/OpenRA/pull/16316), [#16319](https://github.com/OpenRA/OpenRA/pull/16319), [#16516](https://github.com/OpenRA/OpenRA/pull/16516), [#16593](https://github.com/OpenRA/OpenRA/pull/16593), [#17167](https://github.com/OpenRA/OpenRA/pull/17167), [#17170](https://github.com/OpenRA/OpenRA/pull/17170), [#17201](https://github.com/OpenRA/OpenRA/pull/17201)]
* Added support for finding native Lua libraries on PPC64 and ARM64 architectures. [[#16329](https://github.com/OpenRA/OpenRA/pull/16329)]
* Added support to generate both x86 and x64 Windows installers. [[#16580](https://github.com/OpenRA/OpenRA/pull/16580), [#17288](https://github.com/OpenRA/OpenRA/pull/17288)]
* Added a notice about the macOS Gatekeeper to the dmg background. [[#16959](https://github.com/OpenRA/OpenRA/pull/16959)]
* Updated the bundled SharpZipLib library to version 1.1.0. [[#16366](https://github.com/OpenRA/OpenRA/pull/16366)]
* Fixed issues on FreeBSD. [[#17038](https://github.com/OpenRA/OpenRA/pull/17038)]
* Changed minimum required .NET version to 4.7.2 (on Windows). [[#16324](https://github.com/OpenRA/OpenRA/pull/16324)]
* Changed the default support directory location on Windows and Linux. [[#16587](https://github.com/OpenRA/OpenRA/pull/16587)]

