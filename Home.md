Welcome to the Bellow wiki!

Some notes on [[Fleet Movement]]

Current development direction:
Currently exploration is working.  The most direct path to something that is playable in the broadest sense is:
1. Add the ability to establish a colony.
1. Add troop / colonist transports.
1. Add population growth (should be working already, but not 100% sure)

This would at least let the player explore and colonize a galaxy.

Near-term tasks:
* Pull the lua-specific code out of the Game class.
* Add player event queue and corresponding Lua APIs.
* Add colonization command to player and Lua API.
* Add "Transport" fleet type.
* Add "Send Colonists" command to player and Lua API.

Medium-term tasks (Improved Galaxy Exploration):
* Add local fleet tracking / merging to Star Systems
* Add fleet construction
* Add ship designs (initially fixed to scout and colony)
* Add GUI

Longer-term tasks (Enemy Galaxy Exploration):
* Add explore / expand AI
* Add ground combat