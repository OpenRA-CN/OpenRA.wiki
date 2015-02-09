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
<table>
<tbody>
<tr>
<th>Type</th>
<th>Enables</th>
<th>Prerequisite</th>
<th>OpenRA ID</th>
<th>File</th>
<th colspan="1"><span>Mission (>=)</span></th>
<th colspan="1">BuildLevel</th></tr>
<tr>
<td><strong>Construction Yard</strong></td>
<td>Power Plant, Sandbag Barrier, Chain Link Barrier, Concrete Barrier</td>
<td>-/-</td>
<td>FACT</td>
<td>structures.yaml</td>
<td colspan="1">-/-</td>
<td colspan="1">1</td></tr>
<tr>
<td><strong>Power Plant</strong></td>
<td>Refinery, Barracks, Weapons Factory, Advanced Power Plant, Repair Facility</td>
<td>Construction Yard</td>
<td>NUKE</td>
<td>structures.yaml</td>
<td colspan="1">1</td>
<td colspan="1">1</td></tr>
<tr>
<td><strong>Barracks</strong></td>
<td>Guard Tower, Helipad</td>
<td>Power Plant</td>
<td>PYLE</td>
<td>structures.yaml</td>
<td colspan="1">1</td>
<td colspan="1">1</td></tr>
<tr>
<td><strong>Refinery</strong></td>
<td>Communications Center, Silo</td>
<td>Power Plant</td>
<td>PROC</td>
<td>structures.yaml</td>
<td colspan="1">2<sup>1</sup></td>
<td colspan="1">2</td></tr>
<tr>
<td><strong>Communications Center</strong></td>
<td>Advanced Communications Center, Advanced Guard Tower</td>
<td>Refinery</td>
<td>HQ</td>
<td>structures.yaml</td>
<td colspan="1">3</td>
<td colspan="1">3</td></tr>
<tr>
<td><strong>Silo</strong></td>
<td>-/-</td>
<td>Refinery</td>
<td>SILO</td>
<td>structures.yaml</td>
<td colspan="1">2<sup>1</sup></td>
<td colspan="1">2</td></tr>
<tr>
<td><strong>Sandbag Barrier</strong></td>
<td>-/-</td>
<td>Construction Yard</td>
<td>SBAG</td>
<td>structures.yaml</td>
<td colspan="1">8</td>
<td colspan="1">5</td></tr>
<tr>
<td><strong>Guard Tower</strong></td>
<td>-/-</td>
<td>Barracks</td>
<td>GTWR</td>
<td>structures.yaml</td>
<td colspan="1">7</td>
<td colspan="1">7</td></tr>
<tr>
<td><strong>Advanced Guard Tower</strong></td>
<td>-/-</td>
<td>Communications Center</td>
<td>ATWR</td>
<td>structures.yaml</td>
<td colspan="1">13</td>
<td colspan="1">13</td></tr>
<tr>
<td><strong>Weapons Factory</strong></td>
<td>-/-</td>
<td>Power Plant</td>
<td>WEAP</td>
<td>structures.yaml</td>
<td colspan="1">7</td>
<td colspan="1">5</td></tr>
<tr>
<td><strong>Chain Link Barrier</strong></td>
<td>-/-</td>
<td>Construction Yard</td>
<td>CYCL</td>
<td>structures.yaml</td>
<td colspan="1">9</td>
<td colspan="1">9</td></tr>
<tr>
<td><strong>Advanced Power Plant</strong></td>
<td>-/-</td>
<td>Power Plant</td>
<td>NUK2</td>
<td>structures.yaml</td>
<td colspan="1">13</td>
<td colspan="1">13</td></tr>
<tr>
<td><strong>Repair Facility</strong></td>
<td>-/-</td>
<td>Power Plant</td>
<td>FIX</td>
<td>structures.yaml</td>
<td colspan="1">8</td>
<td colspan="1">8</td></tr>
<tr>
<td><strong>Helipad</strong></td>
<td>-/-</td>
<td>Barracks</td>
<td>HPAD</td>
<td>structures.yaml</td>
<td colspan="1">10</td>
<td colspan="1">10</td></tr>
<tr>
<td><strong>Concrete Barrier</strong></td>
<td>-/-</td>
<td>Construction Yard</td>
<td>BRIK</td>
<td>structures.yaml</td>
<td colspan="1">13</td>
<td colspan="1">
<p>13</p></td></tr>
<tr>
<td><strong>Advanced Communications Center</strong></td>
<td>-/-</td>
<td>Communications Center</td>
<td>EYE</td>
<td>structures.yaml</td>
<td colspan="1">13</td>
<td colspan="1">13</td></tr></tbody></table>
<p><sup>1</sup> After takeover of an opponent's building, which is true for the preconditions.</p>


