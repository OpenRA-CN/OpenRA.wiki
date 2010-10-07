The system is a mix of  YAML definitions and (slightly modified) YJASL (Yet Just Another Scripting Language) scripts.

# Scripting

## Core namespaces / functions / methods / globals

### Engine
#### void debug(message)
Prints 'message' to the debug log.

#### Player player
Stores a reference to the bot's Player object.
 
#### Actor actor
Stores a reference to the bot's PlayerActor object.

### Player 

The Actor namespace contains Player related functions

#### getName(player)
#### getRace(player)
#### getEnemies(player)
#### getIndex(player)
#### countActorsOwned(player, actorInfoName)

### Actor 

The Actor namespace contains Actor related functions

#### string getName(actor)
#### string getBuildQueue(actor)
#### bool Move(actor, x, y)
Moves the specified (try) to location x, y.
* » Return 1 on success, otherwise 0

### Brain 

The Brain namespace contains Brain (Actor-specific AI)  related functions

#### Actor getActor(brain)
#### void Clear(actor)
Clears the assigned Brain for the specified actor
#### ScriptedBrain Assign(actor, brain_id)
Assigns the given brain_id to the spcified actor. Make sure that the "Brains" namespace has the required mapped functions that you need.
* » Returns the created ScriptedBrain object


