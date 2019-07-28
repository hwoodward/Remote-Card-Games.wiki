### This design doc is not yet finalized or complete, as specific features get fleshed out they should be documented here.
### If an implemented feature is not documented here please let us know by opening an issue

## Overview
**A note on terminology:** A **Client** is the client side program that is used by a single person to play the game, it has functions and does specific programmatic things. A **Player** is a person playing the game using a client, they take game and real world input actions like clicking a button or choosing a discard.

The way this works at its most basic level:
* A server is started up for a specific game
* Players start clients, telling them the server to connect to.
* The server tracks shared state, such as the draw and discard piles, and whose turn it is.
* When players take actions the client verifies they are legal and then either:
    * tells the server what card(s) were played
    * asks for the new cards it needs.
* The server either:
    * gives the client the cards the player needs
    * rebroadcasts the cards the player played to all clients for display.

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

#### Events that happen in a turn
_Note: We are designing first for Hand and Foot, which is a draw/meld game, with the hope to extend towards rummy games like Liverpool. Other game styles, which do not fit the outline below are too far out to plan for right now._

1. draw or pick up the pile
    1. client confirms action is legal
        1. if it is not they error and the player picks another option (as with all 'client confirms' cases in this outline)
    2. client sends action to the server
    3. server responds with relevant cards
        1. if the player was required to perform a meld to do that action (such as when picking up the pile) the client immediately performs the action in the way the player submitted when proving the action was legal and sends the visible card update to the server
2. player makes valid meld(s) (optional)
    1. client enforces validity of meld (player has cards, cards meet grouping requirements, meld meets any points requirements)
    2. client reports updated set of played cards to the server (after each meld action by the player whole updated set is reported)
    3. server broadcasts updated set of visible cards to all players
3. player discards
    1. client confirms discard is legal
    2. client reports discard action to server
    3. server broadcasts updated discard pile to all players
4. turn transition
    1. client automatically becomes inactive after discarding
    2. server prompts client of next player to become active

### Setup for a round
1. Server notifies clients which round this is
    1. Clients save this state for rules checking
1. Server constructs and shuffles appropriate deck
1. Server deals cards to players from deck
    1. For Hand and Foot Server deals twice and clients prompt players to select a hand.
1. Server tells first client to start its turn.
    * First player is based on round number so it rotates as if dealer was rotating

### End of a round
1. A client notifies the server a player has ended the round
1. Server broadcasts round end
1. All clients report scores for the round
1. Server broadcasts scores for round and overall total scores
1. Server increments round counter and checks for game over.
    1. If game is over broadcasts that
    1. If game is not over waits to be prompted to start next round

### Persisting between rounds so games can be resumed
Late stage feature - not a priority right now at all

Things we will need to persist:
* Game identifier so that the right game can be selected to restart
* Player identifiers so that people can get in the correct order on restarting
* Turn order
* Round number
* Scores

### Common code that isn't inherently part of the client or server
Cards:
* holder object which is passed around to represent cards (specific enough to translate to an image)

RuleSet:
* this specifies all the information that might be different between games (like liverpool or hand and foot)
* has an identifier and summary that the server uses to allow game selection on launch and sends to the clients
* has information on number of rounds, deck composition for each round, and what to deal to players for the server to do setup
* contains helpers that allow the client to rule check what actions are options at all in a turn (types of draws, how many times you can play, etc)
* contains helpers that allow a client to check that actions are being taken with legal options (meld legality, picking up the pile, etc.)

### Server Owned Information
A quick list of the what the server tracks is below, for how the server does this see the [Server Design](Server_Design)

The Draw and Discard Piles:
* Both are set up at the start of the game. The server tracks the full contents of both and provides cards off the top of each pile in appropriate numbers when a client draws or picks up the pile. On each player discard the client reports the new card for the discard pile and the server sends out updated information on the pile to all clients (size and top card).    
    * If we implement liverpool we will have to track if a discard pile's top card is 'buyable', a consideration for later.

Clients/Players and Turn order:
* As clients connect they are added to a list of players and when the game is started they take their turns in the order of that list. To reshuffle the order they can disconnect and reconnect at the end of the list.

Current set of visible cards:
* Each client reports all the visible cards of a player to the server whenever a player plays new cards. When this happens server broadcasts the all the visible cards of every player set to all clients so they can update their UI.

### Client Owned Information
This is just an enumeration of what the client tracks and checks. To see how the client keeps this state and handles the user interface and network communication see the [Client Design](Client_Design).

Player name:
* On connection a client prompts the user for a display name instead of using numbers or ip addresses. These are not required to be unique, but are more useful if they are.

Current hand:
* The client tracks the contents of a player's hand (and any other secret information in the game) and doesn't report it to the server. This information is used for rules checks on things like going out, scoring, and the legality of certain actions.

Current visible cards for display:
* The client tracks its own played cards and reports them to the server in whole (instead of trying to report deltas). Considered not keeping the full set of played cards as state and just passing to UI but for some games that we want to implement later (liverpool) that information is part of rules checking.

### Rule enforecment:
* The client uses the ruleset (from the common code) to check all player actions before sending them to the server. This includes checking that melds consist of a legal set of cards and meet any points requirements for initial melds as well as only performing one draw action, discarding the correct number of cards, and only playing cards that are actually in your hand. The UI should prevent things like playing cards not in your hand, but the client checks anyway.
