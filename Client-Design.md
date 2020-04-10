## Client Design
The client design is diagramed below (this is also stored in the codebase). We have also elaborated on how these components interact and what they each do.

![Diagram available in the code base](https://github.com/hwoodward/Remote-Card-Games/blob/master/diagrams/Client%20Diagram.png)

The client is launched by each individual player on a machine they will play the game on. If several players are sharing a machine they each launch a client instance. The script run is RunClient.py (in the future we may look into making a non-commandline way to run this with the appropriate arguments).

The client is mostly controlled by the Controller which contains the ClientState. The ClientState is responsible for tracking everything the client tracks, and performs all the rules checks, only allowing legal changes to its internal state. The controller contains the client state and all access to it goes through the controller. The controller also receives all messages from the server containing non-public information, such as draws, or requiring action, such as turn starts and round ends. 

The handView renders the interactive portion of the UI. It contains a reference to the controller which it uses to request the current state for display and to submit actions from the player. It is re-rendered as part of the game loop b/c it needs to refetch the state each time and cannot do so while an action may be being done by the controller.

The tableView is (currently) an independent component from the controller. It receives all messages from the server that contain public non-actionable information (such as visibleCards broadcasts) and displays that public information to the player via the non-interactive portion of the UI. Since it is incapable of altering the clientState it may re-render at will. 

_Note: for rummy games where all visible cards are able to be played on by a player who has melded the table view may need to be changed so that it can report those broadcasts to the clientState and the clientState can use them for rule checking. Similarly for trick taking games, the public information of what suit was lead needs to go to the client state for rule-checking._


### Client State
The client state contains a number of internal objects described below. It also has 3 categories of methods.
1. getters used to fetch information from the state to be passed on to the UI or server
2. update methods called by the controller when the server reports a change
3. action methods which handle the changes from a player initiated action. 
    1. Action methods first confirm the legality of the action using the ruleset and throw an error if they are not allowed. 
    2. If the rule check passes the method updates the state appropriately for the action and returns.

#### Player name
We use display names instead of IPs to identify players in the UI. The clientState remembers its own name so it can report it if needed, and for the UI to know it.

#### Hand (and Foot)
The client state is responsible for tracking what cards a player currently has, which it keeps in a list it updates as needed. When this list goes to zero as part of a play or discard action the client checks for any special events, such as going out or getting into their foot. When a player gets into their foot their foot becomes their hand and is tracked here. Feet (extra hands to play through) are received on initial deal and stored in a list in the client state.

#### Player's Melded cards
The client state keeps the full set of melded cards for that player (at least in hand and foot) so that it can perform rule checks for new melds.

Format for storing these is a dictionary. The keys represent the groups of played cards and the values are a list of cards (not a set to allow duplicate cards) that are played in that group.

#### Current top of the discard pile
The clientState includes information about the discard pile for rule-checking picking up the pile. This is the information in the discard broadcast in the clientAPI, and contains the top card and size of the pile.

### Controller
The controller has two basic types of methods:
1. clientAPI calls from the server
    * The appropriate clientState update method is called after any necessary parsing
2. PlayerActions are methods called by the handView (the interactive UI) on a player action
    1. First the controller checks basic turn phase and ignores illegal actions
    1. If allowed the controller calls any corresponding state actions to perform the action
    1. If the state updates without error (indicating it passed rules check) the controller updates the server

The controller tracks information that is relevant to what action the player is taking - listed below.

#### Turn Phase
The client only allows actions on the player's turn. Any actions taken outside a turn or during the wrong turn phase are disallowed. The turn phases correspond to the parts of a turn outlined in the architecture document - getting new cards, playing cards/discarding, and not your turn. The client automatically transitions phases based on prompts from the server and player actions.

The client has 4 phases it can be in:

_inactive:_ 
It is not the player's turn. No game action may be taken beyond preparing cards for play later.

_draw:_ 
The first phase of the player's turn. They can only take actions to acquire cards such as drawing.

_play:_ 
The player may play cards as many times as desired. The client verifies each play's legality. They cannot draw again and may end their turn by discarding when done.

_forcedAction:_ 
This is a special turn phase used to pause the player's actions while waiting for information from the server. We use it when the player has an action that can't be finished without server information, such as pick up the pile (which requires that we get the new cards from the server before we can make the required play using the top card). This stops the player from doing anything until the server information is returned, when the second part of the action is automatically completed.

#### Prepared Cards
This is a dictionary with the same format as played cards which stores the cards a player wants to play. This is passed to the client on play for rules checking and if legal the cards in prepared cards are moved from the hand to the played cards. The controller tracks these because they are transient and can be cleared easily.

Prepared cards are prepared for play in a specific group and stored in a dictionary just like played cards with a group indicating key and a list of cards. When played the cards prepared in a given group go in the same group in played cards.
 
### UI information

The UI was intentionally kept very simple. It has two primary elements -- the handView, which allows the player to see and manipulate their hand, and the tableView, which displays public information.

The handView is interactive, and has access to the controller to submit actions and request state for display
It includes:
- A message with instructions that is displayed between rounds of play (this is game specific).
- Your hand - wrapped cards (cards + image + status + location they're displayed). The controller only tracks the cards in the player's hand, but the UI needs an associated image for each card and it's location in the display.  It also needs to display each card's status.  The status can be neutral, selected (highlighted in green) or prepared (highlighted in blue).  Cards are selected/deselected by clicking on the associated image with the mouse.  Selected card's might be discarded, or become prepared by clicking on the appropriate buttons. Cards that have been prepared are played upon picking up the pile or clicking on the "Play prepared cards" buttons during the player's turn.  It need not be a player's turn for them to change their card status.  Helper functions for displaying and manipulating cards are found in 'HandManagement.py' and include methods to rescale the size of cards' images, should a hand become very large.  Cards return to their original size when the hand returns to the size it was at the beginning of the round.
- Action buttons -- These are found 'HandAndFootButtons.py' and include ready to play (yes/no), draw, discard pile, discard, sort hand (by number and by status), prepare cards, and clear prepared cards.  Currently the buttons implemented are those of use for hand and foot. If other games are implemented they may need different or additional buttons, and the buttons would probably need to be arranged differently.  Therefore, this file is HandAndFoot specific.  For example, Liverpool would need a button to sort by suit, and buttons to control where cards were to be played.

The tableView is non-interactive, and displays publicly available information.  It does not have access to the controller.   The current version is HandAndFoot specific -- it displays only sets, and highlights sets with 7 or more elements.
For other games it may need to be granted access to the controller to perform update calls (e.g. when implementing rummy games). It could also theoretically be removed and a single UI could handle both the handView and tableView, which would move the full set of visible cards into the clientState.
