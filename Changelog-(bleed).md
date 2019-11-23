This is the **changelog for the development branch**, not the [changelog for the current stable release](https://github.com/OpenRA/OpenRA/wiki/Changelog). Archived changelogs from previous releases can be found on the [historical changelogs](https://github.com/OpenRA/OpenRA/wiki/Historical-Changelogs) page.

**Development Branch**
-------------------------

### General Improvements

* Fixed potential crash in Carryall logic. [[#17353](https://github.com/OpenRA/OpenRA/pull/17353)]
* Fixed minimap showing resources being harvested even if not revealed. [[#17076](https://github.com/OpenRA/OpenRA/pull/17076)]
* Fixed actors returning fire at invisible attackers. [[#17150](https://github.com/OpenRA/OpenRA/pull/17150)]
* Fixed AI spamming deploy orders on new MCVs. [[#17321](https://github.com/OpenRA/OpenRA/pull/17321)]
* Fixed harvesters getting stuck in gridlock by allowing units to give way. [[#16408](https://github.com/OpenRA/OpenRA/pull/16408)]
* Added a fall-back to prevent a crash when audio (OpenAL) initialisation fails. [[#17245](https://github.com/OpenRA/OpenRA/pull/17245)]
* Allowed minefields to start and end on occupied cells. [[#17019](https://github.com/OpenRA/OpenRA/pull/17019)]
* Updated to OpenGL 3.2 / OpenGL ES 3.0 [[#17010](https://github.com/OpenRA/OpenRA/pull/17010)]
* Changed rendering logic. [[#16996](https://github.com/OpenRA/OpenRA/pull/16996), [#17026](https://github.com/OpenRA/OpenRA/pull/17026), [#17042](https://github.com/OpenRA/OpenRA/pull/17042), [#16984](https://github.com/OpenRA/OpenRA/pull/16984), [#17095](https://github.com/OpenRA/OpenRA/pull/17095)]
* Make nudger and locomotor cache aware of temporary immovable units. [[#17131](https://github.com/OpenRA/OpenRA/pull/17131)]
* Prevent showing wall connections in unexplored terrain. [[#17233](https://github.com/OpenRA/OpenRA/pull/17233)]
* Prevent chronoshifting an empty selection. [[#17166](https://github.com/OpenRA/OpenRA/pull/17166)]
* Improved performance. [[#16752](https://github.com/OpenRA/OpenRA/pull/16752), [#17005](https://github.com/OpenRA/OpenRA/pull/17005), [#17281](https://github.com/OpenRA/OpenRA/pull/17281)]
* AI improvements:
  * Fixed units endlessly shooting at (dead) frozen actors. [[#17298](https://github.com/OpenRA/OpenRA/pull/17298)]
  * Fixed new MCVs always being deploying needlessly within build distance. [[#17276](https://github.com/OpenRA/OpenRA/pull/17276)]
  * Fixed naval units being including in ground attack forces. [[#17309](https://github.com/OpenRA/OpenRA/pull/17309)]
* Let Mobile's CanEnterCell consider ToSubCell. [[#17222](https://github.com/OpenRA/OpenRA/pull/17222)]


### Red Alert
* Restructured icon order on building tab. [[#16958](https://github.com/OpenRA/OpenRA/pull/16958)]
* Fixed idle animations of the ants. [[#17232](https://github.com/OpenRA/OpenRA/pull/17232)]

### Dune 2000
* Restructured icon order on building tab. [[#16966](https://github.com/OpenRA/OpenRA/pull/16966)]

### Map Editor

* Fixed actors with no footprint not being copied and pasted. [[#16900](https://github.com/OpenRA/OpenRA/pull/16900)]
* Fixed the "lose unsaved changes" dialogue appearing when there are no unsaved changes. [[#17240](https://github.com/OpenRA/OpenRA/pull/17240)]
* Added a history tab with undo and redo options. [[#16772](https://github.com/OpenRA/OpenRA/pull/16772), [#17180](https://github.com/OpenRA/OpenRA/pull/17180)]
* Added "Spawn Child Actor" and "Deployed" checkboxes. [[#16947](https://github.com/OpenRA/OpenRA/pull/16947)]

### Engine and Modding

* Fixed default preview/editor facing to be exactly south-west (96 instead of 92). [[#16754](https://github.com/OpenRA/OpenRA/pull/16754)]
* Fixed incorrect sequence frame amount checks when using Stride. [[#16767](https://github.com/OpenRA/OpenRA/pull/16767)]
* Fixed multiple (enabled) RejectsOrders traits not working as intended. [[#16737](https://github.com/OpenRA/OpenRA/pull/16737)]
* Changed boolean parsing to only accept 'true/false', not 'yes/no'. [[#17196](https://github.com/OpenRA/OpenRA/pull/17196)]
* Removed pathfinding CellCost constants, exposed A* weight value. [[#17274](https://github.com/OpenRA/OpenRA/pull/17274)]
* Unhardcoded targeted landing facing for non-VTOLs. [[#17231](https://github.com/OpenRA/OpenRA/pull/17231)]
* Refactored internal warhead code (WIP). [[#16994](https://github.com/OpenRA/OpenRA/pull/16994)]
* Cleaned up internal usage of CancelActivity. [[#17020](https://github.com/OpenRA/OpenRA/pull/17020)]
* Renamed FlyCircle to FlyIdle and made it tick TickIdle. [[#16797](https://github.com/OpenRA/OpenRA/pull/16797)]
* Replaced look-up methods in `AmmoPool` with properties. [[#17255](https://github.com/OpenRA/OpenRA/pull/17255)]
* Implemented IEquatable on structs. [[#17088](https://github.com/OpenRA/OpenRA/pull/17088)]
* Implemented `GrantPrerequisiteChargeDrainPower` logic. [[#16347](https://github.com/OpenRA/OpenRA/pull/16347)]
* Added `GrantPermanently` option to `GrantCondition`. [[#17305](https://github.com/OpenRA/OpenRA/pull/17305)]
* Added lua exception when setting an owner to null/nil. [[#17163](https://github.com/OpenRA/OpenRA/pull/17163)]
* Added option for airlift to arrive from player baseline. [[#16595](https://github.com/OpenRA/OpenRA/pull/16595)]
* Added support for placing pluggables at a free spot when clicking anywhere on the target actor. [[#17215](https://github.com/OpenRA/OpenRA/pull/17215)]
* Added `UseResourceStorage` property to `CashTrickler`. [[#17239](https://github.com/OpenRA/OpenRA/pull/17239)]
* Add `PlaceDefenseTowardsEnemyChance` property to `BaseBuilderBotModule`. [[#17236](https://github.com/OpenRA/OpenRA/pull/17236)]
* Moved mod specific code to their own projects. [[#17357](https://github.com/OpenRA/OpenRA/pull/17357)]