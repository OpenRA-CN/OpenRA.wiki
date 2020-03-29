This is the **changelog for the development branch**, not the [changelog for the current stable release](https://github.com/OpenRA/OpenRA/wiki/Changelog). Archived changelogs from previous releases can be found on the [historical changelogs](https://github.com/OpenRA/OpenRA/wiki/Historical-Changelogs) page.

**Development Branch**
-------------------------

**General Improvements**

* Fixed spies ignoring the target's faction. [[#17811](https://github.com/OpenRA/OpenRA/pull/17811)]

**Engine and Modding**

* Fixed that `ScaredyCat` could cause crash if `AttackPanicChance` was set to zero. [[#17770](https://github.com/OpenRA/OpenRA/pull/17770)]
* Fixed that `JamsMissiles` could cause crash if `Chance` was set to zero. [[#17770](https://github.com/OpenRA/OpenRA/pull/17770)]
* Added remappable support to production icons. [[#17620](https://github.com/OpenRA/OpenRA/pull/17620)]
* Made `GlobalLightingPaletteEffect` publicly accessible. [[#17799](https://github.com/OpenRA/OpenRA/pull/17799)]
* Added an option to allow placing buildings on resources. [[#17838](https://github.com/OpenRA/OpenRA/pull/17838)]
* Implemented isometric selection boxes and overhauled decoration traits. [[#17808](https://github.com/OpenRA/OpenRA/pull/17808)]
* Added a shared parallel production queue. [[#17822](https://github.com/OpenRA/OpenRA/pull/17822)]
* Transformations keep actor experience. [[#17789](https://github.com/OpenRA/OpenRA/pull/17789)]
* Added additional notification support to infiltration [[#17815](https://github.com/OpenRA/OpenRA/pull/17815)]

**Red Alert**

* Made fake building tags always visible (to self and allies). [[#17812](https://github.com/OpenRA/OpenRA/pull/17812)]

**Tiberian Sun**

* Move TS plugs and superweapons to the Building queue. [[#17828](https://github.com/OpenRA/OpenRA/pull/17828)]
