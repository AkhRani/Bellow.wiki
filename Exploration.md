Each player has its own view of the galaxy, based on which systems have been explored, and the current location of the player's fleets, colonies, and scanning capability.

* Unexplored.  Only the position of the system is known.
* Explored.  The position, name, and planet type are known.
* Scanned.  A snapshot of the factories and population, along with the turn
number are recorded each turn the system is scanned, either by an
orbiting fleet or planetary scanners.
* Owned.  Um, basically the same as scanned.

So each player needs 1 bit to indicate whether the system is explored, plus (for now) (turn, factories, population), with turn set to 0 for "never scanned".