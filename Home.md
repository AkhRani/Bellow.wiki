Welcome to the Bellow wiki!

* Some notes on [[Fleet Movement]]
* Some notes on [[Exploration]]
* Some notes on [[Lua]]

Current development direction:
Currently exploration is working.  The most direct path to something that is playable in the broadest sense is:

1. Add the ability to establish a colony.
1. Add troop / colonist transports.
1. Add population growth (should be working already, but not 100% sure)

This would at least let the player explore and colonize a galaxy.

Near-term tasks:
* Add fleet construction hooks (to test colonization)
* Add colonization command to player and Lua API.
* Add "Transport" fleet type.
* Add "Send Colonists" command to player and Lua API.

Medium-term tasks (Improved Galaxy Exploration):
* Add local fleet tracking / merging to Star Systems
* Add fleet construction
* Add ship designs (initially fixed to scout and colony)
* Add GUI

Longer-term tasks (Enemy Galaxy Exploration):
* Scan [enemy] systems orbited by fleets, add "Last Scanned" turn number.
* Add explore / expand AI
* Add ground combat