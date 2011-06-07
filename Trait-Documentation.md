This information can all be extracted from the source code, but that's not very accessible for modders. Some bits that have been asked about:

### Things that give you money periodically.

Attach the CashTrickler trait to the actor which should give money. It will give a fixed amount every N ticks to the player which owns it.

**Requires**: Nothing, although you possibly want Capturable to make it useful.  
**Conflicts with**: Nothing
```
CashTrickler:
  Amount: 10        # amount of money to give each time
  Period: 50        # number of ticks to wait between giving money
  ShowTicks: true   # whether to show the cash tick indicators (+$10 rising from building)
  TickLifetime: 30  # how long the cash tick indicator should be shown for
  TickVelocity: 1   # pixels/tick upward movement of the cash tick indicator
```

### Quickly document your favorite trait here!

### Temporary Documentation of traits (In Progress)
Documentation: Valid as of 6/02 test branch. All entries are default values. These are listed in alphabetical order. 
I think I will reorganize these once this list starts to get unreadably long. 

```
GivesBounty:	# If present, unit will give bounty on death
  Percentage: 10	# Percent of cost given as bounty
  LevelMod: 125		# If unit is level k, then gives k*1.25 times the amount of bounty. 
 # Not sure if this is implemented as desired: as is, implies that a level 4 unit gives 5x the bounty of a level 1 unit, 
 # as opposed to 1.25^4 = 2.44 times. 
```
```
LimitedAmmo: 	# If present, unit will have limited ammunition specified below
  Ammo: 0	# amount of ammo
  PipCount: 0	# number of little squares to display amount of ammo; if 0, defaulted as number of ammo
```
```
StoresOre:	# If present, unit has the ability to store ore
  PipCount: 0   # number of little squares used to display how filled unit is
  Capacity: 0	# Amount of ore storable by unit
```
```
SupplyTruck:	# If present, unit has the abilities of a supply truck
  Payload: 500	# The amount of supplies (money) that will be sent
```
```
Tooltip:	# (in Valued.cs)
  Name: ""		# Name of unit
  Description: ""	# Description seen on tooltip
  Icon: null		#???
```
```
Valued: 
  Cost: 0	# Cost of producing unit in game
```

