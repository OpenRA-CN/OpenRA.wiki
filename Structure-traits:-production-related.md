This branch is about strucutres, which are able to produce units in any way.

Give each building the possibility to have it's own productionqueue. (Like in CNC)

1. Open up /ra/rules/system
2. Right at the beginning there are productionqueue's for everything you need. (Infantry, Vehicle, etc...)
3. Delete them
4. Add this to all structure in /ra/rules/structures which should produce.
Rallypoint-trait, Production-trait, ProductionQueue-trait, ProductionBar-trait (some might be already there)
5. Make sure it also got the other traits like:

At ProductionBar-trait change type to whatever you like.
There is: Infantry, Aircraft, Vehicle, Building, Defense

If you just want to make a building/unit in RA produce units and not have its own productionqueue leave this trait away.


```
RallyPoint:			# Defines the rallypoint of a structure which is producing units
   Exit@1:			# Exit number one (below is stated how and where the unit leaves)
      SpawnOffset: -1,19		
      ExitCell: 0,2
   Exit@2:			# Exit number two (you don't need two, just name one trait "Exit:")
      SpawnOffset: -17,15
      ExitCell: 0,2
```
```
   ProductionBar:			# Adds a productionbar when building is built (like CNC)
```
```
   ProductionQueue:		# States what kind of productionbar will be added
      Type: Infantry		# In this example we got "infantry"
      BuildSpeed: .4		# Buildspeed factor
      LowPowerSlowdown: 3		# When you got low power, how much the building will slow down
```
```	
   Production:			# Structure is able to produce
      Produces: Infantry		# States what the structure is able to produce
```
```
   PrimaryBuilding: 		# Can this building be selected to be a primary building?
```