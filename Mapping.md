---Big warning: new playtests removes your maps, make backup somewhere safe---

# Mapping

Table of contents <br>
1. Introduction <br>
2. Getting Started <br>
3. Advanced <br>
4. Examplers <br>
5. Other <br>
6. Ideas <br>
7. Questions <br>

# 1. Introduction

OpenRA comes with a easy understandable map editor. With this tool you can create or edit maps that already exist. Though there is a limit of what you can do in this program, we'll try to cover the most things in this document.

# 2. Getting started

You will find the editor inside the OpenRA folder. You can start the editor by launching the executable named 'OpenRA.Editor'. Note that you will need .NET framework installed to run the editor or the game. 

## Navigation

When you start up the editor you will find 3 major areas. The middle area is where the map is represented.

# 3. Advanced

## File format
Maps are created in a '.``oramap' extension, these files basically work as a '.zip' archive. You can open these files with an archive program such as WinZip, WinRAR, and more. Each map contains a 'map.yaml' and 'map.bin'. The 'map.yaml' which contains basic information about the map. You can open the '.yaml' file with just a normal text editor as it only contains text. You can change the data in this file to your own liking.

* Standard information
   * Selectable
      <br><code>info: if the map should be listed in-game. type: boolean</code>
   * MapFormat
      <br><code>info: unknown. type: integer</code>
   * Title 
      <br><code>info: title of the map. type: string</code>
   * PlayerCount
      <br><code>info: number of players. type: integer</code>
   * Tileset 
      <br><code>info: which tileset the map uses. type: enum (TEMPERAT, INTERIOR, SNOW) </code>
   * MapSize
      <br><code>info: size of the map. type: integer. format: int, int</code>
   * TopLeft 
      <br><code>info: where the map starts. type: 2d-location</code>
   * BottomRight 
      <br><code>info: where the map ends. type: 2d-location</code>
   * UseAsShellmap 
      <br><code>info: if you want the map to appear in the main menu background of the game. type: boolean</code>
   * Type
      <br><code>info: what type the map is. type: enum (Conquest, ...)</code>
   * RequiresMod
      <br><code>info: what mod the map is (optional). type: string</code>
* Players
   * PlayerReference
      * Name
         <br><code>info: name of the player (have nothing to do with in-game). type: string</code>
      * Palette
         <br><code>Name of a palette to use -- see system.yaml for world-defined palettes.</code>
      * OwnsWorld
         <br><code>Whether this player owns the world (trees, etc). This is used just for the Neutral player. type: boolean</code>
      * NonCombatant
         <br><code>Whether this player should be considered for victory conditions, player listing, etc. type: boolean</code>
      * Playable
         <br><code>info: if these player is playable or not. type: boolean</code>
      * DefaultStartingUnits
         <br><code>info: if this player will start with a MCV or not. type: boolean</code>
      * AllowBots
         <br><code>Whether this player can be played by a bot. type: boolean</code>
      * LockRace
         <br><code>info: if the race is locked for this player. type: boolean</code>
      * Race
         <br><code>info: what race that is default selected. enum (allies, soviet)</code>
      * LockColor
         <br><code>info: if the color for this player is locked or not. type: boolean</code>
      * Color, Color2 -- defunct, use an HSLR ColorRamp instead.
      * ColorRamp
         <br><code>info: default color for this player. type: integer. format: int,int,int,int. H,S,L,R</code>
      * InitialCash
         <br><code>info: starting cash for this player. format: integer</code>
      * Allies
         <br><code>info: the allies the player have. type: string (list of player names)</code>
      * Enemies
         <br><code>info: the enemies the player have. type: string (list of player names)</code>
   * Actors
      * ActorID
         * Location
         * Owner
   * Waypoints -- defunct. Use actors of type 'mpspawn'.
   * Smudges
   * Rules
   * Sequences
   * Weapons
   * Voices

More can be found on https://github.com/OpenRA/OpenRA/blob/master/mods/ra/rules/

# Tutorials

## Create your first map