### Units
<table>
<tbody>
<tr>
<th>Type</th>
<th>Prerequisite</th>
<th>OpenRA ID</th>
<th>File</th>
<th colspan="1">Mission (>=)</th>
<th colspan="1">BuildLevel</th></tr>
<tr>
<td><strong>Minigunner</strong></td>
<td>Barracks</td>
<td>E1</td>
<td>infantry.yaml</td>
<td colspan="1">1</td>
<td colspan="1">1</td></tr>
<tr>
<td><strong>Grenadier</strong></td>
<td>Barracks</td>
<td>E2</td>
<td>infantry.yaml</td>
<td colspan="1">3</td>
<td colspan="1">3</td></tr>
<tr>
<td><strong>Engineer</strong></td>
<td>Barracks</td>
<td>E6</td>
<td>infantry.yaml</td>
<td colspan="1">3</td>
<td colspan="1">2</td></tr>
<tr>
<td><strong>Rocket Soldier</strong></td>
<td>Barracks</td>
<td>E3</td>
<td>infantry.yaml</td>
<td colspan="1">8</td>
<td colspan="1">3</td></tr>
<tr>
<td><strong>Humm-Vee</strong></td>
<td>Weapons Factory</td>
<td>JEEP</td>
<td>vehicles.yaml</td>
<td colspan="1">5</td>
<td colspan="1">5</td></tr>
<tr>
<td><strong>Harvester</strong></td>
<td>Weapons Factory, Refinery</td>
<td>HARV</td>
<td>vehicles.yaml</td>
<td colspan="1">7</td>
<td colspan="1">7</td></tr>
<tr>
<td><strong>Medium Tank</strong></td>
<td>Weapons Factory</td>
<td>MTNK</td>
<td>vehicles.yaml</td>
<td colspan="1">7</td>
<td colspan="1">7</td></tr>
<tr>
<td><strong>APC</strong></td>
<td>Barracks, Weapons Factory</td>
<td>APC</td>
<td>vehicles.yaml</td>
<td colspan="1">5</td>
<td colspan="1">5</td></tr>
<tr>
<td><strong>Mammoth Tank</strong></td>
<td>Weapons Factory, Repair Facility</td>
<td>HTNK</td>
<td>vehicles.yaml</td>
<td colspan="1">13</td>
<td colspan="1">13</td></tr>
<tr>
<td><strong>Transport Chinook Helicopter</strong></td>
<td>Weapons Factory, Helipad</td>
<td>TRAN</td>
<td>aircraft.yaml</td>
<td colspan="1">-/-</td>
<td colspan="1">98</td></tr>
<tr>
<td><strong>Orca</strong></td>
<td>Weapons Factory, Helipad</td>
<td>ORCA</td>
<td>aircraft.yaml</td>
<td colspan="1">10</td>
<td colspan="1">10</td></tr>
<tr>
<td><strong>Commando</strong></td>
<td>Barracks, Advanced Communications Center</td>
<td>RMBO</td>
<td>infantry.yaml</td>
<td colspan="1">-/-</td>
<td colspan="1">98</td></tr>
<tr>
<td><strong>MRLS</strong></td>
<td>Weapons Factory, Advanced Communications Center</td>
<td>Renamed to: MSAM</td>
<td>vehicles.yaml</td>
<td colspan="1">13</td>
<td colspan="1">11</td></tr>
<tr>
<td><strong>MCV</strong></td>
<td>Weapons Factory, Advanced Communications Center</td>
<td>MCV</td>
<td>vehicles.yaml</td>
<td colspan="1">15</td>
<td colspan="1">15</td></tr>
<tr>
<td><strong>A-10 Ground Support Aircraft</strong></td>
<td>Destruction of all NOD S.A.M. Sites (in Mission)</td>
<td>A10</td>
<td>aircraft.yaml</td>
<td colspan="1">3</td>
<td colspan="1">0</td></tr>
<tr>
<td><strong>Gunboat</strong></td>
<td>-/-</td>
<td>BOAT</td>
<td>ships.yaml</td>
<td colspan="1">-/-</td>
<td colspan="1">99</td></tr>
<tr>
<td><strong>Hover Craft</strong></td>
<td>-/-</td>
<td>Renamed to: Landing Craft (LST)</td>
<td>ships.yaml</td>
<td colspan="1">-/-</td>
<td colspan="1">99</td></tr></tbody></table>


