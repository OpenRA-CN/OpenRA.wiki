# How to create a new weapon

Making a new weapon is very easy in OpenRA. First of all open the `missiles.yaml` from this location:

OpenRA\mods\ra\weapons

Then search for the `SCUD` entry and copy it. Now paste it at the bottom of the file however you can paste it at any place. Now we will make little changes here to make it separate. 

We can give it any name so we call it `LRSCUD` (Long Range Scud). 

We change the rate of fire (`ReloadDelay:`) to `300` (higher means slower) and change the range (`Range:`) from `12c0` to `20c0`.

You can now save the file.

Now go to:

OpenRA\mods\ra\rules

Open the `vehicles.yaml` file and search for `V2RL:` (It will most likely be at the top for just find it using Ctrl + F). now look for `Armament:` and change `SCUD` to `LRSCUD` like this:
```
V2RL:
	Armament:
		Weapon: LRSCUD
```
Now if you run the game, the V2 Rocket Launcher will fire your long range missiles.

You can also change the values of the other fields and look whats happening then.

## Creating a new unit
[click here](https://github.com/OpenRA/OpenRA/wiki/Creating-a-new-unit)
