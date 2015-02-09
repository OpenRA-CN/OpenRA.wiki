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
||||||
||||||
||||||
||||||
### Units


## NOD
### Buildings
### Units