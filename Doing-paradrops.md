> This tutorial builds up on the previous one as it uses the same map and values

## What to drop and where to drop

First of all we assign the units that we will be dropping.

`ParadropUnitTypes = { "e1", "e1", "e1", "e3", "e3"}`

Then we tell where to drop the units.

`ParadropWaypoints = { PakRally, IndiaRally}`

### Defining the paradrop function

Now we define the function for para-dropping the units:
```
ParadropIndianUnits = function()
	local lz = Utils.Random(ParadropWaypoints).Location
	local start = Utils.CenterOfCell(Map.RandomEdgeCell()) + WVec.New(0, 0, Actor.CruiseAltitude("badr"))
	local transport = Actor.Create("badr", true, { CenterPosition = start, Owner = india, Facing = (Utils.CenterOfCell(lz) - start).Facing })

	Utils.Do(ParadropUnitTypes, function(type)
		local a = Actor.Create(type, false, { Owner = india })
		BindActorTriggers(a)
		transport.LoadPassenger(a)
	end)

	transport.Paradrop(lz)
	Trigger.AfterDelay(Utils.Seconds(15), ParadropIndianUnits)
end
```

The first line tells the game to randomly pick one of the paradrop waypoints.

The second line tells the game that the transport can start from any random edge of the map.

We then create the "badr" bomber and use the values defined in the lines above to indicate from where it should start, who the owner is and in what direction it should face.

We then define a loop which tells the game what units to load on the bomber; using the _ParadropUnitTypes_ array of values that we defined above.

Then we tell the bomber to paradrop on the lz and finally on the last line, we call the function again, which means that after 15 seconds, another bomber will come to do the paradrop.

### Calling in the world

Finally, go to the WorldLoaded function and add this line in the end

`ParadropIndianUnits()`

And that is that. Not too hard was it?

- created by Umair Azfar Khan