## NOD
### Buildings
<table>
<tbody>
<tr>
<th>Type</th>
<th>Enables</th>
<th>Prerequisite</th>
<th><span>OpenRA ID</span></th>
<th>File</th>
<th colspan="1"><span>Buildable from </span>Mission</th>
<th colspan="1">BuildLevel</th></tr>
<tr>
<td><strong>Construction Yard</strong></td>
<td>Power Plant, Sandbag Barrier, Chain Link Barrier, Concrete Barrier</td>
<td>-/-</td>
<td>FACT</td>
<td>structures.yaml</td>
<td colspan="1">-/-</td>
<td colspan="1">1</td></tr>
<tr>
<td><strong>Power Plant</strong></td>
<td>Refinery, Hand of Nod, Repair Facility</td>
<td>Construction Yard</td>
<td>NUKE</td>
<td>structures.yaml</td>
<td colspan="1">2</td>
<td colspan="1">1</td></tr>
<tr>
<td><strong>Advanced Power Plant</strong></td>
<td>-/-</td>
<td>Power Plant</td>
<td>NUK2</td>
<td>structures.yaml</td>
<td colspan="1">12</td>
<td colspan="1">13</td></tr>
<tr>
<td><strong>Hand of Nod</strong></td>
<td>Turret, Sam Site, Helipad</td>
<td>Power Plant</td>
<td>HAND</td>
<td>structures.yaml</td>
<td colspan="1">2</td>
<td colspan="1">2</td></tr>
<tr>
<td><strong>Refinery</strong></td>
<td>Communications Center, Silo, Airfield</td>
<td>Power Plant</td>
<td>PROC</td>
<td>structures.yaml</td>
<td colspan="1">2</td>
<td colspan="1">2</td></tr>
<tr>
<td><strong>Communications Center</strong></td>
<td>Obelisk of Light, Temple of Nod</td>
<td>Refinery</td>
<td>HQ</td>
<td>structures.yaml</td>
<td colspan="1">3</td>
<td colspan="1">3</td></tr>
<tr>
<td><strong>Silo</strong></td>
<td>-/-</td>
<td>Refinery</td>
<td>SILO</td>
<td>structures.yaml</td>
<td colspan="1">2</td>
<td colspan="1">2</td></tr>
<tr>
<td><strong>Sandbag Barrier</strong></td>
<td>-/-</td>
<td>Construction Yard</td>
<td>SBAG</td>
<td>structures.yaml</td>
<td colspan="1">5</td>
<td colspan="1">5</td></tr>
<tr>
<td><strong>Turret</strong></td>
<td>-/-</td>
<td>Hand of Nod</td>
<td>GUN</td>
<td>structures.yaml</td>
<td colspan="1">8</td>
<td colspan="1">8</td></tr>
<tr>
<td><strong>Sam Site</strong></td>
<td>-/-</td>
<td>Hand of Nod</td>
<td>SAM</td>
<td>structures.yaml</td>
<td colspan="1">5</td>
<td colspan="1">5</td></tr>
<tr>
<td><strong>Chain Link Barrier</strong></td>
<td>-/-</td>
<td>Construction Yard</td>
<td>CYCL</td>
<td>structures.yaml</td>
<td colspan="1">9</td>
<td colspan="1">9</td></tr>
<tr>
<td><strong>Repair Facility</strong></td>
<td>-/-</td>
<td>Power Plant</td>
<td>FIX</td>
<td>structures.yaml</td>
<td colspan="1">9</td>
<td colspan="1">8</td></tr>
<tr>
<td><strong>Helipad</strong></td>
<td>-/-</td>
<td>Hand of Nod</td>
<td>HPAD</td>
<td>structures.yaml</td>
<td colspan="1">13<sup>1</sup></td>
<td colspan="1">10</td></tr>
<tr>
<td><strong>Obelisk of Light</strong></td>
<td>-/-</td>
<td>Communications Center</td>
<td>OBLI</td>
<td>structures.yaml</td>
<td colspan="1">11</td>
<td colspan="1">11</td></tr>
<tr>
<td><strong>Airfield</strong></td>
<td>-/-</td>
<td>Refinery</td>
<td>AFLD</td>
<td>structures.yaml</td>
<td colspan="1">5</td>
<td colspan="1">5</td></tr>
<tr>
<td><strong>Concrete Barrier</strong></td>
<td>-/-</td>
<td>Construction Yard</td>
<td>BRIK</td>
<td>structures.yaml</td>
<td colspan="1">13</td>
<td colspan="1">13</td></tr>
<tr>
<td><strong>Temple of Nod</strong></td>
<td>-/-</td>
<td>Communications Center</td>
<td>TMPL</td>
<td>structures.yaml</td>
<td colspan="1">13</td>
<td colspan="1">13</td></tr></tbody></table>
<p><sup>1</sup> After takeover of an opponent's building, which is true for the preconditions (on the oppponent's side). The Helipad and the accompanying units are only buildable in the multiplayer for the NOD.</p>


