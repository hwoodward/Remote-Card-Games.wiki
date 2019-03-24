### This design doc is not yet finalized or complete, as specific features get fleshed out they should be documented here.
### If an implemented feature is not documented here please let us know by opening an issue

## Overview
**A note on terminology:** A **Client** is the client side program that is used by a single person to play the game, it has functions and does specific programmatic things. A **Player** is a person playing the game using a client, they take game and real world input actions like clicking a button or choosing a discard.

#### Communications API documentation
All communications are being done via PodSixNet (TODO: add link to their readme).
* [Server to Client](Server-API-Specifications)
    * The server has a channel object representing each client
* [Client to Server](Client-API-Specifications)
    * The client has a singleton Connection representing the server

On both channels and connection objects data is passed in JSON format.
* To go to the other side `Send(data)` is called.
* Data arrives from the other side when `pump()` is called
* Data from the other side appears as calls to `Network(self, data)` method, with `Network_actionType(self, data)` overriding when the data has a key called 'action' with a value of "actionType".

### Server components
A quick list of the components is below, for full design see the [Server Design](Server_Design)

* The Draw Pile
Server sets one up at the start of the game and gives out cards when players draw

* The Discard pile
Server sets one up at the start of the game and adds cards when players discard, provides cards off the top when a player picks up the pile.

* Clients/Players and Turn order
Keeps an array of clients and players take their turns in the order their clients appear in this array

* Current set of visible cards
All the cards melded by each player and the top card of the discard pile are all broadcast to each player so they know whats going on in the game.

### Client components
* Player name
we want to use unique display names instead of ips to track players so we can see whose playing

* Current hand
client is responsible for tracking a player's private information (such as hand) and using it to determine things like when they have gone out.

* Current visible cards for display
provided by server, but needs to be kept in memory for display

* Player's Melds
client is in charge of enforcing the rules on all melds a player makes before reporting them to the server

### Events that happen in a turn
None of these actions are implemented and none of the communications are defined in the API
1. draw or pick up the pile (second requires verifying you can)
    1. client determines if they want to and can pick up the pile
    2. asks server for new cards appropriately
    3. if pile was picked up client must enforce the required meld actually being played
2. player makes a valid meld (optional)
    1. client enforces validity of meld
    2. client reports melds as they are made to the server, once reported melds are permanent
    3. server shares updated set of melds/visible cards to all players
3. player discards
    1. client reports card choice to the server
    2. server shares update to the visible discard to all players
4. next player's client becomes active
    1. client automatically becomes inactive after discarding
    2. server prompts client of next player to become active

### Setup for a round

### End of a round

### Persisting between rounds so games can be resumed
Late stage feature - not a priority right now at all

Things we will need to persist:
* Player names
* Turn order
* Next dealer
* Scores
* next round number

### Helper types used to pass data around
* Cards
holder object which is passed around to represent cards (specific enough to translate to an image)

* Rules
this specifies all the information that might be different between games and has lots of helper functions that take in a set of cards. Things like checking if a meld is valid and computing scores.