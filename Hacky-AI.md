This is an experiment in getting reasonable play out of the absolute minimum amount of machinery. That makes it almost exactly opposite to the [[Gecko AI]] project, which is a comprehensive scriptable AI. HackyAI shares a lot of ideas with the original RA bots. Everyone is welcome to contribute hacks to improve it, of course.

Basic behavior:

* Manage the building and defense queues, according to a list of buildings and their desired base proportions. Buildings are checked from the top of the list, and the first one for which the quota is not filled, is built.

* Produce random units from a list: e1,e2,e3,1tnk,2tnk,3tnk. When there are >= 8 units hanging around the base, pick a human player and throw the units at them. This will be improved somewhat when the core supports attack-move.

* Build power plants whenever the excess power is < 20% or < 50.

Suggested improvements:

* Try to protect ore trucks

* Have designer-defined squads of units, and pick a random squad to build, rather than building random individual units.

* Keep track of aggro vs each human player, and attack the one we hate the most.

* Place base defenses around the outside of the base, rather than in a cluster just above and to the left of the FACT.

* Go for targets of opportunity, like undefended enemy harvesters.

* Keep a force in reserve

* Build walls

* Don't abandon attack forces after ordering them to [attack-]move to an enemy base -- regroup them and attack again.