-Open Openraeditor, file new, Size 64 -64 , 16, 16 , 48, 48
![Start up](http://www.etterskudd.net/openra/start1.png)
(hold middle button(wheel) to scroll around and zoom in and out
Put starting positions and some or, enter map and properties and fill out
![Start up2](http://www.etterskudd.net/openra/start2.png)
Save map
![Start up3](http://www.etterskudd.net/openra/start3.png)
The map are a little hard to find, in vista its in C:\Users\*username*\AppData\Local\VirtualStore\Program Files\OpenRA\mods\ra\maps. In Mac you have to Right click the openra icon -> Show package contents -> go Resources/mods/ra etc, and put maps where you find the other maps..
The file is zipped as a .oramap file. (Use 7-zip if you need) Then unzip the file of your map there)
The .yaml file you unzipped can be open in wordpad or simmilar. 
It is in this map you can change more settings, have a look at it opened in wordpad:
![yaml file](http://www.etterskudd.net/openra/start41.png)
as you can see there is now player-settings. And that needs to be set, along with other options.
You should change map to Minigame, and also insert the settings for players


Under rules you decide how much they start with:
`
         Player:
		PlayerResources:
			InitialCash: 4000`
![yaml file](http://www.etterskudd.net/openra/start51.png)

Then save and extract the files into a zip with extension= .oramap

![yaml file](http://www.etterskudd.net/openra/start61.png)

![yaml file](http://www.etterskudd.net/openra/start71.png)

Copy it to the place you found it, and find it in openra when you press create game. Other players without the map cannot join, so you need to send it to them. (The oramap file)

This map can be downloaded [here](http://www.etterskudd.net/openra/tutorial%20map.oramap)



## Change ownership of units and structures

It's more fun if you start with som building. It's even possible to have neutral or civilian buildings

![picture](http://www.etterskudd.net/openra/buildmap.png)

The coordinates can you calculate, or look in editor in the corner
![picture](http://www.etterskudd.net/openra/map.png)


I also change the starting money to get less money in the start, to stop a rush in the start

![picture](http://www.etterskudd.net/openra/buildyaml.png)

This map can be downloaded [here](http://www.etterskudd.net/openra/buildings.oramap)

More advanced version of this game, with custom buildings, different sound, HackAI (change in AI production), natives can be found here as [file](http://www.etterskudd.net/openra/tutorial%20plus1.oramap), and here the [source](http://pastebin.com/WqwzQVTU)





* Create a simple script (need to be done)



# Examples
## Setting units and building
	WEAP:
		Building:
			Power: 0  -> means how much power it uses
		Health:
			HP: 3000  ->makes it harder to destroy
		Valued: 
			Cost: 8000 
	AFLD:
		Health:
			HP: 1000
		RevealsShroud:
			Range: 99999    -> This setting for the building/unit to reveal all map


##setting players
###2player

Type: Minigame

	Players:
		PlayerReference@Neutral:
			Name: Neutral
			OwnsWorld: True
			NonCombatant: True
			Race: allies
		PlayerReference@Creeps:
			Name: Creeps
			NonCombatant: True
			Race: allies
			Enemies: Multi0,Multi1
		PlayerReference@Multi0:
			Name: Multi0
			Playable: True
			DefaultStartingUnits: True
			Race: Random
			Enemies: Creeps
		PlayerReference@Multi1:
			Name: Multi1
			Playable: True
			DefaultStartingUnits: True
			Race: Random
			Enemies: Creeps


### 3 players

     Players:
	PlayerReference@Neutral:
		Name: Neutral
		Palette: neutral
		OwnsWorld: True
		NonCombatant: True
		Race: allies
	PlayerReference@Multi0:
		Name: Multi0
		Playable: True
		DefaultStartingUnits: True
		Race: Random
		Enemies: Creeps
	PlayerReference@Multi1:
		Name: Multi1
		Playable: True
		DefaultStartingUnits: True
		Race: Random
		Enemies: Creeps
	PlayerReference@Multi2:
		Name: Multi2
		Playable: True
		DefaultStartingUnits: True
		Race: Random
		Enemies: Creeps
	PlayerReference@Creeps:
		Name: Creeps
		NonCombatant: True
		Race: Random
		Enemies: Multi0,Multi1,Multi2

The creeps can get units and you can fight with it
Give units like this:

	Actor31: e1
		Location: 57,56
		Owner: Creeps

## Oil setting

The Green Field settings from Hamb and DraLUSAD, all past [here](http://pastebin.com/MU4tmrkY):<br>
First of remove the buildings not wanted:<br>

     Rules:
	PROC:
		Buildable:
			-Owner:
	SILO:
		Buildable:
			-Owner:
	HARV:
		Buildable:
			-Owner:
	WEAP:
		Buildable:
			Prerequisites: Faction Center

-Means you need to have faction center to build<br>

	DOME:
		Buildable:
         OILB:
		Buildable:
			Queue: Building
			BuildPaletteOrder: 10
			Owner: allies,soviet
			Prerequisites: anypower
			HotKey: e
		Valued:
			Cost: 1400
		Tooltip:
			Name: Oil Derrick
			Description: Supplies a steady income
			Icon: miss
		Building:
			Power: -30
		Sellable:
		RepairableBuilding:
		GivesBuildableArea:
		RevealsShroud:
			Range: 6
		IronCurtainable:
		CashTrickler:
			Period: 50
			Amount: 30
		ProvidesCustomPrerequisite:
			Prerequisite: Faction Center

But to balance you should also make so the AI builds them, and how much they should fokus on building them.<br>
This settings works, and they get really big so they also could get the "crowded no route to xx,xx" debug.

Update from DraLUSA: The powr should give 50 instead of 30 in this level, to let AI's fokus more on building.

      "its Two Derricks to 1 small power station, so -50"
        1 small PP is +100 so its Two derricks -50, OR, 1 large APP is +200 will support 4 oil derricks which is -50


Settings fokusbuild:

	Player:
		PlayerResources:
			InitialCash: 5000
		HackyAI@EasyAI:
			Name: Easy AI
			BuildingFractions:
				oilb: 35%
		HackyAI@NormalAI:
			Name: Normal AI
			BuildingFractions:
				oilb: 35%
		HackyAI@HardAI:
			Name: Hard AI
			BuildingFractions:
				oilb: 35%


## FCOM with super view
The strange soviet building, and also with view that covers the whole map
	
            FCOM:
		Buildable:
			Queue: Building
			BuildPaletteOrder: 10
			Owner: soviet
			Prerequisites: anypower
			Hotkey: e
		Valued:
			Cost: 1500
		Tooltip:
			Name: Super Research Center
			Description: Soviet Research Center
			Icon: fcom
		Building:
			Power: -50
		Sellable:
		RepairableBuilding:
		GivesBuildableArea:
		RevealsShroud:
			Range: 99999
		ProvidesCustomPrerequisite:
			Prerequisite: Faction Center

The icons/names can you find in the editor by holding the mouse over the actors you can set out

## Building that gives you power
When ore stores in the refinery there, the radiation can give you some power<br>

	PROC:
		Building:
			Power: 50

put -50 if it uses 50 power.


## Harder players settings

		HackyAI@HardAI:
			BuildingFractions:
				proc: 10%
				ftur: 50%
				powr: 20%
				fcom: 10%
			Squadsize: 5
			InitialCash: 3000

Note: The initialCash is said to not work, test it yourself


## Winners loose, and loosers win

		ConquestVictoryConditions:
			WinNotification: misnlst1.aud
			LoseNotification: misnwon1.aud

Under rules/players

## Remove crate drops from the map

`World:
    -CrateDrop:`

## Increase value of gems and ore

`World:
    ResourceType@ore:
        ValuePerUnit: 50
    ResourceType@gem:
        ValuePerUnit: 200
        Name: Crystals`

## Turn off EvaAlerts  (what is EvaAlerts?)

`World:
    -EvaAlerts:`

## Increase build speed of vehicles

`World:
    Player:
        ClassicProductionQueue@Vehicle:
	    BuildSpeed: .1`


## Custom sounds
Get from example http://www.freesound.org/people/acclivity/sounds/27593/, open in audacity, convert with wave2aud, 
insert like this:

`Rules:
	E1:
		Selectable:
			Voice: VolkovVoice
	MCV:
		Transforms:
			TransformSounds:27593WISHFREESOUNDORG.aud,build5.aud
	Player:
		ConquestVictoryConditions:
			WinNotification:26343MERRYFREESOUNDORG.aud
			LoseNotification:132414XNEWWISHFREESOUNDORG.aud

Voices:
	VolkovVoice:
		Voices:
			Select: 110642HOHOFREESOUNDORG,80208XMASPLACEMENTFREESOUNDORG,136777TANYABEGINNINGFREESOUNDORG
			Move: 3069TANYABEGINNINGFREESOUNDORG,110696MERRYHAHAFREESOUNDORG,63271RINGFASTFREESOUNDORG,132414SANTAHEREFREESOUNDORG
			Die: tandeth1,63271RINGFASTFREESOUNDORG,127552RINGFREESOUNDORG,`

Remember to include the files

## Make snow maps work in 1209 (not testet)

`Sequences:
	t11:
		idle:
			Start: 0
		burn:
			Start: 1
			Length: 9`

At least it works in your sequences.yaml line 1052 for all your snow maps


## Make custom units

`Rules:
	E1:
		Selectable:
			Voice: VolkovVoice
		Tooltip:
			Name: Volkov
			Description: Cybernetic Soldier (misses Chitkoi)
			Icon: e8icon
		Health:
			HP: 2000
		Mobile:
			Speed: 8
		RevealsShroud:
			Range: 6
		AttackFrontal:
			PrimaryWeapon: Pistol

Sequences:

Weapons:

Voices:
	VolkovVoice:
		Voices:
			Select: iromsec,iromsee
			Move: iromata,iromatb,iromatc,iromatd,iromate,irommoc,irommod,irommoe`

Setting from twarpie, remember to add the sound files, and you also NEED DIE sounds, and the icon for the player
http://www.sleipnirstuff.com/forum/viewtopic.php?f=83&t=15239

## Tower game with a lot of settings

http://pastebin.com/SL2Vg6P9



##
 <wuschel> How does armor work? Is each armor type weak against a specific type of weapon, or
 <wuschel> is heavy armor the uber armor in the game?
 <chrisf> wuschel: look in weapons.yaml
 <chrisf> (mods/ra/weapons.yaml)
 <wuschel> thanks.
 <chrisf> each warhead block can define multipliers against specific armor types
 <chrisf> if not specified, you get 100%
 <chrisf> the armor types themselves are just arbitrary tags
 <chrisf> you can do `Armor:Type:ChickenSuit` in your unit definition, and then do `Warhead:Versus:ChickenSuit:50%`      in some weapon, etc.
 <wuschel> I see.

## Wishlist

*Feature #1323 (New): wishlist,  negative prerequisites | http://bugs.open-ra.org/issues/1323
*Feature #1324 (New): wish:  BuildingLimits: etc: proc: 8 | http://bugs.open-ra.org/issues/1324


# Other
* Waypoint is just a way to help the scripters find a spot
* Coordinates is first horizontal then vertical from upper left corner
* More hints can be found in the [system.yaml file](https://github.com/OpenRA/OpenRA/blob/master/mods/ra/rules/system.yaml)


# Ideas and brainstorming
* Map with one defending and one attacking with different income
* Map with only air
* Commandoes mission, only tanyas
* offshore oildrilling, first come first serve
* Gulf: Map with many forces and many oil wells
* Driving mission, drive against your opponents
* Map with custom audio and music when you reach different positions
* A strong poor country attacks a small oil country
* Finland : withstand the big attack from a big country with your great defence
* Trenches. Fight in trenches with only soldiers for a loooong time
* Medivac: Find and heal one all you units
* Black hawk down. Go and rescue your guys, they cannot be killed, but must be rescued sooon
* Artillery. Only fight with long range artillery and scouts
* Noob's game. make som the Noobs have the possibility to take out the top players in this
* Blitz: One country have faster units
* No radar mission
* All vs 1: one with base, 20 players with only some troops each.
* Capture the flag
* Turn based movement : 30 seconds for each player
* Drone war -One country have the map, but no ground troops
* Libya : Support one AI with airsupport in their attack of their leader
* Chrone war: One player have to chrone units around the map to attack or survive
* Arocknofobia: Many spiders/bots attack you base
* Chicken map: chickens attack all players all the time
* Rebel uprising: Be a civilian and get more and more units to rebel with
* Grenades up: only grenades
* Find willy: and kill him, but not all the other civilians
* Hard: destroy a village Un tries to protect
* Food delivery: Deliver help and food to civilians fast
* Sandworm: beware of the sandworm: and kill it 
* Bermuda: Sea battle with sea monsters
* Awacs: use air support to reveal the map with you awac
* Rescue the AI, from the opponents
* Siberia: Units coop with cold weather and forces dies in the weather as well
* 2 ppl on one team. Micromanagement it the best
* Wall street: First to get 10 000 by crates and steal from the civilians
* Toy's are us: Map that looks like a garden, floor etc.
* Sandstorm: No air and short sight
* Assasin: Sniper/Tanya can hide/discuse
* Rebels and Nato: One player only air, another only pickup-trucks with rockets
* Dallas: Oil wells
* War of the world: What is that? Aliens? With the oooooooooouuu sound from the movie
* King of the hill. A map where you have to try to be on the top in the middle
* London: Build coalmines and get smog, short view
* UN: protect the civilians inside your fence against rebels and spys within
* Crate plane: Spectators deliver crates to the weakest player
* Chronosphere the enemy out and kill them
* Big Bertha: Fight against one player with a big cannon and recon units
* Choose money and defence, or units and attack
* Minefield: Disarm all the mines
* Battleship: Lock positions of cruisers and let them fire in round in chosen spots
* Oil spill: Attack big oilships (cruisers) with small boats
* Chemical: Chemical warfare
* Rewneable: Destroy the oilrigs before nukes destroy the world at random
* 1800; Cannons and men who do not lay down, 15 players
* The escape: Escape from bears (dogs)
* Sim city war: Make houses and defence your civilian town
* Red vs blue: Red tanyas vs blue tanyas. 20 players
* Halo: One driver, one shooter, destroy base
* Crate: Be a plane and deliver crates to players
* Package drop: crates drop and each have 1 man and a chopper, lets race...
* Mineify: 30 secons to mine your base before attack
* Sauron: Fight with one tesla troop each
* Prison break: one controls prison guards, the other players try to escape
* Red october: Fight with subs
* Inuits: Fight with your cilvilians among the igloos
* Hunt: Kill all the civilians dog before they kill you
* Syndicate: Recruite and controll the civilians with your tesla men
* Tora: Use drones to find and kill Osama (he is hiding)
* Flies: run over the map to kill pigs
* Carpet: Carpet bomb each others
* Escort: the president must survive.
* Grand theft: drive around in all the vehicles you want
* Drive by: Players only have flak trucks
* Support the support: Make sure the support trucks reaches you base
* Flag capture civillians villages as in Battlefield
* Scrapyard: You need crates(metal) to be able to build your base
* Minecraft: make tanks out of crates with different kind of color
* Harry Pothead: attack with one wizard, civilians will try to kill him
* One oil well each, more money, cannot be destroyed: attack each other
* Mururoia. The players who kills most enemies troops with nukes winns the game.
* Apocolypse: One man and his dog must survieve civilians that try to kill him
* Zombies: Enemies attack your troops, 50 men must survieve the whole attack
* Engineers take each others bases, with captured buildings must be sold/selt
* Air born: One engineer and one chopper each, find yourself a base
* Macgyver: One engineer can build whatever wherever he wants
* Chick Norris, One tanya each, kill as many dogs as possible in 4 minuttes
* Leningrad: one sniper and 30 troops each, 10player, 2 teams
* Palli: fence in many civilians, some arties are hidden within the units
* Russki : Troops are drunk, help them with medics and get them back to the barracks
* Hard general: Shoot all your own units that run back to base from the frontline. They spread bad moral
* Jiiiiihad - Attack with troops and cars with bombs
* Iran: Build and hide your nukes before the attack comes.
* N.K.: Attack with 800 men against a great defence
* Antz: 30 players, ants can fight or build together..
* VietCong: players attack with small boats on a river, another defends
* Open Sea: Build on water around small islands, create oilrigs and shipyards
* Chris(f)mas : Find santas plane and get a lot of crates once each fift minute
* North pole: Find and destroy the THING (zombies)
* AI-liens vs Predator: Hunt the AI, they run faster than you
* Grown up: Go to santas lab and destroy it, it's not real..
* crazy dogs, they last more bullets and run faster, a new breed has come. Russian scientists made it, the allies stole it
* Sonar dolphins help you take out the subs for the Queens visit...


# Questions
Feel free to ask us in [IRC](http://webchat.freenode.net/?channels=openra&uio=d4) and the forum
(People in IRC have been only but helpful)
Upload your maps to the [forum](http://www.sleipnirstuff.com/forum/viewforum.php?f=83) for feedback!


## Not working at the moment
* MCV and Harvester husks will make your map crash on load  [bug 1276](http://bugs.open-ra.org/issues/1276)
* Initial cash for each individual player
* Creeps do not build units (howto fix that?)
* How to set only build one of each building / units?
**Feature #1324 (New): wish:  BuildingLimits: etc: proc: 8 | http://bugs.open-ra.org/issues/1324
*Feature #1323 (New): wishlist,  negative prerequisites | http://bugs.open-ra.org/issues/1323

## If you are interested to be able to script for you maps
You want to check out https://github.com/Holloweye/Your-Freedom this mod gives you access to use LUA scripting language for your maps. (please make manual for this)