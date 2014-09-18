# AI Does What AI Can

It might happen that you create a custom unit and find out that the Skirmish AI is not using the unit. This is because AI cannot use what it cannot see. I am myself very new to understanding the working of AI, so I will only explain the basics. Once the developers see this post, they can make corrections where necessary.

## Making your AI

Go to your "Rules" folder and open ai.yaml

Every AI that you use in the game is defined here. So copy the first AI code, which will be this:

```
HackyAI@RushAI:
		Name: Rush AI
		BuildingCommonNames:
			ConstructionYard: fact
			Refinery: proc
			Power: powr,apwr
			Barracks: barr,tent
			VehiclesFactory: weap
			Production: barr,tent,weap,afld,hpad,spen,syrd
			Silo: silo
		UnitsCommonNames:
			Mcv: mcv
		BuildingLimits:
			proc: 4
			barr: 1
			tent: 1
			dome: 1
			weap: 1
			spen: 1
			syrd: 1
			hpad: 4
			afld: 4
			atek: 1
			stek: 1
			fix: 1
		BuildingFractions:
			proc: 30%
			powr: 35%
			barr: 1%
			tent: 1%
			weap: 1%
			pbox: 7%
			gun: 7%
			tsla: 5%
			ftur: 10%
			agun: 5%
			sam: 5%
			atek: 1%
			stek: 1%
			fix: 0.1%
			dome: 10%
		UnitsToBuild:
			e1: 50%
			e3: 10%
			apc: 30%
			jeep: 40%
			arty: 15%
			v2rl: 40%
			ftrk: 50%
			1tnk: 70%
			2tnk: 25%
			3tnk: 50%
		SquadSize: 20
```

Go at the bottom of the page and paste it right after the last AI. We want our AI to be passive, that is it relies on long range weapons. so first of all we call it Passive AI and do these changes:

```
HackyAI@PassiveAI:
		Name: Passive AI
```

We can ignore BuildingCommonNames: and UnitsCommonNames: and go right to BuildingLimits: This limits the number of buildings that the AI must have. Since the AI is going to be passive, we want it to accumulate lots of ore so we change the number of proc: to 6 from 4.

We also ignore BuildingFractions: and go right to UnitsToBuild. This tells the AI which units it should build. Lets change v2rl and arty to 60% as we are going for a long range user and add our own entries. Suppose you defined t72 tank as a unit, so add this line.

```
t72: 80%
```

So now the AI will make a lot of your tanks plus a lot of long range units. Start up Skirmish, select your AI and have fun!

- made by Umair Azfar Khan