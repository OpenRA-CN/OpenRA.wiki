The map scripting feature of OpenRA allows you to create custom shellmaps, minigames, single player/co-op missions and more.

The [Lua scripting language](http://lua.org/) is used in OpenRA for scripting maps. There is no need to download Lua from the website; a custom build of Lua is included with recent versions of the game.

Setting up Lua for your map
---------------------------

This guide assumes you have knowledge of creating and editing OpenRA maps (See [[Mapping]]).

Lua script code is to be contained in one or more `.lua` files within the map archive, next to `map.yaml` and `map.bin`.

To actually have this Lua code executed, you must add a trait to the World actor in `map.yaml` like so:
```
World:
	LuaScriptInterface:
		LuaScripts: <filename>, ...
```
`LuaScripts` is a list of Lua script filenames. The specified files will be loaded from the map archive when the map is loaded. All scripts for a particular map must be within the map's archive.