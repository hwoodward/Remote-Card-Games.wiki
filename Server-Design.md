## Server design
This defines the objects a server uses to track its state and the methods the server uses to run a game.

### Gameplay (vs Setup) flag
Needs to swap between accepting new players and being in the midst of a game. Starting a game should trigger some setup actions such as building the draw pile and dealing, and then the turn cycle should begin.

During gameplay:
* Should refuse new Clients attempts to connect with an error message
* Should log and report errors when clients in the game disconnect (exact behavior may need to be handled by the rules)


#### The Draw Pile
* Set up at the start of the game
1. Takes in configuration information to establish number of decks
    1. what cards are in a deck (includes jokers? etc.)
2. Generates a randomly shuffled Stack data structure of cards
3. To Draw cards pops them off the Stack.
    1. number of cards  to draw based on the game rules

#### The Discard pile
* Set up at the start of the game
1. Tracked as a Stack data structure of 'cards'
    1. Rules determine if its initially empty
2. Cards pushed on when discarded
3. When pile is picked up cards are popped off
    1. Number popped off determined by rules
    1. TODO: How to make sure players don't pick up the pile when it isn't big enough? (make an issue)

#### Clients/Players and Turn order
* Clients kept in an array during the game, and that is used for turn order
* Clients are put into the list (showing chosen names) in order of arrival. They can freely disconnect and reconnect until game start to adjust the order somewhat.
  * To avoid starting when people are unhappy with the order we could try giving players a 'ready' checkbox in the UI that they can check and uncheck. Then the server could start the game when all players are ready instead of when someone gives a command-line input.
  * Possible issue with this start method is if one player is unhappy, and disconnects to re-order without someone else turning their 'ready' off the game will start without them.

#### Scores from previous rounds
Server needs to access it to broadcast the totals after each round, but maybe should be stored as part of the clients, and the server just gets it from each and then displays it temporarily?
This is a late stage design, not super urgent to flesh out.

#### Current Visible Cards
* This is sent to all clients so players can see what others have played
* Only the top card of the discard pile is sent

#### TODO: add more information
