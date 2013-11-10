This site will tell you how to add the Nod airstrip behavior to production buildings, and how to specify the transport unit.. 

**Requires**: Nothing 

**Conflicts with**: Production:

```
        ProductionAirdrop:
                Produces: Infantry       # What kind of unit gets produced
                ActorType: c17           # What transport will deliver the unit. Must be an airplane.

```

**Warning:** 	If no ActorType is defined, the c17 unit will be used. If no c17 unit is defined, the game will crash. 
The producing building needs an Active sequence.
The notification Reinforce must exist.

[Back](https://github.com/OpenRA/OpenRA/wiki/Trait-Documentation)