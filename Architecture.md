### This design doc is not yet finalized or complete, as specific features get fleshed out they should be documented here.
### If an implemented feature is not documented here please let us know by opening an issue


## Overview

Note: someone should probably split this up into a few more pages.

#### Communications API documentation
* Server to Player
* Player to Server

### What the Server tracks

#### The Draw Pile - 'deck'
* Server sets one up at the start of the game
1. Takes in some configuration about how many decks to get what cards
2. Generates a randomly shuffled Stack data structure of cards
3. Pops off cards for draws

#### The Discard pile
* Server sets one up at the start of the game
1. Tracked as a Stack data structure of 'cards'
2. Cards pushed on when discarded
3. When pile is picked up cards are popped off


### What the player tracks

### Events that happen in a turn