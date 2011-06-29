This information can all be extracted from the source code, but that's not very accessible for modders. Some bits that have been asked about:

### Edit Units/Structures to generate funds in a set periodic time

Attach the CashTrickler trait to the actor which should give money. It will give a fixed amount every N ticks to the player which owns it.

**Requires**: Nothing, although you possibly want add the trait "Capturable" to make it useful.  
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
Documentation: Valid as of 6/02 test branch. (Plus some out of 6/28)

All entries are default values. 
These are sorted and in alphabetical order in each of the groups.

Any -> means that the second trait is listed inside the first, i.e. LimitedAmmo->Ammo looks like: 

```
LimitedAmmo:
  Ammo: 3
```

**Quick Tweak Guides**:

[Edit Objects to generate funds in a set periodic time](https://github.com/OpenRA/OpenRA/wiki/Edit Objects to generate funds in a set periodic time)

[Give each building the possibility to have it's own productionqueue. (Like in CNC)](https://github.com/OpenRA/OpenRA/wiki/Give each building the possibility to have it's own productionqueue. (Like in CNC))

**Sorted traits**:

[Unit traits: Money-related](https://github.com/OpenRA/OpenRA/wiki/Unit-Traits:-Money-related)

[Unit traits: Ammo-related](https://github.com/OpenRA/OpenRA/wiki/Unit-Traits:-Ammo-related)

[Structure traits: Production-related](https://github.com/OpenRA/OpenRA/wiki/Structure-Traits:-Production-related)

[Unit traits: Cloak-related](https://github.com/OpenRA/OpenRA/wiki/Unit-Traits:-Cloak-related)

[Unit traits: Veterancy-related](https://github.com/OpenRA/OpenRA/wiki/Unit-Traits:-Veterancy-related)

[Weapon traits: Basics](https://github.com/OpenRA/OpenRA/wiki/Weapon-Traits:-Basics)

**Unsorted traits below**: 

```
Tooltip:		# (in Valued.cs)
  Name: ""		# Name of unit
  Description: ""	# Description seen on tooltip
  Icon: null		# ???
```

**Requires**: Set animation-sequences for specified unit in sequences.yaml

```
	Transforms:						# If present, the unit is able to transform
		IntoActor: fact					# Defines in what to transform
		Offset:-1,-1					# 
		Facing: 108					# Facing before transforming animation
		TransformSounds: constru2.aud, hvydoor1.aud	# Transform sounds
		NoTransformSounds: deploy1.aud			# Sound if not able to transform
```

