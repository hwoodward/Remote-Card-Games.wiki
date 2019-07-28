## Server design
The server design is diagramed below (this is also stored in the codebase). We have also elaborated on how these components interact.

![Diagram available in the code base](https://github.com/hwoodward/Remote-Card-Games/blob/diagrams/diagrams/Server%20Diagram.png)

When launched the server is meant to be used for one game, and relaunched for each play. After the server is started players connect. For each player the server keeps a playerChannel that stores information specific to that player, as reported by the clients. When a client reports an action the appropriate playerChannel method is called. These methods update the PlayerChannel's information as needed and call the appropriate action method in the GameServer. The GameServer extends the ServerState class, which is largely just a data holder, with a number of action methods that update it's state and fetch data which is then broadcast in send methods.

The server is launched on the remotely accessible machine all the players can reach by hostname. See [issue #11](https://github.com/hwoodward/Remote-Card-Games/issues/11) for how that will be done.

### Game Server specific components:

#### Gameplay vs Setup modes
The server starts in a setup mode, where it has been started. In that mode it allows players to connect and disconnect to get a good turn order. Gameplay starts when all players are connected and the turn order is agreed upon. See [Issue #20](https://github.com/hwoodward/Remote-Card-Games/issues/20) for how we know to make that transition.

During setup:
* Accepts new player connections and adds them to the turn order at the end
* Allows players to disconnect freely, updating the turn order

During gameplay:
* Refuses new Clients attempts to connect with an error message
* Should log and report errors when clients in the game disconnect (exact behavior may need to be handled by the rules)

#### Turn order
* Clients kept in a list during the game, and it's ordering is used as the turn order
* See setup behavior for how turn order/game start works

### Server State Components
#### The Ruleset
Currently we have not implemented a ruleset.
You can see the common code notes for more information on the class itself.
The server is told what ruleset is being used on startup (if there is more than one, initially we will probably only have 1 option).
It reports the ruleset to clients so they use the same one.

#### The Draw Pile
_Note: Currently the draw pile is set up on server start, but eventually it will be part of starting a round._
1. The contents of the draw pile are determined by the ruleset in use.
2. Generates a randomly shuffled Stack data structure of cards
_3. Dealing, not yet implemented, would happen immediately after shuffling as part of round start as well_
4. To Draw cards pops them off the Stack.
    1. number of cards to draw based on the ruleset as well

#### The Discard pile
_Note: Currently the discard pile is set up on server start, but eventually it will be handled as part of starting a round._
1. Tracked as a Stack data structure of 'cards'
    1. ruleset will determine if it is initially empty or not
2. Cards pushed on when discarded
3. When the pile is picked up cards are popped off
    1. Clients check the legality of a pick up based on the ruleset
    2. Number popped off determined by rules

We report the top card and size of the discard pile to the clients every time it changes as public information.

### Player Channel Components
Each player channel represents two things
* A communication pipe which implements the API.
    * This facet is largely handled by podsixnet and is described in the API pages.
* An object containing all the information associated with that specific player that the server needs to track.
    * The player information tracked is listed below

#### Name
This is the display name provided by the player on connection. It is used to identify the player in broadcast messages.

_Note: we don't enforce uniqueness on these names currently, there is an ordering guarantee to the broadcasts that puts same player first each time. See [issue #21](https://github.com/hwoodward/Remote-Card-Games/issues/21) _ 


#### Scores from previous rounds
The server will broadcast scores after each round and at game end.
This is far enough out that a full design isn't needed and its unimplemented but the plan is to handle scores like visible cards - clients report them and the server aggregates them from the playerChannel list.

#### Current Visible Cards
* This is sent to all clients so players can see what others have played
* It also includes all other public information about each player, such as hand size and if they are in their foot
