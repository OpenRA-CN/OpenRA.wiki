This guide was last updated 2016-08-27 and works for the 20160508 release.

This guide will be a in depth guide on how to create a new unit. It will be in two parts, the first part (the simple part) will explain how to clone a unit, this is good in the way that you do not have to modify the sequences files at all. The second part (the not so simple way) will explain how to create a new unit from scratch. The guide was done for mods based on Red Alert, but should work well with both c&c and d2k.

# Cloning a unit (The simple way)
First we need to decide to clone a unit, for this example we will create a missile submarine for the allies based on  real life OHIO-class Ballistic Submarine. First of all lets take a look at the code in parts. Lets open the rules/ships.yaml file now, and search for MSUB.
Copy the first part of the code text; you can implement your unit in a map or in the whole mod.
If you want to have the submarine in the whole mod, post it at the bottom of the ships.yaml file.
If you want to have it in a map, open the map's `map.yaml` and scroll to `Rules:` or open the map's `rules.yaml`, then paste it.

Scroll up to the start of your new code and lets get to editing it.

```yaml
MSUB:
	Inherits: ^Ship
	Buildable:
		Queue: Ship
		BuildPaletteOrder: 60
		Prerequisites: ~spen, stek, ~techlevel.unrestricted
	Valued:
		Cost: 2400
	Tooltip:
		Name: Missile Submarine
		Description: Submerged anti-ground unit armed with\nlong-range ballistic missiles.\nCan detect other submarines.\n  Strong vs Buildings, Ground units\n  Weak vs Naval units, Aircraft\n  Special Ability: Submerge
	Health:
		HP: 400
	Armor:
		Type: Light
	Mobile:
		ROT: 3
		Speed: 42
	RevealsShroud:
		Range: 6c0
```

There we go, Now to edit the code. This is what everything does:

* MSUB: Code name for unit.
* Inherits: What am I? (i.ex ^Ship. Do not change this when we clone units)
* Buildable: The unit is buildable.
* Buildable / Queue: What tab is this unit in? (i.ex. the ship/boat tab)
* Buildable / BuildPaletteOrder: Where is the icon in the gridview? Lower number = Top-Left, Higher number = Bottom Right. (If unsure, do not change)
* Buildable / Prerequisites: What building(s) do I need to build this unit? (check buildings.yaml for code names.)
* Valued / Cost: How much do I cost (Build time depends on how much do it cost)?
* Tooltip / Name: Name of the unit.
* Tooltip / Description: Detailed information about the unit.
* Health / HP: How many health-points do I have?
* Armor / Type: Which armor do I have (There is: None, Wood, Light, Heavy and Concrete)?
* Mobile / ROT: How Long does it take to rotate?
* Mobile / Speed: How fast is the Unit?
* RevealsShroud / Range = How far can I see? (6c0 = I can see 6 cells far.)

Our code should be changed to this, but of course you can change the speed and cost etc.:

```yaml
OHIOSUB:
	Inherits: ^Ship
	Buildable:
		Queue: Ship
		BuildPaletteOrder: 60
		Prerequisites: ~syrd, atek,  ~techlevel.unrestricted
	Valued:
		Cost: 240
	Tooltip:
		Name: 'Ohio'-Class Ballistic Sub
		Description: Submerged anti-ground unit armed with \nlong-range ballistic missiles.\n  Strong vs Buildings\n  Weak vs Everything\n  Special Ability: Submerge
	Health:
		HP: 2000
	Armor:
		Type: Wood
	Mobile:
		ROT: 2
		Speed: 70
	RevealsShroud:
		Range: 2c0
	RenderSprites:
		Image: MSUB
```

What did we do?
We changed the codename for the unit, made the prerequisites so instead of the soviet tech center and subpen, we need the allied tech center and the naval yard.
And we changed the in-game name to a very detailed one.
We changed health, speed, the revealshroud-range and the armor.

But why do we need RenderSprites / Image:?
That's because our OHIOSUB has no _sequence_, so we are using the sequence of our `MSUB` instead.
You can use almost every other unit, for example `Image: JEEP`.

Lets head on to the next step, shall we.
Copy this part of our `MSUB` and paste it below our new code.

