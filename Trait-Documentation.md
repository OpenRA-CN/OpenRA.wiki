This information can all be extracted from the source code or by browsing the *.yaml files in https://github.com/OpenRA/OpenRA/blob/master/mods/ra/ or your local files, but that's not very accessible for modders.

### Quickly tell us which trait you want to get explained!

### Partial Documentation of traits (In Progress)
Documentation: Valid as of 6/02 test branch. (Plus some out of 6/28)

All entries are default values. (Hopefully)
These are sorted and in alphabetical order in each of the groups.

Any -> means that the second trait is listed inside the first, i.e. LimitedAmmo->Ammo looks like: 

```
	LimitedAmmo:
		Ammo: 3
```

**Quick Tweak Guides**:

[Edit Objects to generate funds in a set periodic time](https://github.com/OpenRA/OpenRA/wiki/Edit Objects to generate funds in a set periodic time)

[Give each building the possibility to have it's own productionqueue](https://github.com/OpenRA/OpenRA/wiki/Give each building the possibility to have it's own productionqueue)

[Enable a unit to automatically heal allies](https://github.com/OpenRA/OpenRA/wiki/Enable a unit to automatically heal allies)

[Get a free unit when building is placed](https://github.com/OpenRA/OpenRA/wiki/Give a free unit when building is placed)

**Sorted traits**:

[Inherits: Basics](https://github.com/OpenRA/OpenRA/wiki/Inherits:-Basics)

[Object traits: Render-related](https://github.com/OpenRA/OpenRA/wiki/Object-Traits:-Render-related)

[Structure traits: Basics](https://github.com/OpenRA/OpenRA/wiki/Structure-Traits:-Basics)

[Structure traits: Production-related](https://github.com/OpenRA/OpenRA/wiki/Structure-Traits:-Production-related)

[Unit traits: Basics](https://github.com/OpenRA/OpenRA/wiki/Unit-Traits:-Basics)

[Unit traits: Money-related](https://github.com/OpenRA/OpenRA/wiki/Unit-Traits:-Money-related)

[Unit traits: Ammo-related](https://github.com/OpenRA/OpenRA/wiki/Unit-Traits:-Ammo-related)

[Unit traits: Move-related](https://github.com/OpenRA/OpenRA/wiki/Unit-Traits:-Move-related)

[Unit traits: Cloak-related](https://github.com/OpenRA/OpenRA/wiki/Unit-Traits:-Cloak-related)

[Unit traits: Veterancy-related](https://github.com/OpenRA/OpenRA/wiki/Unit-Traits:-Veterancy-related)

[Unit traits: Attack-related](https://github.com/OpenRA/OpenRA/wiki/Unit-Traits:-Attack-related)

[Weapon traits: Basics](https://github.com/OpenRA/OpenRA/wiki/Weapon-Traits:-Basics)

**Unsorted traits below**: 

```
	Tooltip:		# (in Valued.cs)
		Name: ""	# Name of unit
		Description: ""	# Description seen on tooltip
		Icon: null	# Icon in the build menu on the right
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

[Home](https://github.com/OpenRA/OpenRA/wiki)


