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

### Partial Documentation of traits (In Progress)
Documentation: Valid as of 6/02 test branch. 

All entries are default values. 
These are sorted and in alphabetical order in each of the groups.

Any -> means that the second trait is listed inside the first, i.e. LimitedAmmo->Ammo looks like: 

```
LimitedAmmo:
  Ammo: 3
```

**Sorted traits**:

[Unit traits: Money-related](https://github.com/OpenRA/OpenRA/wiki/Unit-Traits:-Money-related)

**Unsorted traits below**: 
```
LimitedAmmo: 	# If present, unit will have limited ammunition specified below
  Ammo: 0	# amount of ammo
  PipCount: 0	# number of little squares to display amount of ammo; if 0, defaulted as number of ammo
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

