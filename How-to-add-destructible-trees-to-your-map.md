This guide assumes you have knowledge of creating and editing OpenRA maps (See [Mapping](https://github.com/OpenRA/OpenRA/wiki/Mapping)).

In both RA and TD you just have to add following lines to `^Tree:` under `Rules:`
```
TargetableBuilding:
	TargetTypes: Ground
```
This allows the trees to be targeted by any weapon that can target the `TargetType` `Ground`.
<br>Note: If you use a newer version than 20150901, you only want `Targetable:` instead of `TargetableBuilding:`.

The RA and TD mods also have (at the moment unused) artwork for dieing trees, so you can add:
```
WithDeathAnimation:
	DeathSequence: dead
	UseDeathTypeSuffix: false
```
The yaml in total should look like this:
(Without other additions you did to your map.)
```
Rules:
	^Tree:
		TargetableBuilding:
			TargetTypes: Ground
		WithDeathAnimation:
			DeathSequence: dead
			UseDeathTypeSuffix: false
```

Fur further information, see [#9102](https://github.com/OpenRA/OpenRA/pull/9102).
- Code by deniz1a