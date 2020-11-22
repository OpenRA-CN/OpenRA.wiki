This is the **changelog for the development branch**, not the [changelog for the current stable release](https://github.com/OpenRA/OpenRA/wiki/Changelog). Archived changelogs from previous releases can be found on the [historical changelogs](https://github.com/OpenRA/OpenRA/wiki/Historical-Changelogs) page.

**Development Branch**
-------------------------

**General Improvements**

* Fixed a crash with attempted out-of-bounds movement. [[#18083](https://github.com/OpenRA/OpenRA/pull/18083), [#18343](https://github.com/OpenRA/OpenRA/pull/18343)]
* Fixed a potential divide by zero crash in movement code. [[#18736](https://github.com/OpenRA/OpenRA/pull/18736)]
* Fixed para-/airdrop-produced actors not being refunded if not delivered. [[#18599](https://github.com/OpenRA/OpenRA/pull/18599)]
* Fixed a sound issue when loading savegames. [[#18593](https://github.com/OpenRA/OpenRA/pull/18593)]
* Fixed corrupted final frame in VQA playback. [[#18661](https://github.com/OpenRA/OpenRA/pull/18661)]
* Fixed aspect ratio correction, scan line artifacts and opacity in VQA playback. [[#18623](https://github.com/OpenRA/OpenRA/pull/18623)]
* Fixed bots not working after game adminship in the lobby was transferred. [[#18184](https://github.com/OpenRA/OpenRA/pull/18184)]
* Fixed bots trying to check for water even without buildable naval buildings. [[#18692](https://github.com/OpenRA/OpenRA/pull/18692)]
* Fixed grouped orders not being validated correctly. [[#18512](https://github.com/OpenRA/OpenRA/pull/18512)]
* Fixed spies ignoring the target's faction. [[#17811](https://github.com/OpenRA/OpenRA/pull/17811)]
* Fixed walls and delivery aircraft being included in player statistics assets value. [[#18592](https://github.com/OpenRA/OpenRA/pull/18592)]
* Fixed aircraft not correctly staying on/re-entering map. [[#18108](https://github.com/OpenRA/OpenRA/pull/18108)]
* Fixed airstrike and paratrooper powers not removing cameras at the map edge. [[#18294](https://github.com/OpenRA/OpenRA/pull/18294)]
* Fixed unit repair/resupply orders not displaying target lines correctly [[#18141](https://github.com/OpenRA/OpenRA/pull/18141), [#18159](https://github.com/OpenRA/OpenRA/pull/18159)]
* Fixed actors improperly updating power state when added to the world. [[#18457](https://github.com/OpenRA/OpenRA/pull/18457)]
* Fixed camera issues when jumping to control group actors that are passengers. [[#18076](https://github.com/OpenRA/OpenRA/pull/18076)]
* Fixed filters in the editor not being reset after selected text was removed. [[#18037](https://github.com/OpenRA/OpenRA/pull/18037)]
* Fixed the public key being copied to the clipboard for already linked forum accounts. [[#18257](https://github.com/OpenRA/OpenRA/pull/18257)]
* Fixed a crash in the attack logic. [[#17781](https://github.com/OpenRA/OpenRA/pull/17781)]
* Fixed AttackMove moving units while targets are in range. [[#18549](https://github.com/OpenRA/OpenRA/pull/18549), [#18605](https://github.com/OpenRA/OpenRA/pull/18605)]
* Fixed map editor radar ignoring color from terrain. [[#18283](https://github.com/OpenRA/OpenRA/pull/18283)]
* Fixed actors ending up in invalid power state when changing owner and state between ticks. [[#18303](https://github.com/OpenRA/OpenRA/pull/18303)]
* Fixed a crash when calling an airstrike at the map edge. [[#18366](https://github.com/OpenRA/OpenRA/pull/18366)]
* Fixed crash dialog showing the wrong path to the Logs directory. [[#18289](https://github.com/OpenRA/OpenRA/pull/18289)]
* Fixed target lines appearing not long enough on screen. [[#18401](https://github.com/OpenRA/OpenRA/pull/18401)]
* Fixed ill-fitting selection decorations when spectators zoom too far out by hiding them. [[#17992](https://github.com/OpenRA/OpenRA/pull/17992)]
* Fixed visual glitches on range circles that are always visible. [[#18718](https://github.com/OpenRA/OpenRA/pull/18718)]
* Fixed actors losing their experience points when transforming. [[#17789](https://github.com/OpenRA/OpenRA/pull/17789)]
* Fixed an issue that could allow orders to be issues to the wrong units when using control groups. [[#18003](https://github.com/OpenRA/OpenRA/pull/18003), [#18699](https://github.com/OpenRA/OpenRA/pull/18699)]
* Fixed a crash with buggy legacy drivers on Linux. [[#18575](https://github.com/OpenRA/OpenRA/pull/18575)]
* Fixed map UID mismatches between Linux and Windows filesystems. [[#18532](https://github.com/OpenRA/OpenRA/pull/18532)]
* Fixed actors trying to capture invalid targets. [[#18432](https://github.com/OpenRA/OpenRA/pull/18432)]
* Fixed a crash in the Move activity especially if the `Mobile` trait is paused. [[#18615](https://github.com/OpenRA/OpenRA/pull/18615)]
* Fixed a crash when refineries share a cell. [[#18620](https://github.com/OpenRA/OpenRA/pull/18620)]
* Fixed a server crash. [[#18630](https://github.com/OpenRA/OpenRA/pull/18630)]
* Fixed a crash when an aircraft leaves a reserved air pad. [[#18810](https://github.com/OpenRA/OpenRA/pull/18810)]
* Fixed tooltips remaining after leaving/switching the menu. [[#18775](https://github.com/OpenRA/OpenRA/pull/18775)]
* Fixed defeated/victorious players not always being marked as spectating. [[#18772](https://github.com/OpenRA/OpenRA/pull/18772)]
* Fixed multiple harvester dock sequence bugs. [[#18737](https://github.com/OpenRA/OpenRA/pull/18737)]
* Improved AI unit and support power targeting behaviour. [[#17855](https://github.com/OpenRA/OpenRA/pull/17855), [#17986](https://github.com/OpenRA/OpenRA/pull/17986), [#18055](https://github.com/OpenRA/OpenRA/pull/18055)]
* Improved performance. [[#17763](https://github.com/OpenRA/OpenRA/pull/17763), [#17472](https://github.com/OpenRA/OpenRA/pull/17472), [#18126](https://github.com/OpenRA/OpenRA/pull/18126), [#18205](https://github.com/OpenRA/OpenRA/pull/18205), [#18207](https://github.com/OpenRA/OpenRA/pull/18207), [#18180](https://github.com/OpenRA/OpenRA/pull/18180), [#18346](https://github.com/OpenRA/OpenRA/pull/18346), [#18167](https://github.com/OpenRA/OpenRA/pull/18167), [#18371](https://github.com/OpenRA/OpenRA/pull/18371), [#18349](https://github.com/OpenRA/OpenRA/pull/18349), [#18357](https://github.com/OpenRA/OpenRA/pull/18357), [#18530](https://github.com/OpenRA/OpenRA/pull/18530), [#18531](https://github.com/OpenRA/OpenRA/pull/18531), [#18559](https://github.com/OpenRA/OpenRA/pull/18559), [#18587](https://github.com/OpenRA/OpenRA/pull/18587), [#18202](https://github.com/OpenRA/OpenRA/pull/18202), [#18613](https://github.com/OpenRA/OpenRA/pull/18613), [#18640](https://github.com/OpenRA/OpenRA/pull/18640), [#18671](https://github.com/OpenRA/OpenRA/pull/18671), [#18667](https://github.com/OpenRA/OpenRA/pull/18667), [#18707](https://github.com/OpenRA/OpenRA/pull/18707), [#18708](https://github.com/OpenRA/OpenRA/pull/18708), [#18709](https://github.com/OpenRA/OpenRA/pull/18709), [#18698](https://github.com/OpenRA/OpenRA/pull/18698), [#18743](https://github.com/OpenRA/OpenRA/pull/18743), [#18770](https://github.com/OpenRA/OpenRA/pull/18770), [#18774](https://github.com/OpenRA/OpenRA/pull/18774), [#18544](https://github.com/OpenRA/OpenRA/pull/18544), [#18762](https://github.com/OpenRA/OpenRA/pull/18762)]
* Added support for OPENRA_DISPLAY_SCALE environment variable on Windows. [[#18589](https://github.com/OpenRA/OpenRA/pull/18589)]
* Added IPv6 support for server and direct connect. [[#18026](https://github.com/OpenRA/OpenRA/pull/18026)]
* Added player status to the spectator visibility selector. [[#18143](https://github.com/OpenRA/OpenRA/pull/18143)]
* Added Undo/Redo to flood fill brush in the map editor. [[#18131](https://github.com/OpenRA/OpenRA/pull/18131)]
* Added button to override duplicate hotkeys. [[#17666](https://github.com/OpenRA/OpenRA/pull/17666)]
* Added support for the Discord Rich Presence. [[#17847](https://github.com/OpenRA/OpenRA/pull/17847), [#18469](https://github.com/OpenRA/OpenRA/pull/18469), [#18547](https://github.com/OpenRA/OpenRA/pull/18547)]
* Added resetting of player Ready status in lobby when lobby options change. [[#18494](https://github.com/OpenRA/OpenRA/pull/18494), [#18590](https://github.com/OpenRA/OpenRA/pull/18590)]
* Added a text field next to the map editor actor initializer sliders. [[#18652](https://github.com/OpenRA/OpenRA/pull/18652)]
* Added support for using ANGLE to emulate GLES and disabled the legacy GL method. [[#18666](https://github.com/OpenRA/OpenRA/pull/18666)]
* Added a 64 players limit for multiplayer due to technical constraints. [[#18768](https://github.com/OpenRA/OpenRA/pull/18768)]
* Added the ability to right click on spawn points to disable them. [[#18425](https://github.com/OpenRA/OpenRA/pull/18425), [#18823](https://github.com/OpenRA/OpenRA/pull/18823)]
* Changed the default UPnP device discovery timeout from 1 to 5 seconds. [[#18216](https://github.com/OpenRA/OpenRA/pull/18216)]
* Changed the GameOverDelay for missions from 1.5 to 3 seconds. [[#18369](https://github.com/OpenRA/OpenRA/pull/18369)]
* Changed infantry to always turn in place instead of moving in a curve. [[#18293](https://github.com/OpenRA/OpenRA/pull/18293)]
* Changed replay filenames to be prefixed by the mod id. [[#18390](https://github.com/OpenRA/OpenRA/pull/18390)]
* Changed the zoom feature so that it zooms towards the mouse pointer instead of the center of the screen, Google Maps-style. [[#18406](https://github.com/OpenRA/OpenRA/pull/18406)]
* Changed the Cmd+Q hotkey to no longer quit the game on macOS. [[#18438](https://github.com/OpenRA/OpenRA/pull/18438)]
* Changed unit behaviour to attack-move to service depot and airfield rally points. [[#18161](https://github.com/OpenRA/OpenRA/pull/18161)]
* Changed production buildings to prefer the closest available exit to a requested rally point. [[#18461](https://github.com/OpenRA/OpenRA/pull/18461)]
* Polished the lobby option display values when clients join a server. [[#18704](https://github.com/OpenRA/OpenRA/pull/18704)]
* Various minor fixes and code cleanups. [[#18519](https://github.com/OpenRA/OpenRA/pull/18519), [#18604](https://github.com/OpenRA/OpenRA/pull/18604), [#18606](https://github.com/OpenRA/OpenRA/pull/18606), [#18614](https://github.com/OpenRA/OpenRA/pull/18614), [#18621](https://github.com/OpenRA/OpenRA/pull/18621), [#18607](https://github.com/OpenRA/OpenRA/pull/18607)]
* Removed ingame music downloads to comply with new [C&C modding policy](https://www.ea.com/games/command-and-conquer/command-and-conquer-remastered/modding-faq). [[#18647](https://github.com/OpenRA/OpenRA/pull/18647)]
* Rewrote spawn point assignment logic. [[#18672](https://github.com/OpenRA/OpenRA/pull/18672)]

**Red Alert**

* Mission fixes and additions:
  * Fixed a crash in mission `Evacuation` when paratroopers are deployed. [[#18204](https://github.com/OpenRA/OpenRA/pull/18204)]
  * Fixed aircraft sometimes getting stuck in campaign missions. [[#18308](https://github.com/OpenRA/OpenRA/pull/18308)]
  * Fixed issues in `Soviet Soldier Volkov and Chitzkoi`. [[#18195](https://github.com/OpenRA/OpenRA/pull/18195)]
  * Changed campaign `Soviet-05` to use modular AI. [[#17129](https://github.com/OpenRA/OpenRA/pull/17129)]
  * Removed redundant rules from the shellmap. [[#18049](https://github.com/OpenRA/OpenRA/pull/18049)]
  * Removed manual paratrooper drops on `Soviet-01`. [[#18124](https://github.com/OpenRA/OpenRA/pull/18124)]
  * Added panicing civilians leaving houses in `Soviet-01`. [[#18124](https://github.com/OpenRA/OpenRA/pull/18124)]
  * Added campaign mission `Soviet-08b`. [[#17973](https://github.com/OpenRA/OpenRA/pull/17973)]
  * Added campaign mission `Soviet-09`. [[#17963](https://github.com/OpenRA/OpenRA/pull/17963)]
  * Added mission `Production Disruption` from Aftermath. [[#18230](https://github.com/OpenRA/OpenRA/pull/18230)]
  * Added mission `Fall of Greece 1: Personal War` from Counterstrike. [[#18098](https://github.com/OpenRA/OpenRA/pull/18098), [#18429](https://github.com/OpenRA/OpenRA/pull/18429)]
  * Added mission `Situation Critical` from Aftermath. [[#18156](https://github.com/OpenRA/OpenRA/pull/18156), [#18429](https://github.com/OpenRA/OpenRA/pull/18429)]
  * Added mission `Siberian Conflict 1: Fresh Tracks` from Counterstrike. [[#18240](https://github.com/OpenRA/OpenRA/pull/18240)]
* Fixed civilian artwork. [[#18099](https://github.com/OpenRA/OpenRA/pull/18099)]
* Fixed Minelayers trying to lay mines outside of the map bounds. [[#18101](https://github.com/OpenRA/OpenRA/pull/18101)]
* Fixed sprite facings to better match the original. [[#18020](https://github.com/OpenRA/OpenRA/pull/18020), [#18200](https://github.com/OpenRA/OpenRA/pull/18200)]
* Fixed nuke damage propagation against trees. [[#18126](https://github.com/OpenRA/OpenRA/pull/18126)]
* Fixed MiG missiles damaging airborne actors. [[#18470](https://github.com/OpenRA/OpenRA/pull/18470)]
* Fixed hijackers not being able to capture landed aircraft. [[#18432](https://github.com/OpenRA/OpenRA/pull/18432)]
* Fixed turreted defenses always realigning their turret when idle. [[#18679](https://github.com/OpenRA/OpenRA/pull/18679)]
* Fixed units chasing newly disguised enemies. [[#18703](https://github.com/OpenRA/OpenRA/pull/18703)]
* Fixed turret facings sometimes break during the buildup animation. [[#18738](https://github.com/OpenRA/OpenRA/pull/18738)]
* Fixed missing "Select Target" audio when selecting the Chronoshift superweapon. [[#18787](https://github.com/OpenRA/OpenRA/pull/18787)]
* Added a recoil animation to Gun Turrets. [[#18738](https://github.com/OpenRA/OpenRA/pull/18738)]
* Added nuke flashes to the Demo Truck and crate nuke. [[#17284](https://github.com/OpenRA/OpenRA/pull/17284)]
* Added visual inaccuracy to light weapons. [[#18712](https://github.com/OpenRA/OpenRA/pull/18712)]
* Changed target type setup in the YAML rules to be more forgiving against future changes. [[#18068](https://github.com/OpenRA/OpenRA/pull/18068), [#18307](https://github.com/OpenRA/OpenRA/pull/18307), [#18440](https://github.com/OpenRA/OpenRA/pull/18440)]
* Changed fake building tags to be always visible (to self and allies). [[#17812](https://github.com/OpenRA/OpenRA/pull/17812)]
* Changed the Chronosphere, Iron Curtain, Nuke Silo and Allied Tech Center to be infiltratable to reset the support power timer. [[#17783](https://github.com/OpenRA/OpenRA/pull/17783)]
* Changed submarine stances to default to `Defend` for players and `AttackAnything` for AI. [[#18237](https://github.com/OpenRA/OpenRA/pull/18237)]
* Changed dying ships to show both an explosion and a splash (implying sinking). [[#18068](https://github.com/OpenRA/OpenRA/pull/18068)]
* Changed DepthCharge sound and explosion effects. [[#18068](https://github.com/OpenRA/OpenRA/pull/18068)]
* Changed Oil Derricks to only show money indicators when captured. [[#18682](https://github.com/OpenRA/OpenRA/pull/18682)]
* Replaced spy icon with a text decoration. [[#17810](https://github.com/OpenRA/OpenRA/pull/17810)]
* Changed the RA Phase Tank to uncloak during repair. [[#18107](https://github.com/OpenRA/OpenRA/pull/18107)]
* Improved the Pillbox muzzle animation. [[#18629](https://github.com/OpenRA/OpenRA/pull/18629)]
* Updated default map pool [[#18617](https://github.com/OpenRA/OpenRA/pull/18617)]:
  * Removed Northwest Passage, Winter Storm, Poland Raid, Snow Off, Barracuda, Icy Ridge, Decrepit Isles, East vs West, Puddles Redux, Tabula Rasa, Vihaan Lunta, Cold Front, Encounter, Opposite Force, Six Below Zero, Rapa Nui, Unconventional Warfare, All Connected, Caffeinated, Centre of Attention Redux, Coastal Influence, North by Northwest, Regeneration Basin, Hypothermia, Alaska Anarchy Redux, Engagement, Tainted Peak, Mass Confliction.
  * Added Shadowfiend 2, Marigold Town, Forgotten Plains, Blitz, Trapped, Discovery, Chernobyl, Ridges, Collaboration, Progress, Fortified, Altercation, Forward Progress, Archipelago, Ardennes, Ritual Circle, Dusttown Battle, Code 19, Europe.
* Balance changes [[#18236](https://github.com/OpenRA/OpenRA/pull/18236)]:
  * Chinook HP decreased from 20000 to 14000.
  * Light Tank HP increased from 22000 to 26000.
  * Medium Tank HP increased from 45000 to 46000.
  * Radar Jammer speed decreased from 85 to 78.
  * Removed Light Tank husk.
  * Tesla vision and weapon range decreased from 8c0 to 7c0.
  * Turret vision and weapon range decreased from 7c0 to 6c512.

**Tiberian Dawn**

* Mission fixes and additions:
  * Fixed a scripting bug in Nod04b. [[#18070](https://github.com/OpenRA/OpenRA/pull/18070)]
  * Fixed a crash in the mission `N64 Special Ops - GDI 1` when a harvester is rebuilt by the AI. [[#18152](https://github.com/OpenRA/OpenRA/pull/18152)]
  * Fixed not all harvesters being rebuilt in the mission `N64 Special Ops - GDI 1`. [[#18152](https://github.com/OpenRA/OpenRA/pull/18152)]
  * Fixed the Gunboat triggers in GDI09. [[#18043](https://github.com/OpenRA/OpenRA/pull/18043)]
  * Added transforming blossom trees to some single-player missions. [[#16827](https://github.com/OpenRA/OpenRA/pull/16827), [#18489](https://github.com/OpenRA/OpenRA/pull/18489)]
  * Changed mission menu ordering to match the C&C Remastered Collection. [[#18726](https://github.com/OpenRA/OpenRA/pull/18726)]
* Added "Harvester Lost" audio notification. [[#18427](https://github.com/OpenRA/OpenRA/pull/18427)]
* Added "Stealth Deliveries" lobby option. [[#18687](https://github.com/OpenRA/OpenRA/pull/18687)]
* Added a recoil animation to Gun Turrets. [[#18738](https://github.com/OpenRA/OpenRA/pull/18738)]
* Added visual inaccuracy to light weapons. [[#18712](https://github.com/OpenRA/OpenRA/pull/18712)]
* Fixed sprite facings to better match the original. [[#18020](https://github.com/OpenRA/OpenRA/pull/18020), [#18200](https://github.com/OpenRA/OpenRA/pull/18200)]
* Fixed some weapons not being able to force-fire on water. [[#18066](https://github.com/OpenRA/OpenRA/pull/18066), [#18128](https://github.com/OpenRA/OpenRA/pull/18128)]
* Fixed turreted defenses always realigning their turret when idle. [[#18679](https://github.com/OpenRA/OpenRA/pull/18679)]
* Fixed turret facings sometimes break during the buildup animation. [[#18738](https://github.com/OpenRA/OpenRA/pull/18738)]
* Changed Oil Derricks to only show money indicators when captured. [[#18682](https://github.com/OpenRA/OpenRA/pull/18682)]
* Updated default map pool [[#18752](https://github.com/OpenRA/OpenRA/pull/18752)]:
  * Removed Avocado, Contra, Dead in Motion, Letters from Lexington, Plan B, The New Mandarins, Understanding Power, Desert Lakes, Winter's End, Frostways, Thawed Front, Tiberium Canopy, Twisted peak.
  * Added African Gambit, Badland Ridges, Desert Mandarins, Reaching Out, Tiberium Rift, Deserted Outpost, Master Alert, Fight Win Prevail, Master Of The Jungle Book, Desert Invasion, Tiberium Forest, Valley of Gold (6P), Anvil of War, Elysian Expanse, Armageddon.
* Balance Changes [[#18273](https://github.com/OpenRA/OpenRA/pull/18273), [#18427](https://github.com/OpenRA/OpenRA/pull/18427), [#18654](https://github.com/OpenRA/OpenRA/pull/18654), [#18830](https://github.com/OpenRA/OpenRA/pull/18830)], [#18829](https://github.com/OpenRA/OpenRA/pull/18829):
  * Increased speed of the C17 transport plane.
  * Adjusted prices and build speeds of several units and structures to set a consistent relationship between cost and build time.
  * Reduced build speed penalty when low power to 150%.
  * Decreased power usage of barracks and Hand of Nod.
  * Increased power usage of Helipad.
  * Reduced vehicle husk lifetime for Rocket Launcher, Mobile SAM, Artillery, Supply truck.
  * Increased vehicle husk lifetime for APC.
  * Changed Bike terrain speed modifiers to match other wheeled units.
  * Changed veterancy:
    * Rank 1 is awarded after destroying 250% value, now gives +25% firepower.
    * Rank 2 is awarded after destroying 500% value, now gives +25% health.
    * Rank 3 (elite) is awarded after destroying 750% value, gives +25% speed, vision, range and self-healing.
    * Veterancy icons are now visible to enemy players.
    * Destroying walls no longer gives experience.
  * Increased timers of Airstrike and superweapons.
  * Reduced Airstrike damage against light vehicles and infantry.
  * Decreased spread of the flame thrower, increased range.
  * Decreased delay between bursts of the flame tank, while increasing the reload delay.
  * Increased price, reduced missile range of the Mammoth tank.
  * Changed default starting cash to $7500.
  * Changed default starting units to MCV Only.
  * Increased APC anti-air and vision ranges, reduced build time, increased anti-air damage.
  * Increased Stealth Tank minimum anti-air range, now decloaks when damaged and repairing.
  * Decreased SAM Site buildup speed, increased vision range.
  * Increased Flame Tank vision.
  * Increased Light Tank damage against structures.
  * Increased Harvester vision.
  * Reduced Orca range.
  * Reduced Apache health and damage spread.
  * Reduced Oil Derrick income.
  * Increased Supply Truck cost and transfer amount, reduced build time.
* Replaced APC turret artwork to match in-game video footage. [[#18193](https://github.com/OpenRA/OpenRA/pull/18193)]
* Added a death animation to the visceroid. [[#18421](https://github.com/OpenRA/OpenRA/pull/18421)]

**Dune 2000**

* Fixed AI auto-targetting focussing on sandworms. [[#17829](https://github.com/OpenRA/OpenRA/pull/17829)]
* Fixed the Death Hand launch notification to play for the enemy. [[#18214](https://github.com/OpenRA/OpenRA/pull/18214)]
* Fixed the way damage is calculated. [[#18023](https://github.com/OpenRA/OpenRA/pull/18023)]
* Fixed actor build times being off. [[#18120](https://github.com/OpenRA/OpenRA/pull/18120)]
* Fixed Carryalls waiting for actors on transit-only tiles. [[#18350](https://github.com/OpenRA/OpenRA/pull/18350)]
* Fixed turreted defenses always realigning their turret when idle. [[#18679](https://github.com/OpenRA/OpenRA/pull/18679)]
* Added missing turret build animations. [[#17817](https://github.com/OpenRA/OpenRA/pull/17817)]
* Added a lobby option to automatically lay Concrete beneath buildings. [[#18562](https://github.com/OpenRA/OpenRA/pull/18562), [#18686](https://github.com/OpenRA/OpenRA/pull/18686)]
* Changed weapon inaccuracy and spread to better match the original game. [[#18010](https://github.com/OpenRA/OpenRA/pull/18010)]
* Changed bots to no longer hunt down worms. [[#17835](https://github.com/OpenRA/OpenRA/pull/17835)]
* Changed weapon inaccuracy to be more in line with the original game. [[#18009](https://github.com/OpenRA/OpenRA/pull/18009), [#18362](https://github.com/OpenRA/OpenRA/pull/18362)]
* Changed mission AIs to consider Creeps an enemy faction. [[#17809](https://github.com/OpenRA/OpenRA/pull/17809)]
* Removed the nuke flash from the Death Hand. [[#17284](https://github.com/OpenRA/OpenRA/pull/17284)]

**Engine and Modding**

* Fixed `TransformsIntoAircraft transforming on all orders`. [[#18821](https://github.com/OpenRA/OpenRA/pull/18821)]
* Fixed `WithLandingCraftAnimation` opening on non-horizontal movement. [[#18455](https://github.com/OpenRA/OpenRA/pull/18455)]
* Fixed `LeavesTrails` when out of bounds. [[#17965](https://github.com/OpenRA/OpenRA/pull/17965)]
* Fixed potential crash in `AIUtils.IsAreaAvailable`. [[#18697](https://github.com/OpenRA/OpenRA/pull/18697)]
* Fixed `PickupUnit` not always validating cargo on first run. [[#18302](https://github.com/OpenRA/OpenRA/pull/18302)]
* Fixed querying the PlayerActor in Created causing crashes. [[#18182](https://github.com/OpenRA/OpenRA/pull/18182)]
* Fixed crash when putting `AmbientSound` on the World actor. [[#18148](https://github.com/OpenRA/OpenRA/pull/18148)]
* Fixed lint checks for weapons and voicesets by ignoring OS language. [[#17957](https://github.com/OpenRA/OpenRA/pull/17957)]
* Fixed support power icons not being exposed to documentation and tests. [[#17826](https://github.com/OpenRA/OpenRA/pull/17826)]
* Fixed that `JamsMissiles` could cause crash if `Chance` was set to zero. [[#17770](https://github.com/OpenRA/OpenRA/pull/17770)]
* Fixed `ScaredyCat`crashing when `AttackPanicChance` was set to zero. [[#17770](https://github.com/OpenRA/OpenRA/pull/17770)]
* Fixed linter for player palettes on `Bullet` and `Missile` projectiles. [[#18399](https://github.com/OpenRA/OpenRA/pull/18399)]
* Fixed the `AttackPanicChance` description of `ScaredyCat` and added `PanicChance`. [[#17785](https://github.com/OpenRA/OpenRA/pull/17785)]
* Fixed selection decorations disappearing at the screen edges prematurely (included them in ScreenMap bounds calculations). [[#17991](https://github.com/OpenRA/OpenRA/pull/17991)]
* Fixed `LeaveSmudgeWarhead` causing a crash by querying invalid targets. [[#17966](https://github.com/OpenRA/OpenRA/pull/17966)]
* Fixed a crash in `GrantConditionOnTerrain`. [[#18014](https://github.com/OpenRA/OpenRA/pull/18014)]
* Fixed cell height on slopes. [[#17990](https://github.com/OpenRA/OpenRA/pull/17990), [#18209](https://github.com/OpenRA/OpenRA/pull/18209), [#18224](https://github.com/OpenRA/OpenRA/pull/18224)]
* Fixed PNG frame count calculation [[#18021](https://github.com/OpenRA/OpenRA/pull/18021)]
* Fixed range modifiers not being initialized by SpiceBloom. [[#18041](https://github.com/OpenRA/OpenRA/pull/18041)]
* Fixed `DisplaySystemMessage` writing messages twice. [[#18286](https://github.com/OpenRA/OpenRA/pull/18286)]
* Fixed a crash when previewing an actor using WithCrateBody in the editor. [[#18377](https://github.com/OpenRA/OpenRA/pull/18377)]
* Fixed `FireClusterWarhead` playing the wrong `Report` sound. [[#18398](https://github.com/OpenRA/OpenRA/pull/18398)]
* Fixed a crash when multiple `ResourceRenderer` traits are used. [[#17902](https://github.com/OpenRA/OpenRA/pull/17902)]
* Fixed a crash in `FireClusterWarhead` due to missing `CurrentMuzzleFacing`. [[#18453](https://github.com/OpenRA/OpenRA/pull/18453)]
* Fixed the TS/RA2 `LegacyTilesetImporter`. [[#17720](https://github.com/OpenRA/OpenRA/pull/17720)]
* Fixed hard-coded cursor names in a huge number of traits. [[#18110](https://github.com/OpenRA/OpenRA/pull/18110)]
* Fixed inconsistencies in and issues with the implementation of Warhead classes. [[#18011](https://github.com/OpenRA/OpenRA/pull/18011), [#18059](https://github.com/OpenRA/OpenRA/pull/18059), [#18054](https://github.com/OpenRA/OpenRA/pull/18054), [#17971](https://github.com/OpenRA/OpenRA/pull/17971), [#18072](https://github.com/OpenRA/OpenRA/pull/18072)]
* Fixed the AI not working properly when no `RefineryTypes` are defined. [[#18484](https://github.com/OpenRA/OpenRA/pull/18484)]
* Fixed a crash in the `InstantHit` projectile. [[#18474](https://github.com/OpenRA/OpenRA/pull/18474)]
* Fixed the "Furthest" battlefield camera option being displayed even if the mod disables it. [[#18627](https://github.com/OpenRA/OpenRA/pull/18627)]
* Fixed absolute file paths being stamped into translation files. [[#18650](https://github.com/OpenRA/OpenRA/pull/18650)]
* Fixed UPnP port forwarding requests when creating local games. [[#18700](https://github.com/OpenRA/OpenRA/pull/18700)]
* Fixed an issue with AI air squads on isometric maps. [[#18710](https://github.com/OpenRA/OpenRA/pull/18710)]
* Fixed free-of-charge repairing still costing credits. [[#18748](https://github.com/OpenRA/OpenRA/pull/18748)]
* Fixed issues with file path resolving. [[#18844](https://github.com/OpenRA/OpenRA/pull/18844)]
* Added inline node inclusion support to mod.yaml. [[#18591](https://github.com/OpenRA/OpenRA/pull/18591)]
* Added dictionary support to `[ActorReference]`. [[#18572](https://github.com/OpenRA/OpenRA/pull/18572)]
* Added a map reveal trait. [[#17718](https://github.com/OpenRA/OpenRA/pull/17718), [#18610](https://github.com/OpenRA/OpenRA/pull/18610)]
* Added a shared parallel production queue. [[#17822](https://github.com/OpenRA/OpenRA/pull/17822)]
* Added support for querying the Passengers of an actor via Lua. [[#18577](https://github.com/OpenRA/OpenRA/pull/18577)]
* Added basic frame error handling to PNG metadata writing. [[#17923](https://github.com/OpenRA/OpenRA/pull/17923)]
* Added Drop Pod reinforcements power support. [[#17876](https://github.com/OpenRA/OpenRA/pull/17876)]
* Added `IdleSpeed` parameter to `Aircraft` trait. [[#18320](https://github.com/OpenRA/OpenRA/pull/18320)] 
* Added visual pitching and rolling support to aircraft. [[#18231](https://github.com/OpenRA/OpenRA/pull/18231)] 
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
* Added a damage parameter to the `Trigger.OnDamage` Lua API callback. [[#18323](https://github.com/OpenRA/OpenRA/pull/18323)]
* Added support for defining randomness for the interval of `WithIdleAnimation`. [[#18326](https://github.com/OpenRA/OpenRA/pull/18326)]
* Added an `IsCloaked` actor property to the Lua API. [[#18355](https://github.com/OpenRA/OpenRA/pull/18355)]
* Added a configurable `InaccuracyType` (`Maximum`, `PerCellIncrement`, `Absolute`) to weapon projectiles. [[#18009](https://github.com/OpenRA/OpenRA/pull/18009)]
* Added a `FlashPaletteEffectWarhead` and removed hardcoded nuke flashes. [[#17284](https://github.com/OpenRA/OpenRA/pull/17284)]
* Added support for granting a condition to Carryalls currently carrying units. [[#18359](https://github.com/OpenRA/OpenRA/pull/18359)]
* Added support for TS-style terrain lighting systems. [[#18310](https://github.com/OpenRA/OpenRA/pull/18310)]
* Added isometric selection boxes and overhauled decoration traits. [[#17808](https://github.com/OpenRA/OpenRA/pull/17808)] [[#17862](https://github.com/OpenRA/OpenRA/pull/17862), [#18223](https://github.com/OpenRA/OpenRA/pull/18223), [#18446](https://github.com/OpenRA/OpenRA/pull/18446)]
* Added ability to AI to place plugs on buildings. [[#18196](https://github.com/OpenRA/OpenRA/pull/18196)]
* Added ability to use conditions with `EngineerRepairable`. [[#17791](https://github.com/OpenRA/OpenRA/pull/17791)]
* Added option to customize default player color in `mod.yaml`. [[#17908](https://github.com/OpenRA/OpenRA/pull/17908)]
* Added new trait `TransformsNearResources` to facilitate blossom tree behaviour. [[#16827](https://github.com/OpenRA/OpenRA/pull/16827)]
* Added actor experience to the Lua API. [[#18447](https://github.com/OpenRA/OpenRA/pull/18447)]
* Added 3D orientation support to `Turreted`. [[#18418](https://github.com/OpenRA/OpenRA/pull/18418), [#18641](https://github.com/OpenRA/OpenRA/pull/18641), [#18716](https://github.com/OpenRA/OpenRA/pull/18716), [#18831](https://github.com/OpenRA/OpenRA/pull/18831)]
* Added an optional Actor parameter to `UnloadPassenger` in the Lua API. [[#18431](https://github.com/OpenRA/OpenRA/pull/18431)]
* Added ability for mods to define their own news cache file. [[#18395](https://github.com/OpenRA/OpenRA/pull/18395)]
* Added default values for several UI metrics to the common metrics yaml. [[#18633](https://github.com/OpenRA/OpenRA/pull/18633)]
* Added `DamageTypes` support to `Demolition`. [[#18722](https://github.com/OpenRA/OpenRA/pull/18722)]
* Added support for multiple `Replaceable` and `Replacement` traits. [[#18688](https://github.com/OpenRA/OpenRA/pull/18688)]
* Added text alignment support to `SupportPowerTimerWidget`. [[#18680](https://github.com/OpenRA/OpenRA/pull/18680)]
* Added an `InvalidBounceTerrain` parameter to projectiles. [[#18779](https://github.com/OpenRA/OpenRA/pull/18779), [#18809](https://github.com/OpenRA/OpenRA/pull/18809)]
* Added target line colour configuration to all traits. [[#18483](https://github.com/OpenRA/OpenRA/pull/18483), [#18832](https://github.com/OpenRA/OpenRA/pull/18832)]
* Added support for visual inaccuracy to effect warheads. [[#18712](https://github.com/OpenRA/OpenRA/pull/18712)]
* Exposed leeway range of `AttackFollow` to configuration. [[#18560](https://github.com/OpenRA/OpenRA/pull/18560)]
* Exposed production and support power palette fonts to configuration. [[#18472](https://github.com/OpenRA/OpenRA/pull/18472), [#18501](https://github.com/OpenRA/OpenRA/pull/18501)]
* Changed docking angle be determined by the host building. [[#18481](https://github.com/OpenRA/OpenRA/pull/18481)]
* Changed the default value of `SpawnActorPower.EffectSequence` from "idle" to unset. [[#17953](https://github.com/OpenRA/OpenRA/pull/17953)]
* Changed support power actor selection ranges to footprints. [[#17786](https://github.com/OpenRA/OpenRA/pull/17786)]
* Changed UI chrome definitions for checkboxes, dropdown buttons, and scroll panels. [[#17663](https://github.com/OpenRA/OpenRA/pull/17663)]
* Changed internal handling of 3d-rotations and added support for multiplication of rotations to `WRot`. [[#18396](https://github.com/OpenRA/OpenRA/pull/18396)]
* Changed `GlobalLightingPaletteEffect` to be publicly accessible. [[#17799](https://github.com/OpenRA/OpenRA/pull/17799)]
* Changed sequences to use TileSet ID instead of the TileSet object. [[#18702](https://github.com/OpenRA/OpenRA/pull/18702)]
* Changed the way `ActorInit`s are implemented code-wise. [[#18123](https://github.com/OpenRA/OpenRA/pull/18123), [#18164](https://github.com/OpenRA/OpenRA/pull/18164), [#18201](https://github.com/OpenRA/OpenRA/pull/18201), [#18271](https://github.com/OpenRA/OpenRA/pull/18271), [#18264](https://github.com/OpenRA/OpenRA/pull/18264), [#18419](https://github.com/OpenRA/OpenRA/pull/18419), [#18527](https://github.com/OpenRA/OpenRA/pull/18527), [#18595](https://github.com/OpenRA/OpenRA/pull/18595)]
* Changed C# language version from 5 to 7.3 and updated code syntax. [[#18485](https://github.com/OpenRA/OpenRA/pull/18485), [#18524](https://github.com/OpenRA/OpenRA/pull/18524), [#18528](https://github.com/OpenRA/OpenRA/pull/18528)]
* Made `RepairableNear` publicly accessible for custom trait overrides. [[#18498](https://github.com/OpenRA/OpenRA/pull/18498)]
* Moved `UseClassicFacingFudge` to Mods.Cnc and its own traits. [[#17641](https://github.com/OpenRA/OpenRA/pull/17641)]
* Replaced integer values with `WAngle`s to represent facing values. [[#18067](https://github.com/OpenRA/OpenRA/pull/18067), [#18211](https://github.com/OpenRA/OpenRA/pull/18211), [#18213](https://github.com/OpenRA/OpenRA/pull/18213), [#18228](https://github.com/OpenRA/OpenRA/pull/18228), [#18271](https://github.com/OpenRA/OpenRA/pull/18271), [#18279](https://github.com/OpenRA/OpenRA/pull/18279), [#18414](https://github.com/OpenRA/OpenRA/pull/18414), [#18382](https://github.com/OpenRA/OpenRA/pull/18382), [#18815](https://github.com/OpenRA/OpenRA/pull/18815)]
* Removed update rules for releases older than `release-20191117`. [[#18038](https://github.com/OpenRA/OpenRA/pull/18038)]
* Removed editor-specific resource rendering. [[#18515](https://github.com/OpenRA/OpenRA/pull/18515)]
* Removed unused `TerrainTemplateInfo` constructor. [[#18663](https://github.com/OpenRA/OpenRA/pull/18663)]
* Removed `MuzzleSplitFacings`. [[#17949](https://github.com/OpenRA/OpenRA/pull/17949)]
* Removed `BuildingInfluence`. [[#18689](https://github.com/OpenRA/OpenRA/pull/18689), [[#18685](https://github.com/OpenRA/OpenRA/pull/18685)]
* Replaced per-color font caches with tinted rendering. [[#18548](https://github.com/OpenRA/OpenRA/pull/18548)]
* Replaced `DecorationPosition` with mod-defined string ids. [[#18521](https://github.com/OpenRA/OpenRA/pull/18521)]
* Reworked sequence linting. [[#18514](https://github.com/OpenRA/OpenRA/pull/18514)]
* Unified the BotDebug prefixes. [[#18420](https://github.com/OpenRA/OpenRA/pull/18420)]
* Changed internal "player stance" terminology to "player relationship". [[#18677](https://github.com/OpenRA/OpenRA/pull/18677)]
* Trait Changes:
   * `Aircraft`: Added `LeaveMapAtClosestEdge` option for `IdleBehaviour`. [[#18351](https://github.com/OpenRA/OpenRA/pull/18351)]
   * `AttackAircraft`: Fixed aircraft with `CanSlide: true` flying backwards after an attack run. [[#17935](https://github.com/OpenRA/OpenRA/pull/17935)]
   * `AttackOrderPower`: Added support for customizing the range circle display. [[#17919](https://github.com/OpenRA/OpenRA/pull/17919)]
   * `BaseProvider`: Added support for customizing the range circle display. [[#17919](https://github.com/OpenRA/OpenRA/pull/17919)]
   * `CashTricker`: Improved exception message when added to the Player actor without disabling `ShowTicks`. [[#18181](https://github.com/OpenRA/OpenRA/pull/18181)]
   * `ConditionManager`: Removed trait and merged its functionality directly into `Actor`. [[#17959](https://github.com/OpenRA/OpenRA/pull/17959), [#18215](https://github.com/OpenRA/OpenRA/pull/18215)]
   * `NukePower`: Added support for displaying damage range circles. [[#17920](https://github.com/OpenRA/OpenRA/pull/17920)]
   * `RenderDetectionCircle`: Added support for customizing the range circle display and moved to Mods.Common. [[#17968](https://github.com/OpenRA/OpenRA/pull/17968), [#17919](https://github.com/OpenRA/OpenRA/pull/17919)]
   * `RenderJammerCircle`: Added support for customizing the range circle display and moved to Mods.Common. [[#17968](https://github.com/OpenRA/OpenRA/pull/17968), [#17919](https://github.com/OpenRA/OpenRA/pull/17919)]
   * `RenderRangeCircle`: Added support for customizing the range circle display. [[#17919](https://github.com/OpenRA/OpenRA/pull/17919)]
   * `RenderShroudCircle`: Added support for customizing the range circle display and moved to Mods.Common. [[#17968](https://github.com/OpenRA/OpenRA/pull/17968), [#17919](https://github.com/OpenRA/OpenRA/pull/17919)]
   * `HealUnitsCrateAction`: Renamed to `HealActorsCrateAction`. [[#17913](https://github.com/OpenRA/OpenRA/pull/17913)]
   * `ShakeOnDeath`: Added `DeathTypes` to prevent the shake effect on certain damage types. [[#18632](https://github.com/OpenRA/OpenRA/pull/18632)]
   * `SoundOnDamageTransition`: Added `DamageTypes` to prevent the sound on certain damage types. [[#18632](https://github.com/OpenRA/OpenRA/pull/18632)]
   * `WithNukeLaunchAnimation`: Renamed to `WithSupportPowerActivationAnimation` as it now works on every support power. [[#17787](https://github.com/OpenRA/OpenRA/pull/17787)]
   * `WithNukeLaunchOverlay`: Renamed to `WithSupportPowerActivationOverlay` as it now works on every support power. [[#17787](https://github.com/OpenRA/OpenRA/pull/17787)]
   * `WithRangeCircle`: Added support for customizing the range circle display. [[#17919](https://github.com/OpenRA/OpenRA/pull/17919)]
   * `PlayerHighlightPalette`: Added `TransparentIndex` field to support artwork that uses a different transparent palette index. [[#18097](https://github.com/OpenRA/OpenRA/pull/18097)]
   * `PortableChrono`: Added support for customizing the range circle display. [[#17919](https://github.com/OpenRA/OpenRA/pull/17919)]
   * Refactored `Burns` into `ChangesHealth` and decorational `WithIdleOverlay`. [[#17987](https://github.com/OpenRA/OpenRA/pull/17987)]
   * `SmudgeLayer`: Renamed several fields and changed the defaults to null. [[#18554](https://github.com/OpenRA/OpenRA/pull/18554)]
   * `Minelayer`: Added valid `TerrainTypes` and a configurable deploy cursor. [[#17843](https://github.com/OpenRA/OpenRA/pull/17843)]
   * `Explodes`: Added support for offsets. [[#18782](https://github.com/OpenRA/OpenRA/pull/18782)]
   * `Missile`: Added support for range modifiers to RangeLimit. 

**Packaging**

* Added automatic deployment to [itch.io](https://openra.itch.io/openra) on release. [[#18227](https://github.com/OpenRA/OpenRA/pull/18227)]
* Added support for Python 3 in launch-game.sh. [[#18375](https://github.com/OpenRA/OpenRA/pull/18375)]
* Added portable builds compatible with the itch app. [[#18387](https://github.com/OpenRA/OpenRA/pull/18387)]
* Changed all the dependencies to using Nuget system. [[#17744](https://github.com/OpenRA/OpenRA/pull/17744), [#18393](https://github.com/OpenRA/OpenRA/pull/18393)]
* Fixed the windows uninstaller registry path. [[#18537](https://github.com/OpenRA/OpenRA/pull/18537)]
* Removed `OpenRA.PostProcess.exe`. [[#18019](https://github.com/OpenRA/OpenRA/pull/18019)]
* Removed obsolete `DedicatedLoop` reference from FreeBSD packaging. [[#18019](https://github.com/OpenRA/OpenRA/pull/18019)]
* Updated packaging scripts (macOS plus other cleanups). [[#18580](https://github.com/OpenRA/OpenRA/pull/18580)]

**Documentation**

* Fixed link in the Lua documentation. [[#18676](https://github.com/OpenRA/OpenRA/pull/18676)]
* Changed link to auto-generated Trait documentation to docs.openra.net. [[#18175](https://github.com/OpenRA/OpenRA/pull/18175), [#18546](https://github.com/OpenRA/OpenRA/pull/18546)]

**Server**

* Added support for server-side replay recording. [[#17578](https://github.com/OpenRA/OpenRA/pull/17578), [#18715](https://github.com/OpenRA/OpenRA/pull/18715), [#18696](https://github.com/OpenRA/OpenRA/pull/18696)]
