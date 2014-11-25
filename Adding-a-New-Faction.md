This is a step-by-step guide on how to add a new faction to the RA mod. Having more than just two teams can make for very interesting mods!

Break out your favorite sophisticated text file editor (Notepad++, ConText, Editra, etc.), because this is all work with ".yaml" files. Proper indentation is very important for work with these ".yaml" files.

This procedure should work universally for all the mods, but for this example's sake, we will use the Red Alert mod (or rather, a copy of it). I always recommend making a "sandbox" copy of a mod so if anything goes wrong, you still have the originals right there and handy. It also makes a great testing environment.

The files we need to edit are:
* world.yaml (located inside the mod's /rules/ directory)
* chrome.yaml (located in the mod's main directory)
* voices.yaml (located in the mod's main directory)
* structures.yaml (located in the mod's /rules/ directory)

# world.yaml
First, you need to edit your world.yaml file, located in the /rules/ directory, which contains stuff about your mod's world; such as the factions the game will render.

Look for this code snippet:
```yaml
	Country@0:
		Name: Allies
		Race: allies
	Country@1:
		Name: Soviet
		Race: soviet
```
Copy the Country@1 block (all three lines), and paste it under the Soviet part. Replace the @1 with a @2.

(You can place it all in between or even above Country@0 as well. The rule is that they stay together in a group. The @ symbol is also just a way to label a trait that is repeatedly used, such as Country: here, so you can name them whatever you like, like @allies or @soviet. Also note that when creating a map, it will use the first listed faction as the defaults for "Neutral" and "Creeps" groups in a map.yaml file, so I usually also make a "Non-Playable Faction" definition; but this is not important for this tutorial.)

Replace the Name: trait with the faction's name. This should be the name that will show up in-game (for example, "Great Britain"). In programming terms, this is just a string; a block of text to output.

Replace the Race: trait with a name too. This one is special though, because this is what the game engine uses to read across your mod as the faction you define, so to make it easier for you, name it something short, sweet, and simple (ie: brits). So now, mod-wide, when you need to refer to the faction, you don't write Great Britain, but brits.

The final code should look like this:
```yaml
	Country@0:
		Name: Allies
		Race: allies
	Country@1:
		Name: Soviet
		Race: soviet
	Country@2:
		Name: Great Britain
		Race: brits
```
So all of that helps "define" our faction. Now the game knows it exists by definition. But you will not get much else, because there is some more to do to make it truly playable.

For our next step, we need to fix the starting units for our new faction. Search for this code now:
```yaml
	MPStartUnits@mcvonly:
		Class: none
		Races: soviet, allies
		BaseActor: mcv
	MPStartUnits@lightallies:
		Class: light
		Races: allies
		BaseActor: mcv
		SupportActors: e1,e1,e1,e3,e3,jeep,1tnk
		InnerSupportRadius: 3
		OuterSupportRadius: 5
```
Under MPStartUnits@mcvonly:, you add your faction in the races trait, using your faction's race label you gave it.

Now if you clone allies or soviet, copy and paste the MPStartUnit@light(soviet/allies) and heavy(soviet/allies). Replace the @ name with your faction's name. In this example we would write @lightbrits. Replace the race trait with our faction's race name (again, brits).

The BaseActor is our main unit, the MCV. The Support Actors are the support units, like the spare soldiers/tanks you get. In the light starting unit class we start with 3 rifle infantry (e1), 2 rocket infantry (e3), one ranger (jeep), and a light tank (1tnk). These codes can be found under the /rules/ directory, in the infantry.yaml, vehicles.yaml, ships.yaml and aircraft.yaml files to get the unit codes. When you start designing your own units, you can throw your definitions here for your team to start with.

The edited code should look like this now:
```yaml
	MPStartUnits@mcvonly:
		Class: none
		Races: soviet, allies, brits
		BaseActor: mcv
	MPStartUnits@lightbrits:
		Class: light
		Races: brits
		BaseActor: mcv
		SupportActors: e1,e1,e1,e3,e3,jeep,1tnk
		InnerSupportRadius: 3
		OuterSupportRadius: 5
	MPStartUnits@heavybrits:
		Class: heavy
		Races: brits
		BaseActor: mcv
		SupportActors: e1,e1,e1,e3,e3,jeep,1tnk,2tnk,2tnk,2tnk
		InnerSupportRadius: 3
		OuterSupportRadius: 5
```
Naturally, you want to keep the Allies/Soviet definitions. Do not remove them. I just took them out from this example to cut the size of this tutorial down.

You also do not want to make a new "mcvonly" definition. Just throw in your faction's race name. And if you make another faction, throw that one's race name in there too. You only need one mcvonly definition here.

### What have we accomplished?
* Defining the faction's existence by making a name and race.
* Made the starting units accessible for the faction.

We're done with the world.yaml file now. Save it and close.

(Optionally, you can take all those snippets and put them in a separate section of the world.yaml file so it's easier to look up and edit instead of being mixed in the clutter of the other world.yaml definitions.)

# chrome.yaml
The next of the files we need to edit is the chrome.yaml file, located in the main directory of the mod. This is the file that maintains your User Interface. Without this code, the game will crash.

Start by copying/pasting this code:
```yaml
	chrome-allies: chrome-allies.png
		specialbin-top: 0,0,30,51
		specialbin-middle: 0,51,30,51
		specialbin-bottom: 0,153,30,39
		moneybin: 192,0,320,31
		radar: 297,31,210,222
		tooltip-bg: 0,288,272,136

	power-allies: chrome-allies.png
		power-indicator: 187,4,4,7

	palette-allies: chrome-allies.png
		top: 297,288,201,9
		dock-top: 498,274,14,23
		bottom: 297,489,201,9
		dock-bottom: 498,489,14,23
		bg-0: 297,297,201,48
		dock-0: 498,297,14,48
		bg-1: 297,345,201,48
		dock-1: 498,345,14,48
		bg-2: 297,393,201,48
		dock-2: 498,393,14,48
		bg-3: 297,441,201,48
		dock-3: 498,441,14,48

	digits-allies: chrome-allies.png
		0: 32,0,13,17
		1: 45,0,13,17
		2: 58,0,13,17
		3: 71,0,13,17
		4: 84,0,13,17
		5: 97,0,13,17
		6: 110,0,13,17
		7: 123,0,13,17
		8: 136,0,13,17
		9: 149,0,13,17
```
What this snippet does is it goes through the material in the /uibits/ directory, and makes cookie-cut rectangles of those graphics files, using the coordinates/dimensions written for the parts.

(The four numbers are written as x,y,w,h; where x and y are the top-left coordinate of your rectangle, and w and h are your width and height sizes of the rectangle you are using to cut the piece out of the graphic. For example, to extract the digit number 9: from chrome-allies.png, the rectangle's top-left coordinate is at (149,0), and the rectangle is 13 pixels wide and 17 pixels tall.)

Replace anything that says "allies" with your faction's race name (here, brits). Unless you have a specific graphic file prepared for this faction, don't change the name of the -allies.png parts in these definitions; otherwise it will try looking for a file that doesn't exist, and then crash. For now, we will use the same file and cut-outs the Allies uses.

(You can make your own UI interfaces. Use your favorite image editor that supports transparency, such as Photoshop or GIMP, to make your own custom UI. Then you can point your faction's chrome definitions to the new file.)

The next part to edit in this file is this part of the code:
```yaml
	tabs-selected: tabs.png
		allies-Building: 0,0,27,41
		allies-Defense: 0,40,27,41
		allies-Infantry: 0,80,27,41
		allies-Vehicle: 0,120,27,41
		allies-Plane: 80,160,27,41
		allies-Helicopter: 0,160,27,41
		allies-Ship: 0,200,27,41
		soviet-Building: 80,0,27,41
		soviet-Defense: 80,40,27,41
		soviet-Infantry: 80,80,27,41
		soviet-Vehicle: 80,120,27,41
		soviet-Plane: 80,160,27,41
		soviet-Helicopter: 0,160,27,41
		soviet-Ship: 80,200,27,41

	tabs-ready: tabs.png
		allies-Building: 27,0,27,41
		allies-Defense: 27,40,27,41
		allies-Infantry: 27,80,27,41
		allies-Vehicle: 27,120,27,41
		allies-Plane: 107,160,27,41
		allies-Helicopter: 27,160,27,41
		allies-Ship: 27,200,27,41
		soviet-Building: 107,0,27,41
		soviet-Defense: 107,40,27,41
		soviet-Infantry: 107,80,27,41
		soviet-Vehicle: 107,120,27,41
		soviet-Plane: 107,160,27,41
		soviet-Helicopter: 27,160,27,41
		soviet-Ship: 107,200,27,41

	tabs-normal: tabs.png
		allies-Building: 54,0,27,41
		allies-Defense: 54,40,27,41
		allies-Infantry: 54,80,27,41
		allies-Vehicle: 54,120,27,41
		allies-Plane: 134,160,27,41
		allies-Helicopter: 54,160,27,41
		allies-Ship: 54,200,27,41
		soviet-Building: 134,0,27,41
		soviet-Defense: 134,40,27,41
		soviet-Infantry: 134,80,27,41
		soviet-Vehicle: 134,120,27,41
		soviet-Plane: 134,160,27,41
		soviet-Helicopter: 54,160,27,41
		soviet-Ship: 134,200,27,41
```
These are the tabs that display the things you build in the game, such as units or structures. The three sections note what state the tab is in (ready, normal, selected), and of course, the cookie-cutter formula to pick specifically which part of the graphic represents which tabs and tab states.

* tabs-normal is for the tabs in their unselected, unbuilt state.
* tabs-selected is for when you select a tab and look through the tab's menu of things to build.
* tabs-ready is when something in the tab is ready to be used.

You can make your own tab images and cookie-cuts. But just to keep it simple, we will use the allies one for now. For all three tabs, just add this code:
```yaml
	tabs-selected: tabs.png
		allies-Building: 0,0,27,41
		allies-Defense: 0,40,27,41
		allies-Infantry: 0,80,27,41
		allies-Vehicle: 0,120,27,41
		allies-Plane: 80,160,27,41
		allies-Helicopter: 0,160,27,41
		allies-Ship: 0,200,27,41
		soviet-Building: 80,0,27,41
		soviet-Defense: 80,40,27,41
		soviet-Infantry: 80,80,27,41
		soviet-Vehicle: 80,120,27,41
		soviet-Plane: 80,160,27,41
		soviet-Helicopter: 0,160,27,41
		soviet-Ship: 80,200,27,41
		brits-Building: 0,0,27,41
		brits-Defense: 0,40,27,41
		brits-Infantry: 0,80,27,41
		brits-Vehicle: 0,120,27,41
		brits-Plane: 80,160,27,41
		brits-Helicopter: 0,160,27,41
		brits-Ship: 0,200,27,41
```
We are almost done here. The last bit of code to change is the flags to represent your faction in the game.
```yaml
	flags: buttons.png
		allies: 30,84,30,15
		soviet: 0,84,30,15
		random: 60,84,30,15
		spectator: 60,84,30,15
```
You can use your program of choice to add a flag to the buttons.png, and then add it to the code, using the x,y,w,h formula to cut out the flag you want. Make sure they're all the same size of 30,15; unless you know how to edit the entire widget interface in the game's lobby system to accommodate larger flag sizes.

(Alternatively, and my recommendation, you can make your own flags.png file and point the trait to that file instead, to keep it separate from the button graphics. It will be great for when you want to have a lot of factions. Some games have had as much as 18 teams, for example).

The code snippet should look like this:
```yaml
	flags: buttons.png
		allies: 30,84,30,15
		soviet: 0,84,30,15
		brits: 30,84,30,15
		random: 60,84,30,15
		spectator: 60,84,30,15
```
Here, we just use the same coordinates/size as the Allies flag.

### What have we accomplished?
* Making the UI (Interface) for our faction.

Save the chrome.yaml file and close it.

# Voices.yaml
The next of the files we need to edit is the voices.yaml file, located in the main directory of the mod. This is the file that controls your units' voices. The game can run without this file, but you won't hear any of your units speak.

The code we want is right on the top of the file. It looks like this:
```yaml
	GenericVoice:
		Variants:
			soviet: .r01,.r03
			allies: .v01,.v03
		Voices:
			Select: await1,ready,report1,yessir1
			Move: ackno,affirm1,noprob,overout,ritaway,roger,ugotit
			Die: dedman1,dedman2,dedman3,dedman4,dedman5,dedman6,dedman7,dedman8,dedman10
		DisableVariants: Die, Burned, Zapped

	VehicleVoice:
		Variants:
			soviet: .r00,.r02
			allies: .v00,.v02
		Voices:
			Select: vehic1,yessir1,report1,await1
			Move: ackno,affirm1
```
As you can probably guess, GenericVoice is used for infantry units, and VehicleVoice is used for the vehicles. Truth is, these names aren't engine-critical. You can make your own trait names; as long as you remember to assign your units that use the voice definition the very name you give the trait.

Variants: define the 'extension' of the filename that the faction will use. For example, if I made my own collection of sound files and I made them end in .allies.wav or .soviet.wav, and assigned those to their race, now when I play the race, it will only use sound files that have that assigned extension. (Do be careful though, because you have to match the same amount of files for each team using this definition, otherwise it will render a non-existent sound and go silent. To remedy this, just define another voice set that the faction will specifically use.)

Voices: tell the system which file names to play at random, depending on the action. Select: plays when you choose the unit, Move: plays when you move the unit. Attack: plays when the unit attacks. Die: plays when the unit dies. There is also "Burned" and "Zapped" for when the unit gets burned up in flames or zapped with an electric shock, but here they are disabled.

Altogether, say you are telling a Soviet tank to move. It will look for any sound file called "ackno" or "affirm1", ending in either .r00 or .r02 (ie: ackno.r00).

So, choose which voice set you want your faction to sound like. Copy-paste the piece you want, and use your faction's race name in its place.

The code should look like this now:
```yaml
	GenericVoice:
		Variants:
			soviet: .r01,.r03
			allies: .v01,.v03
			brits: .v01,.v03
		Voices:
			Select: await1,ready,report1,yessir1
			Move: ackno,affirm1,noprob,overout,ritaway,roger,ugotit
			Die: dedman1,dedman2,dedman3,dedman4,dedman5,dedman6,dedman7,dedman8,dedman10
		DisableVariants: Die

	VehicleVoice:
		Variants:
			soviet: .r00,.r02
			allies: .v00,.v02
			brits: .v00,.v02
		Voices:
			Select: vehic1,yessir1,report1,await1
			Move: ackno,affirm1
```
### What have we accomplished?
* The faction's units can now speak.

# structures.yaml

Now that we have our faction exist, have an interface, and a set of voices, it now needs its arsenal.

Go into the structures.yaml file, located in the /rules/ directory, and look for this snippet:
```yaml
FACT:
	Inherits: ^Building
	Building:
		Power: 0
		Footprint: xxx xxx xxx
		Dimensions: 3,3
	Buildable:
		Queue: Building
		BuildPaletteOrder: 1000
		Prerequisites: ~disabled
	ProvidesCustomPrerequisite@allies:
		Race: allies
		Prerequisite: structures.allies
	ProvidesCustomPrerequisite@soviet:
		Race: soviet
		Prerequisite: structures.soviet
```
Make a copy-paste of any of the "ProvidesCustomPrerequisite" blocks you see here, replace the @ label for your faction, and insert your faction's race name where it says race. Depending on which faction you're cloning, just keep the Prerequisite: trait, unless you're designing your own set of faction assets; in which case you start writing new definitions and assigning the prerequisites for your faction to them.

### What have we accomplished?
* The faction now shares the tech tree of the faction you cloned from, and thus can build units/structures.

# Conclusion

The game should now be able to run, and you can choose the faction you made.