### Units
<table>
<tbody>
<tr>
<th>Type</th>
<th>Prerequisite</th>
<th>OpenRA ID</th>
<th>File</th>
<th colspan="1"><span>Mission (>=)</span></th>
<th colspan="1">BuildLevel</th></tr>
<tr>
<td><strong>Minigunner</strong></td>
<td>Hand of Nod</td>
<td>E1</td>
<td>infantry.yaml</td>
<td colspan="1">2</td>
<td colspan="1">1</td></tr>
<tr>
<td><strong>Flamethrower</strong></td>
<td>Hand of Nod</td>
<td>E4</td>
<td>infantry.yaml</td>
<td colspan="1">5</td>
<td colspan="1">5</td></tr>
<tr>
<td><strong>Rocket Soldier</strong></td>
<td>Hand of Nod</td>
<td>E3</td>
<td>infantry.yaml</td>
<td colspan="1">3</td>
<td colspan="1">3</td></tr>
<tr>
<td><strong>Engineer</strong></td>
<td>Hand of Nod</td>
<td>E6</td>
<td>infantry.yaml</td>
<td colspan="1">2</td>
<td colspan="1">2</td></tr>
<tr>
<td><strong>Recon Bike</strong></td>
<td>Airfield</td>
<td>BIKE</td>
<td>vehicles.yaml</td>
<td colspan="1">5</td>
<td colspan="1">5</td></tr>
<tr>
<td><strong>Harvester</strong></td>
<td>Airfield, Refinery</td>
<td>HARV</td>
<td>vehicles.yaml</td>
<td colspan="1">7</td>
<td colspan="1">7</td></tr>
<tr>
<td><strong>Buggy</strong></td>
<td>Airfield</td>
<td>BGGY</td>
<td>vehicles.yaml</td>
<td colspan="1">5</td>
<td colspan="1">5</td></tr>
<tr>
<td><strong>Light Tank</strong></td>
<td>Airfield</td>
<td>LTNK</td>
<td>vehicles.yaml</td>
<td colspan="1">5</td>
<td colspan="1">5</td></tr>
<tr>
<td><strong>APC</strong></td>
<td>Hand of Nod, Airfield</td>
<td>APC</td>
<td>vehicles.yaml</td>
<td colspan="1">5<sup>1</sup></td>
<td colspan="1">5</td></tr>
<tr>
<td><strong>Flame Tank</strong></td>
<td>Airfield, Communications Center</td>
<td>FTNK</td>
<td>vehicles.yaml</td>
<td colspan="1">9</td>
<td colspan="1">9</td></tr>
<tr>
<td><strong>Stealth Tank</strong></td>
<td>Airfield, Communications Center</td>
<td>STNK</td>
<td>vehicles.yaml</td>
<td colspan="1">11</td>
<td colspan="1">12</td></tr>
<tr>
<td><strong>Mobile Artillery</strong></td>
<td>Airfield</td>
<td>ARTY</td>
<td>vehicles.yaml</td>
<td colspan="1">9</td>
<td colspan="1">9</td></tr>
<tr>
<td><strong>Transport Chinook Helicopter</strong></td>
<td>Helipad, Airfield</td>
<td>TRAN</td>
<td>aircraft.yaml</td>
<td colspan="1">-/-</td>
<td colspan="1">98</td></tr>
<tr>
<td><strong>Apache Attack Helicopter</strong></td>
<td>Helipad, Airfield</td>
<td>HELI</td>
<td>aircraft.yaml</td>
<td colspan="1">-/-</td>
<td colspan="1">10</td></tr>
<tr>
<td><strong>Chemical Warrior</strong></td>
<td>Hand of Nod, Temple of Nod</td>
<td>E5</td>
<td>infantry.yaml</td>
<td colspan="1">-/-</td>
<td colspan="1">99</td></tr>
<tr>
<td><strong>Commando</strong></td>
<td>Hand of Nod, Temple of Nod</td>
<td>RMBO</td>
<td>infantry.yaml</td>
<td colspan="1">-/-</td>
<td colspan="1">98</td></tr>
<tr>
<td><strong>SSM Launcher<br /></strong></td>
<td>Airfield, Temple of Nod</td>
<td>MLRS</td>
<td>vehicles.yaml</td>
<td colspan="1">-/-</td>
<td colspan="1">98</td></tr>
<tr>
<td><strong>MCV</strong></td>
<td>Airfield, Temple of Nod</td>
<td>MCV</td>
<td>vehicles.yaml</td>
<td colspan="1">-/-</td>
<td colspan="1">15</td></tr>
<tr>
<td><strong>Hover Craft</strong></td>
<td>-/-</td>
<td>Renamed to: Landing Craft (LST)</td>
<td>ships.yaml</td>
<td colspan="1">-/-</td>
<td colspan="1">99</td></tr>
<tr>
<td><strong>Cargo Plane</strong></td>
<td>-/-</td>
<td>C17</td>
<td>aircraft.yaml</td>
<td colspan="1">-/-</td>
<td colspan="1">0</td></tr></tbody></table>

## Sources

* [Original CnC Manual](http://cnc-comm.com/files/CC-Manual.pdf)
* [OpenRA YAML-Files](https://github.com/OpenRA/OpenRA/tree/c7c816f22e59e4ff5b2f851400a2373f66b4c140/mods/cnc/rules)
* [CnC Gold Let's Play](https://www.youtube.com/playlist?list=PLw2L04beHwWBCuZoFrv0teMAiQats6xmu)
* [CnC Gold Walkthrough](http://www.gamefaqs.com/pc/196961-command-and-conquer-gold-edition/faqs/53549)
* [Extracted CnC-Variables incl. BuildLevels](http://nyerguds.arsaneus-design.com/cnc95upd/inirules/)