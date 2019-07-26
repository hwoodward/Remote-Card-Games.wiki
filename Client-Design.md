## Client Design
The client design is diagramed below (this is also stored in the codebase). We have also elaborated on how these components interact and what they each do.

![Diagram available in the code base](https://github.com/hwoodward/Remote-Card-Games/blob/diagrams/diagrams/Client%20Diagram.png)

# WIP this page is not finished being updated, the notes below are still largely correct but are incomplete as of right now

### Player name
* we want to use unique display names instead of IPs to track players so we can see whose playing

### Active State
Need to track when a client is active so a player doesn't go out of turn.
* Do we need a more specific set of states - 'inactive, drawing, playing' to enforce drawing at the start of your turn?
* Future question/issue - How should state be encoded in the rules for games where you can do things out of turn, like buying in liverpool?

#### Hand (and Foot)
client is responsible for tracking what cards a player currently has, and knowing when to go from hand to foot and when a player is actually out (vs going "Zephod")

#### Current visible cards for display
* The server tracks all the visible cards - but the client has to keep the most recent set sent to them in memory to display
* a client also needs to send the server their melds
    * TODO: should a client keep the set of its own melded cards internally or should it just work off the servers set, sending 'deltas' when it makes a meld? (make an issue?)

#### Player's Melded cards
client is in charge of enforcing the rules on all melds a player makes before reporting them to the server

#### Draw options and Discard pile enforcement
* The client needs to determine when a player has the option to pick up the pile
    * how to save the possibly complex rules (see common objects for rules to start this discussion)
    * are there enough cards (see server for notes about how to know)
    * For hand and foot (& canasta) the client needs to check that a player can generate a valid meld using the top of the discard pile
        1 Need to let the player select the cards they would use and actually confirm validity (private or public display, how to store it so that we know what to pick back up if anything)
        1 Need to enforce actually playing the meld checked