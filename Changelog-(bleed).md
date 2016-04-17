This is the changelog for the development branch. The changelog for the stable release is [here](Changelog). Archived changelogs from previous releases can be found on the [historical changelogs](Historical-Changelogs) page

Next + 1
--------

* Fixed Tiberian Dawn AI not building repair pads and therefore not being able to replace lost construction yards with new MCVs. [[#11059](https://github.com/OpenRA/OpenRA/pull/11059)]
* Fixed barrel recoil being set immediately, not when actually firing. [[#11120](https://github.com/OpenRA/OpenRA/pull/11120)]

* Added `CanUndeploy` property to `DeployToUpgrade`. [[#11014](https://github.com/OpenRA/OpenRA/pull/11014)]

* Added a "Lonestar AI" to Fort Lonestar. [[#10946](https://github.com/OpenRA/OpenRA/pull/10946/)]

* Began adding support for proper Z sorting. [[#11058](https://github.com/OpenRA/OpenRA/pull/11058), [#11091](https://github.com/OpenRA/OpenRA/pull/11091)]

## Lua API
* Added `Map.ActorsInWorld`. Use it instead of `Map.ActorsInBox(Map.TopLeft, Map.BottomRight)`. [[#11065](https://github.com/OpenRA/OpenRA/pull/11065)]
* Added `Utils.Where` to filter collections. [[#11065](https://github.com/OpenRA/OpenRA/pull/11065)]
* Added `Player.GetActors ` to query all actors of a specific player. [[#11095](https://github.com/OpenRA/OpenRA/pull/11095)]
* Added a `DummyAI` for Lua scripted skirmish bots. [[#10946](https://github.com/OpenRA/OpenRA/pull/10946/)]