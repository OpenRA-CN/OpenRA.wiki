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



[speciesunknown]
I would like to do some work on the AI. 

## My priorities:
### priority 1: Bug whereby AI freezes due to factory or barracks getting blocked

I would kill two birds with one stone by making the AI pick a rally point once the building has been build, and then again randomly. This will solve the traffic jam issue as well as solving the issue of units bunching up in the middle of a base.

### priority 2: upgrade the attack system

I would start out by refactoring the current attack initiation code into a transient agent. The main AI will simply instance one of these attack agents and then try to build the units required for it before giving it a pat on the back and sending it off. Then I would have an opportunity to upgrade this basic behaviour.
An attack agent could have objectives other than just "attack base". for example they could occupy an orefield until they have enough mass for a real attack.

***2.1 don't abandon attack forces

Once the agent has reached detected that its done, it can return attack forces to base, or join another attack if one is nearby, to serve as a defense force

***2.2 decide who to attack based on a heuristic such as "who is most annoying"

keep track of what stuff each player has done to the AI. a trivial heuristic would be the amount of money they have cost us

***2.2 targets of opportunity

If a target is spotted nearby which is easy to attack, an attack force can be sent.

***2.3 designer defined squads

The AI can choose which squad it wants from a nice list, to build based on tech level - i.e. dont choose a squad for which we cannot build the tech.

### priority 3. protecting harv
This can be done by sending an "attack" force if there are spare units, or withdrawing an attack if there are not. It is fun for human players to use an attack on an ore field as a diversion. The AI should go slightly insane if we are attacking their harvesters but not enough to prevent human players attacking the AI's economy. I would need a "harvester under attack" notification.

### priority 4. make the AI use aircraft.
an attack agent can be dedicated to aircraft attacks. It would go in a loop; harrass, rearm, wait for a new target. This could be how the AI deals with "targets of opportunity" such as harvesters with nothing nearby. 

### priority 5. make the AI use the waterways
as a first step to implementing this we can make the AI build a certain set of water units and spreading them out a bit; subs for soviet, destroyers for allies.
as a second step, we can create a dedicated attack agent for naval units.

### priority 6: more intelligent attacking
Once attacks are refactored into individual attack agents, we can make those agents somewhat more intelligent; for example, putting artillery behind tanks, medics behind infantry, or softening up base defences with artillery before sending in the tanks. The details of doing this will become more apparent as we approach this stage.you nee