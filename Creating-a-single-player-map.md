## Where to start

First of all, go into your OpenRA directory and run the Editor

![](http://i57.tinypic.com/1zwnhar.png)

Since I am the author of the "crossfire" mod, I will select the crossfire mod from top right of the window that just opened up. You can feel free to select any mod. I believe that the way OpenRA has been coded, this will work with any mod, provided it has been installed, so if you are going to make a map for my mod, install that mod first.

![](http://i61.tinypic.com/a4pox2.png)

Now select any map with dimensions divisible by 8. Since this is a practice map, I will keep the dimensions very small. I recommend going for 128 x 128 at least so that you have more to do. The bigger it is, the more fun the game is.

![](http://i60.tinypic.com/11uw935.png)

now pan the view to come to the center of the map using the pan tool. There are other icons there on the toolbar which are self explanatory.

![](http://i57.tinypic.com/kbvuio.png)

Now select the construction yard (fact) from the Actors tab towards left and place it roughly in the center of the map. If you are unable to place it, be sure to deselect the pan tool first. Once placed, you can right click to deselect the construction yard.

![](http://i62.tinypic.com/f3b408.png)

Now we will insert 4 waypoints. The order is not that important, just place the points and save the map. You can give it any name and right now I am giving it the name of tutorialmap. Make sure that you note down the place it is being saved.

![](http://i62.tinypic.com/2emdbhz.png)

Now open the crossfire mod folder (or any other mod for which you are making the map) in another window then open the maps folder and create a new folder. Name it tutorialmap and open it. Your map file is basically an archive containing two files: map.bin and map.yaml. You can open the files with any archiving software like winrar and extract the contents to the tutorialmap folder. 

![](http://i62.tinypic.com/2evq62o.png)

The map.bin contains the map resources while the map.yaml contains the definition of these resources. Now create a text file and rename it as "tutorial.lua". This will be our code file and will contain all the scripts required to make the map work.

![](http://i60.tinypic.com/14m6hpy.png)

## map.yaml

Now open map.yaml in any text editor (I personally prefer notepad++) and make the following changes:

```
Selectable: False

MapFormat: 6

RequiresMod: crossfire

Title: Tutorialmap

Description: This map was created as a tutorial for map making. See the OpenRA Wiki for tutorial.

Author: Umair Azfar Khan

Tileset: TEMPERAT

MapSize: 48,48

Bounds: 16,16,16,16

UseAsShellmap: False

Type: Campaign
```

The important points to note are, Selectable: False, which means that it cannot be selected in multiplayer games and UseAsShellmap: False, which means that it will not be loaded when the mod starts. Setting Type: Campaign, means that it will only be shown among the list of singleplayer maps. The rest of the changes are self explanatory. You can change them as you see fit. Now to add some Options:

```
Options:
	Crates: False
	Fog: True
	Shroud: True
	AllyBuildRadius: False
	FragileAlliances: False
	StartingCash: 5000
	ConfigurableStartingUnits: False
```

These details are also self explanatory so we move on. Just change the players as this:

```
Players:
	PlayerReference@INDIA:
		Name: INDIA
		Race: soviet
		ColorRamp: 135,255,100
		Enemies: PAKISTAN
	PlayerReference@Neutral:
		Name: Neutral
		OwnsWorld: True
		NonCombatant: True
		Race: allies
	PlayerReference@PAKISTAN:
		Name: PAKISTAN
		Playable: True
		AllowBots: False
		Required: True
		LockRace: True
		Race: allies
		LockColor: True
		ColorRamp: 100,255,100
		LockSpawn: True
		LockTeam: True
		Enemies: INDIA
```

We just defined the neutral player and Pakistan and India as the two factions. If you open any RA mod single player map, you will see that I have replaced soviet with INDIA and allies with Pakistan. You can change them back to soviet and allies if you wish for the RA mod.

### Actors

My actors are defined like this:

```
Actors:
	Actor0: fact
		Location: 22,23
		Owner: Neutral
	Actor1: waypoint
		Location: 23,16
		Owner: Neutral
	Actor2: waypoint
		Location: 23,20
		Owner: Neutral
	Actor3: waypoint
		Location: 23,28
		Owner: Neutral
	Actor4: waypoint
		Location: 23,31
		Owner: Neutral
```

I now rename them for my convenience so that I have their names like this:

```
Actors:
	Outpost: fact
		Location: 22,23
		Owner: PAKISTAN
	IndiaEntry: waypoint
		Location: 23,16
		Owner: Neutral
	IndiaRally: waypoint
		Location: 23,20
		Owner: Neutral
	PakRally: waypoint
		Location: 23,28
		Owner: Neutral
	PakEntry: waypoint
		Location: 23,31
		Owner: Neutral
```

Outpost specifies that this is the base that we have set up. See that its Owner has been changed to Pakistan. Since the user will be playing as Pakistan in this map, so he will have direct control of this Actor. India Entry tells from where the Indian forces will enter the map or spawn on the map and IndiaRally is the point to which they will run and stand. Same goes for PakEntry and PakRally. The Location attribute signifies the x and y location. 

If you remember, we had placed the waypoints at the same location horizontally, but vertically they were at different y values. The higher the y value, the lower we will be on the map. So here the Indian forces will enter from top, while Pakistani forces will enter from bottom. This ends what we need to do in map.yaml. Similarly, you can add more actors and waypoints, something you will learn as you make the map.

## tutorial.lua

You can open this file in any text editor of your choosing and start coding.

### Defining forces

