## Client API for Server to call
This lists the calls the client knows how to receive. Any other calls will prompt an error.

API calls are passed on a connection between the server and client using JSON format, so the name is specified in quotes in the code exactly as it appears here.

Format of this doc:
> **value for the action key**
> * other data to include in the json (in key - value pairs)
>
> Notes on call use

**turnOrder**
* players: list of player names in turn order

Update players on who is playing and what the turn order will be as players join at the start of the game

**newCards**
* cards: list of cards to add to hand

Called to pass drawn cards, may be used in dealing (feet could cause a problem)

**deal**
* hands: list of hands dealt to the player (hands are lists of cards as in newCards)

Called to provide dealt hand(s) at the start of a round.

**startTurn**

Called to indicate the start of a turn and trigger the UI to become interactive again

**publicInfo**
* player_names: a list of player names in turn order (first dealer first).
* visible_cards: an ordered list of played cards for each player
    * See [Issue #22](https://github.com/hwoodward/Remote-Card-Games/issues/22) and the segment in commonCode for how we track groups of cards.
* hand_status: an ordered list of players other public information. This is, in order: the turn phase of the player, the number of cards in the player's active hand, and the number of hands after this the player has left (for hand and foot type games).

This is lists of public information for the UI to display, each type of information is separate but provided in turn order.

**discardInfo**
* topCard: the top visible card
* size: the number of cards in the discard pile