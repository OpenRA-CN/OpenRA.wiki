Everything about weapons, warheads, explosions etc.

(Description follows)

```
	Burst: 2
```
```
	BurstDelay: 0
```
```
	Projectile: Bullet
		Speed: 5
		High: yes
		Angle: .1
		Inaccuracy: 5
		Image: BOMB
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
	Report: RAMGUN2
```
```
	ROF: 40
```
```
	Range: 7
```
```
	ValidTargets: Ground, Air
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