Everything about weapons, warheads, explosions etc.

(Description follows)

```
	Burst: 2					# If present, the unit fires a burst
```
```
	BurstDelay: 0				# Defines the period of bursts in ticks
```
```
	Projectile: Bullet			
		Speed: 5				# Speed of projectile
		High: yes			# If it fires on a high tray like artillery does
		Angle: .1			# The angle of the high tray
		Inaccuracy: 5			# Inaccuracy of the projectile, the higher the more inaccurate
		Image: ""			# Image of Projectile
```
```
	Projectile: Missile
		Arm: 5
		High: yes
		Shadow: no
		Proximity: yes
		Inaccuracy: 3
		Image: DRAGON
		ROT: 6
		Trail: smokey
		Speed: 35
		RangeLimit: 40
```
```
	Projectile: LaserZap
		BeamRadius: 1
		UsePlayerColor: true
```
```
	Report: RAMGUN2				# Sound (?)
```
```
	ROF: 40					# Rate of Fire
```
```
	Range: 7
```
```
	ValidTargets: Ground, Air		# Defines at what targets the weapon can shoot at
```
```
	Warhead:
		Damage: 500
		Spread: 10
		Versus: 
			None: 90%
			Wood: 75%
			Light: 60%
			Heavy: 25%
		Explosion: 8
		InfDeath: 3
		ImpactSound: xplobig4
```