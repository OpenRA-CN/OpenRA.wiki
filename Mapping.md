# Mapping

# Introduction

# Getting started

# Advanced

## File format
Maps are created in a '.oramap' extension, these files basically work as a '.zip' archive. You can open these files with a archive program such as WinZip, WinRAR, and more. Each map contains a 'map.yaml' and 'map.bin'. The 'map.yaml' which contains basic information about the map. You can open the .yaml file with just a normal text editor as it only contains text. You can change the data in this file to your own liking.

* Standard information
   * Selectable 
      `info: if the map is selectable in the map menu in-game. type: boolean`
   * MapFormat
      `info: unknown. type: integer`
   * Title 
      `info: title of the map. type: string`
   * PlayerCount
      `info: number of players. type: integer`
   * Tileset 
      `info: which tileset the map use. type: enum (TEMPERAT, INTERIOR, SNOW) `
   * MapSize
      `info: size of the map. type: integer. format: int, int`
   * TopLeft 
      `info: where the map start. type: 2d-location`
   * BottomRight 
      `info: where the map end. type: 2d-location`
   * UserAsShellmap 
      `info: if you want the map to appear in the main menu background of the game. type: boolean`
   * Type
      `info: what type the map is. type: enum (Conquest, ...)`
* Players
   * PlayerReference
      * Name
         `info: name of the player (have nothing to do with in-game). type: string`
      * Palette
         `info: unknown.`
      * OwnsWorld
         `info: unknown. type: boolean`
      * NonCombatant
         `info: unknown. type: boolean`
      * Playable
         `info: if these player is playable or not. type: boolean`
      * DefaultStartingUnits
         `info: if this player will start with a MCV or not. type: boolean`
      * AllowBots
         `info: unknown. type: boolean`
      * LockRace
         `info: if the race is locked for this player. type: boolean`
      * Race
         `info: what race that is default selected. enum (allies, soviet)`
      * LockColor
         `info: if the color for this player is locked or not. type: boolean`
      * Color
         `info: default color for this player. type: integer. format: int,int,int,int. R,G,B,A`
      * Color2
         `info: default color for this player. type: integer. format: int,int,int,int. R,G,B,A`
      * ColorRamp
         `info: default color for this player. type: integer. format: int,int,int,int. R,G,B,A`
      * InitialCash
         `info: starting cash for this player. format: integer`
      * Allies
         `info: the allies the player have. type: string (list of player names)`
      * Enemies
         `info: the enemies the player have. type: string (list of player names)`
   * Actors
      * ActorID
         * Location
         * Owner
   * Waypoints
      * SpawnID [Location]
   * Smudges
   * Rules
   * Sequences
   * Weapons
   * Voices

# Tutorials

* Create your first map
* Change ownership of units and structures

...