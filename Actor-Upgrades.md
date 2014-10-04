### Introduction
The actor upgrades system is a collection of traits and other objects that can be used to apply modifiers to individual actors.  There are three parts to the upgrade system:

* Upgrade sources that can send messages to an actor in order to activate or deactivate upgrades.  Upgrades can be permanent, timed, or added/removed based on a specific event.
Existing upgrade sources include:
  * Veterancy, via the `GainsExperience` trait.
  * Global prerequisites, via the `GlobalUpgradable` trait.
  * Support powers, via the `GrantUpgradePower` power.
  * Crates, via the `GrantUpgradeCrateEffect` crate effect.
  * Proximity to another actor, via the `UpgradeActorsNear` trait on the source actor.
* The `UpgradeManager` trait on each actor tracks these upgrade events and then notifies the upgrade consuming traits.  There is also a `GlobalUpgradeManager` trait that must be included on the player actor if you wish to use `GlobalUpgradable` sources.
* Upgrade consumers respond to these events and activate additional functionality or apply attribute modifiers.  Traits that define a `RequiresUpgrade` property (see [full traits list](https://github.com/OpenRA/OpenRA/wiki/Traits)) can consume upgrade events.

### Examples

#### Iron Curtain
The Iron Curtain in the Red Alert mod is now implemented using upgrades.

The Iron Curtain structure (`IRON` in mods/ra/rules/structures.yaml) defines an upgrade source that sends an `invulnerability` notification:
```
GrantUpgradePower@IRONCURTAIN:
	Icon: invuln
	ChargeTime: 120
	Description: Invulnerability
	LongDesc: Makes a group of units invulnerable\nfor 20 seconds.
	Duration: 500
	SelectTargetSound: slcttgt1.aud
	InsufficientPowerSound: nopowr1.aud
	BeginChargeSound: ironchg1.aud
	EndChargeSound: ironrdy1.aud
	DisplayRadarPing: True
	Upgrades: invulnerability
```

The invulnerability effect is implemented using three upgrade consumers defined on the `^Vehicle`, `^Tank`, and `^Building` defaults (in mods/ra/rules/defaults.yaml).
```
UpgradeOverlay@IRONCURTAIN:
	RequiresUpgrade: invulnerability
InvulnerabilityUpgrade@IRONCURTAIN:
	RequiresUpgrade: invulnerability
TimedUpgradeBar:
	Upgrade: invulnerability
```

The `UpgradeOverlay` trait produces the red overlay color for invulnerable units.  A different overlay color can be used by adding a `Palette: mypalettename` propery and defining a new palette type in world.yaml.

The `InvulnerabilityUpgrade` trait grants the actual invulnerability effect.  This trait is also used in the Red Alert shellmap to prevent the Allied base from being destroyed.

The `TimedUpgradeBar` trait displays the bar that shows the remaining effect time.  The color of the bar can be changed by defining a `Color` property.