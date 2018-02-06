This is the **changelog for the next playtest**, not the changelog for [the current stable release](https://github.com/OpenRA/OpenRA/wiki/Changelog) or [the development branch](https://github.com/OpenRA/OpenRA/wiki/Changelog-(bleed)). Archived changelogs from previous releases can be found on the [historical changelogs](https://github.com/OpenRA/OpenRA/wiki/Historical-Changelogs) page.

**Next Playtest**
-------------------------

**General Improvements**
-------
* Fixed that switching to server in another mod would leave you on the main menu. [[#14783](https://github.com/OpenRA/OpenRA/pull/14783)]
* Fixed that game could be unpaused after it had ended. [[#14778](https://github.com/OpenRA/OpenRA/pull/14778)]
* Fixed a crash triggered by orders targeting an actor that just died. [[#14781](https://github.com/OpenRA/OpenRA/pull/14781)]
* Fixed potential lobby crashes and in-game issues related to orders. [[#14748](https://github.com/OpenRA/OpenRA/pull/14748)]
* Fixed chat notification sound getting louder over time under certain circumstances. [[#14765](https://github.com/OpenRA/OpenRA/pull/14765)]
* Fixed missing click sounds for observer statistic hotkeys. [[#14779](https://github.com/OpenRA/OpenRA/pull/14779)]
* Fixed Actions/min statistic not working properly. [[#14764](https://github.com/OpenRA/OpenRA/pull/14764)]
* Fixed bogus sell values and other potential issues with high actor hitpoints. [[#14651](https://github.com/OpenRA/OpenRA/pull/14651)]
* Fixed `ProduceActorPower` not caring about `PrimaryBuilding`. [[#14661](https://github.com/OpenRA/OpenRA/pull/14661)]
* Fixed UI time/color for queues unaffected by low power. [[#14702](https://github.com/OpenRA/OpenRA/pull/14702)]
* Fixed crash when the mouse-overed support power loses all instances. [[#14650](https://github.com/OpenRA/OpenRA/pull/14650)]
* Fixed actors flickering on transition between visible and frozen under fog. [[#14666](https://github.com/OpenRA/OpenRA/pull/14666)]
* Fixed multiplayer desync when using /kill and /dispose commands. [[#14705](https://github.com/OpenRA/OpenRA/pull/14705)]
* Fixed server list in the match lobby not refreshing when being switched to. [[#14646](https://github.com/OpenRA/OpenRA/pull/14646)]
* Fixed husks not showing an owner row in the tooltip. [[#14780](https://github.com/OpenRA/OpenRA/pull/14780)]
* Changed all access to web services to use HTTPS. [[#14669](https://github.com/OpenRA/OpenRA/pull/14669)]


**AI Improvements**
-------
* Added MCVs to the AI protection logic. [[#14637](https://github.com/OpenRA/OpenRA/pull/14637)]

**Red Alert**
-------
* Updated map pool. See here for details: [[#14768](https://github.com/OpenRA/OpenRA/pull/14768)]
* Fixed that mechanics didn't auto-repair most vehicles. [[#14663](https://github.com/OpenRA/OpenRA/pull/14663)]
* Fixed that flamers sometimes explode with a wrong explosion type. [[#14751](https://github.com/OpenRA/OpenRA/pull/14751)]
* Fixed unwinnable game situations in Allies05a. [[#14772](https://github.com/OpenRA/OpenRA/pull/14772)]
* Added capturing as a possibility for completing the objectives on Soviets06. [[#14776](https://github.com/OpenRA/OpenRA/pull/14776)]
* Campaign fixes:
  * Fixed soviet Tech Center being attacked automatically in both allies06 missions. [[#14631](https://github.com/OpenRA/OpenRA/pull/14631)]
* Balance Changes:
  * Minimum range of Artillery and V2 Rocket Launcher reduced to 4 cells. [[#14753](https://github.com/OpenRA/OpenRA/pull/14753)]

**Tiberian Dawn**
-------
* Removed the helicopter `ReturnToBase` notice from command bar deploy description. [[#14649](https://github.com/OpenRA/OpenRA/pull/14649)]
* Fixed flashing of command bar deploy button in connection with aircraft. [[#14730](https://github.com/OpenRA/OpenRA/pull/14730)]
* Balance Changes:
  * Reduced the value of civilians to 10 to avoid too high XP awards. [[#14630](https://github.com/OpenRA/OpenRA/pull/14630)]
  * Decreased the damage of APCs and increased the health of Obelisks. [[#14728](https://github.com/OpenRA/OpenRA/pull/14728)]

**Dune 2000**
-------
* Fixed primary building flag not working properly. [[#14700](https://github.com/OpenRA/OpenRA/pull/14700)]
* Fixed a crash in mission Harkonnen 5. [[#14678](https://github.com/OpenRA/OpenRA/pull/14678)]
* Fixed that upgrades were enabled in all 2nd missions. [[#14658](https://github.com/OpenRA/OpenRA/pull/14658)]
* Fixed that upgrades were speed up by additional buildings. [[#14701](https://github.com/OpenRA/OpenRA/pull/14701)]
* Fixed missing production bar on the High-tech Factory. [[#14682](https://github.com/OpenRA/OpenRA/pull/14682)]
* Fixed the armor type of several structures. [[#14690](https://github.com/OpenRA/OpenRA/pull/14690)]
* Fixed that walls were always visible through through the fog of war. [[#14683](https://github.com/OpenRA/OpenRA/pull/14683)]
* Fixed Fremen, Saboteurs and Death Hand missiles spawning at palaces of other factions. [[#14722](https://github.com/OpenRA/OpenRA/pull/14722)]
* Added `PrimaryBuilding` to palaces. [[#14661](https://github.com/OpenRA/OpenRA/pull/14661)]
* Removed "Mission Aborted" sound when leaving a game. [[#14677](https://github.com/OpenRA/OpenRA/pull/14677)]
* Seperated Imperial and Harkonnen Sardaukars. [[#14786](https://github.com/OpenRA/OpenRA/pull/14786)]

**Engine/Modding**
-------