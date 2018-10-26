### This design doc is not yet finalized or complete, as specific features get fleshed out they should be documented here.
### If an implemented feature is not documented here please let us know by opening an issue

## Overview
**A note on terminology:** A **Client** is the client side program that is used by a single person to play the game, it has functions and does specific programmatic things. A **Player** is a person playing the game using a client, they take game and real world input actions like clicking a button or choosing a discard.

#### Communications API documentation
* [Server to Client](Server_API)
* [Client to Server](Client_API)

### Server components
A quick list of the components is below, for full design see the [Server Design](Server_Design)

* The Draw Pile
Server sets one up at the start of the game and gives out cards when players draw

* The Discard pile
Server sets one up at the start of the game and adds cards when players discard, provides cards off the top when a player picks up the pile.

* Clients and Turn order
Keeps an array of clients and players take their turns in the order their clients appear in this array

*Current set of visible cards
All the cards melded by each player and the top card of the discard pile are all broadcast to each player so they know whats going on in the game.

### Client components

### Player name
* we want to use unique display names instead of ips to track players so we can see whose playing

#### Hand (and Foot)
client is responsible for tracking when to go from hand to foot and when a player is actually out (vs going "Zephod")

#### Player's Melded cards
client is in charge of enforcing the rules on all melds a player makes before reporting them to the server

#### Current visible cards for display
* provided by server, but need to keep in memory to display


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
#### Cards 
1. has a character and a suit
2. has a corresponding image for the client to display
    1. "Designer" will choose visual design -- font, face cards, back.
3. optionally:
    1. deck # (so we can give each deck a unique back)

Game and possibly number of users will define:
1. number of decks
1. include jokers?
1. point value of cards.
1. any other oddities? <br>
For example, in hand and foot:
    1. threes cannot meld, 
    1. twos and jokers are wild, 
In other games not all cards are even present (they don't use a full deck).
