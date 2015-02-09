# Game Balancing (Original)

## Terminology
In the following we introduce terms relevant for the construction logic:

| Term  | Description  | Integrated[*](https://github.com/X4/OpenRA) |
| :------------: |:---------------| :-----:|
| Tech Tree | A Tech Tree is a research level tree: Building specific buildings enables building new buildings and units, that weren't buildable previously. This means it's the basis of buildings and exists in every mission. The Tech Tree is furthermore getting individually limited and extended during a mission, dependent on the mission criteria. Thus it's modifying the default tree in any mission. | :white_check_mark: |
| Prerequisites | These are the preconditions required for establishing a specific unit or a particular building. | :white_check_mark: |
| Tech Level | The tech level seems to be important only for the multiplayer, to give this a limit of development, since the mission objectives of the single player mode are not relevant here. | :white_medium_square: |
| Build Level | The build level corresponds in about to the mission progress with a few exceptions. This isn't available and doesn't exist in the OpenRA project. We've found this feature in an in-official patch. | :small_red_triangle: |

## Build-order & Comparison
We know which units and buildings are buildable in the individual missions. What we need to know is how these fit into a basic sequence context. Each unit and building has one or more preconditions, without which they cannot be explored and therefore not be built. They accordingly don't immerse in the build menus, but are choosable in custom order during the missions. _Custom order_ means in this context that for example after building a power plant you have the option to build a refinery first, or a barrack when available.

The following build orders have been documented so far:

## GDI
### Buildings
Type | Enables | Prerequisite | OpenRA ID | File | Mission (>=) | BuildLevel 
:--:|:--|:--:|:--:|:--:|:--:|:--:
Power Plant | Refinery, Barracks, Weapons Factory, Advanced Power Plant, Repair Facility | Construction Yard | NUKE | structures.yaml | 1 | 1
Barracks | Guard Tower, Helipad | Power Plant | PYLE | structures.yaml | 1 | 1
Refinery | Communications Center, Silo | Power Plant | PROC | structures.yaml | 2* | 2
Communications Center | Advanced Communications Center, Advanced Guard Tower | Refinery | HQ | structures.yaml | 3 | 3
Silo | -/- | Refinery | SILO | structures.yaml | 2* | 2
Sandbag Barrier | -/- | Construction Yard | SBAG | structures.yaml | 8 | 5
Guard Tower | -/- | Barracks | GTWR | structures.yaml | 7 | 7
Advanced Guard Tower | -/- | Communications Center | ATWR | structures.yaml | 13 | 13
Weapons Factory | -/- | Power Plant | WEAP | structures.yaml | 7 | 5
Chain Link Barrier | -/- | Construction Yard | CYCL | structures.yaml | 9 | 9
Advanced Power Plant | -/- | Power Plant | NUK2 | structures.yaml | 13 | 13
Repair Facility | -/- | Power Plant | FIX | structures.yaml | 8 | 8
Helipad | -/- | Barracks | HPAD | structures.yaml | 10 | 10
Concrete Barrier | -/- | Construction Yard | BRIK | structures.yaml | 13 | 13
Advanced Communications Center | -/- | Communications Center | EYE | structures.yaml | 13 | 13

* After takeover of an opponent's building, which is true for the preconditions.

### Units


## NOD
### Buildings
### Units