```yaml
	Targetable:
		TargetTypes: Ground, Water, Repair
		UpgradeTypes: underwater
		UpgradeMaxEnabledLevel: 0
	Targetable@UNDERWATER:
		TargetTypes: Underwater, Repair
		UpgradeTypes: underwater
		UpgradeMinEnabledLevel: 1
	Cloak:
		CloakTypes: Underwater
		InitialDelay: 0
		CloakDelay: 100
		CloakSound: subshow1.aud
		UncloakSound: subshow1.aud
		WhileCloakedUpgrades: underwater
		Palette: submerged
	Armament:
		Weapon: SubMissile
		LocalOffset: 0,-171,0, 0,171,0
		FireDelay: 2
	AttackFrontal:
```

* Targetable: I'm targetable.
* Targetable / TargetTypes: What can attack me when this Targetable definition is active? (Repair: Mechanics can repair me.)
* Targetable / UpgradeTypes: Which Upgrade(s) do I need that this definition is active?
* Targetable / UpgradeMinEnabledLevel: The minimum of Upgrades needed to have this definition active.
* Targetable@UNDERWATER: Basically the same as the one above. The Upgrades on this one only make it active when submerged. The definition above is active when surfaced.

* Cloak: I'm cloaked.
* Cloak / CloakTypes: Which CloakType do I have?
* Cloak / Initialdelay: How fast do I cloak after I'm built? (In ticks) (0 = Comes out of factory cloaked)
* Cloak / CloakDelay: How fast do I re-cloak? (In ticks)
* Cloak / CloakSound: Sound to use when I cloak. Put custom files in bits folder (for mods) or in the map folder (for maps).
* Cloak / UncloakSound: Sound to use when I uncloak.
* Cloak / WhileCloakedUpgrades: Which Upgrade do I have while I'm cloaked? (Means I grant the `underwater` upgrade when I'm cloaked (which also activates the second Targetable definition).) 
* Cloak / Palette: Which (Color-)Palette do I use while being cloaked?

* Armament: I'm armed.
* Armament / Weapon: What weapon do I use?
* Armament / LocalOffset: Where do I fire from?
* Armament / FireDelay: Time (in frames) until the weapon can fire again.

* AttackFrontal: I do not have a turret so I need to face the target to attack.

Please do not change things here.
It'll be cloaked and it can target water and ground with the weapon we copied from our MSUB.

We're going to the next part of our `MSUB`. Again, copy the code and paste it below the code we just added.

```yaml
	SelectionDecorations:
		VisualBounds: 44,44
	AutoTarget:
		InitialStance: HoldFire
		InitialStanceAI: ReturnFire
	DetectCloaked:
		CloakTypes: Underwater
		Range: 4c0
	RenderDetectionCircle:
	Explodes:
		Weapon: UnitExplodeSubmarine
		EmptyWeapon: UnitExplodeSubmarine
	-MustBeDestroyed:
```

* AutoTarget: Do I auto pick targets?
* AutoTarget / InitialStance: Which stance do I have?
* AutoTarget / InitialStanceAI: Which stance do I have when an AI controls me?

* SelectionDecorations / VisualBounds: How big is my selection box?

* DetectCloaked: I can detect cloaked/submerged Units.
* DetectCloaked / CloakTypes: Which type of cloak do I detect?
* DetectCloaked / Range: in which radius do i detect cloaked?

* RenderDetectionCircle: Shows the circle which desplays our DetectionRadius.

