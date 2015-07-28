This is the changelog for the _upcoming stable release_. The [changelog for the development branch](Changelog (bleed)) can be found separately.  Additionally, changes from earlier releases can be found on the [historical changelogs](https://github.com/OpenRA/OpenRA/wiki/Historical-Changelogs) page.

Playtest 20150628
-----------------

**General Improvements**

* Fixed an edge case in the disguise logic where disguising didn't work properly. [[#8216](https://github.com/OpenRA/OpenRA/pull/8216)]
* Fixed a bug where GPS icons were drawn over frozen actors for a split second. [[#8167](https://github.com/openra/openra/pull/8167)]
* Fixed turrets not firing at fast moving targets. [[#7940](https://github.com/OpenRA/OpenRA/pull/7940)]
* Fixed an exploit where choosing another player's color crashes the game. [[#8401](https://github.com/OpenRA/OpenRA/pull/8401)]
* Fixed content installation failures on Windows while music is playing. [[#8119](https://github.com/OpenRA/OpenRA/pull/8119)]
* Fixed actors not losing their target when it moves under fog or shroud. [[#8084](https://github.com/OpenRA/OpenRA/pull/8084)]
* Fixed upgrades not being applied when the trait order is not right. [[#8586](https://github.com/OpenRA/OpenRA/pull/8586)]
* Fixed AI bots re-trying to place buildings even though there is no empty space. [[#8759](https://github.com/OpenRA/OpenRA/pull/8759)]
* Fixed the bot AI to get it into a state of low power due to bad building choices. [[#8759](https://github.com/OpenRA/OpenRA/pull/8759)]
* Added ability to send units to a repair pad using the wrench button. [[#8056](https://github.com/openra/openra/pull/8056)]
* Added the ability to take ingame screenshots with a configurable hotkey. [[#7930](https://github.com/OpenRA/OpenRA/pull/7930)]
* Added player and server name sanitation. [[#8137](https://github.com/OpenRA/OpenRA/pull/8137)]
* Added UI skin support to the DropDownButtonWidget separator. [[#8472](https://github.com/OpenRA/OpenRA/pull/8472)]
* Changed the battlefield news applet to open instead of blinking when there is a new entry. [[#8370](https://github.com/openra/openra/pull/8370)]
* Changed the player color validation to be more strict. [[#8380](https://github.com/openra/openra/pull/8380)]
* Removed the ability to change player name and color outside the main menu and lobby. [[#8342](https://github.com/OpenRA/OpenRA/pull/8342)]
* Improved the selection logic by adding selection classes. [[#8212](https://github.com/OpenRA/OpenRA/pull/8212)]
* Improved selection logic and selection decorations configurability. [[#8388](https://github.com/OpenRA/OpenRA/pull/8388)]

**Red Alert**

* Fixed skipped heal/repair animations from medic/mechanic. [[#8265](https://github.com/OpenRA/OpenRA/pull/8265)]
* Fixed a visual glitch in the mission "Intervention!". [[#8453](https://github.com/OpenRA/OpenRA/pull/8453)]
* Fixed infantry take cover prone sequence clashes with other sequence modifying traits. [[#8497](https://github.com/OpenRA/OpenRA/pull/8497)]
* Fixed wrong wording in mission objective descriptions. [[#8509](https://github.com/OpenRA/OpenRA/pull/8509)]
* Fixed the demo truck explosion not affecting the actor that killed the demo truck. [[#8550](https://github.com/openra/openra/pull/8550)]
* Fixed AI placement problems with naval buildings. [[#8759](https://github.com/OpenRA/OpenRA/pull/8759)]
* Added status message display to several missions. [[#8273](https://github.com/openra/openra/pull/8273), [#8350](https://github.com/OpenRA/OpenRA/pull/8350)]
* Added a new singleplayer mission: Soviet05. [[#8484](https://github.com/OpenRA/OpenRA/pull/8484)]
* Added a mission to the campaign: Soviet02a [[#8285](https://github.com/OpenRA/OpenRA/pull/8285)]
* Added a disguise decoration for spies. [[#8478](https://github.com/OpenRA/OpenRA/pull/8478)]
* Changed some tooltip descriptions. [[#8277](https://github.com/OpenRA/OpenRA/pull/8277)]
* Removed "Enemy detected" warnings. [[#8352](https://github.com/openra/openra/pull/8352), [#8524](https://github.com/openra/openra/pull/8524)]

**Tiberian Dawn**

* Fixed infantry not going visually prone. [[#8072](https://github.com/OpenRA/OpenRA/pull/8072)]
* Fixed infantry take cover prone sequence clashes with other sequence modifying traits. [[#8497](https://github.com/OpenRA/OpenRA/pull/8497)]
* Fixed inconsistent punctuation in mission objective descriptions. [[#8356](https://github.com/openra/openra/pull/8356)]
* Fixed  visual glitches in the maps "Chokepoint, "Haos Ridges", "The Hot Box", "Instant Karma" and "Into the River Below". [[#8453](https://github.com/OpenRA/OpenRA/pull/8453)]
* Fixed wrong wording in mission objective descriptions. [[#8509](https://github.com/OpenRA/OpenRA/pull/8509)]
* Added missions Nod06b and Nod06c. [[#8199](https://github.com/openra/openra/pull/8199), [#8250](https://github.com/openra/openra/pull/8250), [#8359](https://github.com/OpenRA/OpenRA/pull/8359)]
* Changed light tank HP to 350 from 360 and damage vs heavy to 90 from 100. [[#8303](https://github.com/OpenRA/OpenRA/pull/8303)]
* Changed bike price to 500 from 600 credits. [[#8303](https://github.com/OpenRA/OpenRA/pull/8303)]
* Changed chem warrior reload delay from 65 from 70. [[#8303](https://github.com/OpenRA/OpenRA/pull/8303)]
* Changed grenade projectile speed 140 from 119. [[#8303](https://github.com/OpenRA/OpenRA/pull/8303)]
* Changed humvee and buggy damage vs. heavy to 15 from 20. [[#8303](https://github.com/OpenRA/OpenRA/pull/8303)]
* Removed the 75% percent chance of exploding artillery. [[#8303](https://github.com/OpenRA/OpenRA/pull/8303)]

**Dune 2000**

* Fixed attack voices not playing. [[#8336](https://github.com/OpenRA/OpenRA/pull/8336)]
* Fixed grenadier sequences offset to match other infantry. [[#8072](https://github.com/OpenRA/OpenRA)]
* Fixed selecting units by type not working properly for starport units. [[#8212](https://github.com/OpenRA/OpenRA/pull/8212)]
* Fixed infantry take cover prone sequence clashes with other sequence modifying traits. [[#8497](https://github.com/OpenRA/OpenRA/pull/8497)]
* Fixed the victory condition in nod05. [[#8561](https://github.com/OpenRA/OpenRA/pull/8561)]
* Added units being transported to repair pads by Carryalls. [[#8056](https://github.com/openra/openra/pull/8056)]
* Added missions Atreides01a and Atreides01b. [[#8117](https://github.com/OpenRA/OpenRA/pull/8117), [#8292](https://github.com/openra/openra/pull/8292), [#8157](https://github.com/OpenRA/OpenRA/pull/8157)]
* Added a 4th variant for all fremen voices. [[#8336](https://github.com/OpenRA/OpenRA/pull/8336)]
* Added an attack voice for the saboteur. [[#8336](https://github.com/OpenRA/OpenRA/pull/8336)]
* Added engineer and medic/thumper prone sequences. [[#8072](https://github.com/OpenRA/OpenRA/pull/8072)]
* Added movie installation from CD. [[#8119](https://github.com/OpenRA/OpenRA/pull/8119)]
* Improved the mission browser layout. [[#8290](https://github.com/OpenRA/OpenRA/pull/8290)]
* Improved shrapnel animation. [[#8411](https://github.com/OpenRA/OpenRA/pull/8411)]
* Removed "Enemy detected" warnings. [[#8524](https://github.com/openra/openra/pull/8524)]

**Engine / Modding**

* Fixed resource leaks discovered in a Coverity scan. [[#8251](https://github.com/openra/openra/pull/8251), [#8252](https://github.com/openra/openra/pull/8252)]
* Fixed NREs discovered in a Coverity scan. [[#8253](https://github.com/OpenRA/OpenRA/pull/8253), [#8254](https://github.com/OpenRA/OpenRA/pull/8254), [#8255](https://github.com/OpenRA/OpenRA/pull/8255), [#8256](https://github.com/OpenRA/OpenRA/pull/8256), [#8257](https://github.com/OpenRA/OpenRA/pull/8257), [#8259](https://github.com/OpenRA/OpenRA/pull/8259), [#8315](https://github.com/openra/openra/pull/8315), [#8318](https://github.com/openra/openra/pull/8318), [#8319](https://github.com/openra/openra/pull/8319), [#8320](https://github.com/openra/openra/pull/8320), [#8322](https://github.com/openra/openra/pull/8322), [#8327](https://github.com/openra/openra/pull/8327), [#8328](https://github.com/openra/openra/pull/8328), [#8329](https://github.com/openra/openra/pull/8329), [#8391](https://github.com/OpenRA/OpenRA/pull/8391), [#8393](https://github.com/OpenRA/OpenRA/pull/8393), [#8394](https://github.com/OpenRA/OpenRA/pull/8394), [#8420](https://github.com/OpenRA/OpenRA/pull/8420), [#8423](https://github.com/OpenRA/OpenRA/pull/8423), [#8457](https://github.com/OpenRA/OpenRA/pull/8457), [#8470](https://github.com/OpenRA/OpenRA/pull/8470)]
* Fixed actors not properly cleaning up their state upon destruction under certain circumstances. [[#8226](https://github.com/openra/openra/pull/8226), [#8536](https://github.com/OpenRA/OpenRA/pull/8536), [#8529](https://github.com/OpenRA/OpenRA/pull/8529)]
* Fixed division by zero bugs. [[#8325](https://github.com/openra/openra/pull/8325), [#8422](https://github.com/openra/openra/pull/8422)]
* Fixed using an ill-suited variable as a lock. [[#8425](https://github.com/openra/openra/pull/8425)]
* Fixed errors in the screen bounds calculation. [[#8518](https://github.com/openra/openra/pull/8518)]
* Added HSLColor support to the Lua API. [[#8191](https://github.com/openra/openra/pull/8191), [#8273](https://github.com/openra/openra/pull/8273)]
* Added support for displaying permanent text messages to the Lua API [[#8191](https://github.com/openra/openra/pull/8191)]
* Added more player properties to the Lua API. [[#8273](https://github.com/openra/openra/pull/8273)]
* Added facing constants for the eight (inter-)cardinal directions to the Lua API. [[#8275](https://github.com/openra/openra/pull/8275)]
* Added demolishing to the Lua API. [[#8576](https://github.com/OpenRA/OpenRA/pull/8576)]
* Added beacons to the Lua API. [[#8418](https://github.com/OpenRA/OpenRA/pull/8418)]
* Added entering transports to the Lua API. [[#8418](https://github.com/OpenRA/OpenRA/pull/8418)]
* Added groundwork for allowing map bounds to change dynamically. [[#8221](https://github.com/openra/openra/pull/8221), [#8299](https://github.com/OpenRA/OpenRA/pull/8299)]
* Added upgrade support for several more traits. [[#8090](https://github.com/OpenRA/OpenRA/pull/8090)]
* Added a `WithRankDecoration` trait. [[#8300](https://github.com/OpenRA/OpenRA/pull/8300)]
* Added support for individual cameo icon palettes. [[#8464](https://github.com/OpenRA/OpenRA/pull/8464)]
* Added support for damage stages to `WithSpriteBody` and `WithTurret` traits. [[#8508](https://github.com/OpenRA/OpenRA/pull/8508)]
* Improved the shroud renderer. [[#8337](https://github.com/openra/openra/pull/8337), [#8432](https://github.com/openra/openra/pull/8432), [#8474](https://github.com/OpenRA/OpenRA/pull/8474), [#8477](https://github.com/openra/openra/pull/8477), [#8479](https://github.com/OpenRA/OpenRA/pull/8479)]
* Changed the news button in the main menu to be optional for mods. [[#8259](https://github.com/OpenRA/OpenRA/pull/8259)]
* Changed the `Cursor` definitions for the `IonCannonPower` and `NukePower` to not be pre-defined anymore. [[#8070](https://github.com/openra/openra/pull/8070)]
* Deprecated `RenderSimple`, use `RenderSprites` plus `WithSpriteBody` and `AutoSelectionSize` instead. [[#8171](https://github.com/OpenRA/OpenRA/pull/8171/)]
* Deprecated `RenderUnit`, use `RenderSprites` plus `WithFacingSpriteBody` and `AutoSelectionSize` instead. [[#8171](https://github.com/OpenRA/OpenRA/pull/8171/)]
* Deprecated `RenderUnitReload`, use `RenderSprites` plus `WithAttackAnimation` and `AutoSelectionSize` instead. [[#8171](https://github.com/OpenRA/OpenRA/pull/8171/)]
* Deprecated `RenderUnitFlying`, use `RenderSprites` plus `WithMoveAnimation` and `AutoSelectionSize` instead. [[#8171](https://github.com/OpenRA/OpenRA/pull/8171/)]

**Map Editor**

* Fixed not correctly updating the map preview cache when saving maps. [[#8519](https://github.com/openra/openra/pull/8519)]
* Fixed map cordon tiles not being visible in the ingame map editor. [[#8430](https://github.com/OpenRA/OpenRA/pull/8430)]
* Fixed inconsistent tooltip texts between actor palette and editor world. [[#8556](https://github.com/OpenRA/OpenRA/pull/8556)]
* Removed the external map editor. [[#8511](https://github.com/openra/openra/pull/8511)]

**Packaging & Utility**

* Fixed `make dependencies` not working correctly on *BSD operating systems. [[#8408](https://github.com/openra/openra/pull/8408)]
* Fixed missing ships when importing legacy RA maps. [[#8426](https://github.com/OpenRA/OpenRA/pull/8426)]
* Fixed tracked `*.exe.config` files being removed by `make clean` on Windows. [[#8475](https://github.com/openra/openra/pull/8475)]
* Added detection of missing and duplicate spawn points to `make test`. [[#8154](https://github.com/openra/openra/pull/8154)]
* Added a lint check for invalid `DeathAnimations`. [[#8286](https://github.com/OpenRA/OpenRA/pull/8286)]
* Added a lint check for invalid `Owner` entries in actor references. [[#8308](https://github.com/openra/openra/pull/8308)]
* Added a lint check for Neutral players having allies or enemies defined. [[#8309](https://github.com/OpenRA/OpenRA/pull/8309)]
* Added a lint check for missing voice definitions. [[#8412](https://github.com/openra/openra/pull/8412)]
* Added a lint check for missing sequence definitions. [[#7709](https://github.com/openra/openra/pull/7709)]
* Added a lint check for unused and not grantable upgrades. [[#8321](https://github.com/openra/openra/pull/8321)]
* Added namespace information to the trait documentation. [[#8433](https://github.com/openra/openra/pull/8433)]
* Added a non-default release profile to the solution, and added a way to disable debug builds using the Makefile. [[#8282](https://github.com/openra/openra/pull/8282)]
* Added checks for OpenRA.Utility.exe in the Windows make script to prevent errors when the utility isn't compiled. [[#8415](https://github.com/OpenRA/OpenRA/pull/8415)]
* Added a FreeBSD rc.d script for running dedicated servers. [[#8424](https://github.com/OpenRA/OpenRA/pull/8424)]
* Improved shell scripts and Makefile to be more POSIX compliant and compatible with non-Linux UNIX systems in general. [[#8405](https://github.com/openra/openra/pull/8405), [#8428](https://github.com/openra/openra/pull/8428), [#8431](https://github.com/openra/openra/pull/8431)]

**Dedicated Server**

* Added server messages output to the command-line console. [[#7851](https://github.com/OpenRA/OpenRA/pull/7851)]
* Parametrized the example dedicated server launch script for Unix systems. [[#8413](https://github.com/OpenRA/OpenRA/pull/8413)]
* Fixed `AllowPortForward` being enabled by default in the dedicated server launch script. [[#8413](https://github.com/OpenRA/OpenRA/pull/8413)]
* Fixed `AdvertiseOnline` being disabled by default in the dedicated server launch script. [[#8413](https://github.com/OpenRA/OpenRA/pull/8413)]