* Explodes: I explode when I die.
* Explodes / Weapon: Which "Weapon" do I use if I explode (for example arty explosion).
* Explodes / EmptyWeapon: Which "Weapon" do I use if I explode and I have no ammo (= I can't shoot)?

* -MustBeDestroyed: I don't have to be destroyed to end the game. (- means that we remove this trait definition we inherited from `^Ship`.)

That's it for our code. The final code should look like this:

```yaml
	OHIOSUB:
		Inherits: ^Ship
		Buildable:
			Queue: Ship
			BuildPaletteOrder: 60
			Prerequisites: ~syrd, atek, ~techlevel.medium
		Valued:
			Cost: 240
		Tooltip:
			Name: 'Ohio'-Class Ballistic Sub
			Description: Submerged anti-ground unit armed with \nlong-range ballistic missiles.\n  Strong vs Buildings\n  Weak vs Everything\n  Special Ability: Submerge
		Health:
			HP: 2000
		Armor:
			Type: Wood
		Mobile:
			ROT: 2
			Speed: 70
		RevealsShroud:
			Range: 1c0
		RenderSprites:
			Image: MSUB
		Targetable:
			TargetTypes: Ground, Water, Repair
			UpgradeTypes: underwater
			UpgradeMaxEnabledLevel: 0
		Targetable@UNDERWATER:
			TargetTypes: Underwater, Repair
			UpgradeTypes: underwater
			UpgradeMinEnabledLevel: 1
		Cloak:
			CloakTypes: Underwater
			InitialDelay: 0
			CloakDelay: 100
			CloakSound: subshow1.aud
			UncloakSound: subshow1.aud
			WhileCloakedUpgrades: underwater
			Palette: submerged
		Armament:
			Weapon: SubMissile
			LocalOffset: 0,-171,0, 0,171,0
			FireDelay: 2
		AttackFrontal:
		SelectionDecorations:
			VisualBounds: 44,44
		AutoTarget:
			InitialStance: HoldFire
			InitialStanceAI: ReturnFire
		DetectCloaked:
			CloakTypes: Underwater
			Range: 4c0
		RenderDetectionCircle:
		Explodes:
			Weapon: UnitExplodeSubmarine
			EmptyWeapon: UnitExplodeSubmarine
		-MustBeDestroyed:
```
The above code will work and add a ballistic submarine for allies, now there are alot of code that the sub does not use (and cannot use) but there are some codes we can use. For example.

We add `JamsMissiles:` to our Code:

```yaml
	JamsMissiles:
		Range: 20c0
		AlliedMissiles: false
```
The unit will be able to deflect missiles in a range of 20 cells.

```yaml
	RenderRangeCircle:
```

This will add a range circle around your unit so you know exactly how far your unit can fire. A nice little function.

There are a lot of code that the Missile Sub is not using, some might work, some might not. But i will post it here anyways.

Turret code example:
```yaml
	Turreted:
		ROT: 7
		Offset: 341,0,128
	Armament@PRIMARY:
		Weapon: Stinger
		LocalOffset: 0,-100,0, 0,100,0
		LocalYaw: 64, -64
	Armament@SECONDARY:
		Weapon: DepthCharge
		LocalOffset: 0,-100,0, 0,100,0
		LocalYaw: 80, -80
	Armament@TERTIARY:
		Weapon: StingerAA
		LocalOffset: 0,-100,0, 0,100,0
		LocalYaw: 64, -64
	AttackTurreted:
```

In this example I've taken the code from the Allied Destroyer. It has a turret, Turret Rotation is 7, and the turret is located at 341,0,128 of this unit. Its Primary weapon is a stinger and the secondary weapon is depth charges for sub. the tertiary weapon is for airunits (AA = AntiAir). 
You have to delete our old weapon. `#` means you comment something and the game will ignore it.
```yaml
	#Armament:
	#	Weapon: SubMissile
	#	LocalOffset: 0,-171,0, 0,171,0
	#	FireDelay: 2
```

You can get most code from units that use and add it to your unit, if you want a unit that acts in a specific way try to think of a unit that already exist and mimic that. It's ALWAYS easier to copy something that already works then to make something from scratch.

Either way you're done. Save the file and close it down, test your new unit! :)

# Creating a new unit from scratch
The not so simple way to do it. If you want to do this use the above example code of the Ohio Ballistic Sub. But do not add this code:

```yaml
	RenderSprites:
		Image: MSUB
```

Remember if you want to create a unit from scratch you will need a SHP of the unit and a unit ICON. Put these in the bits folder (maps: in the map folder) and make sure they have the same name as your unit name code (In this example OHIOSUB.shp and OHIOSUBICON.shp)

Go into your sequence folder and open the right yaml file (in this case ships.yaml)

Search for the unit you cloned. In this case I searched for msub and found this, copy and paste it at the bottom (maps: ´sequences´). Make the last code look like this:
```yaml
	msub:
		idle:
			Start: 0
			Facings: 16
		icon: msubicon
			Start: 0
	ohiosub:
		idle:
			Start: 0
			Facings: 16
		icon: ohiosubicon
			Start: 0
```


### What now?
Well, we gone through two ways to add a new unit. Now it's time for you to save all the edited files and test the game!

In depth guide by HSFOutcast (Edited by abc013).