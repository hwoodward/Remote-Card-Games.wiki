## Client API for Server to call
This lists the calls the client knows how to receive. Any other calls will prompt an error.

API calls are passed on a connection between the server and client using JSON format, so the name is specified in quotes in the code exactly as it appears here.

Format of this doc:
> **value for the action key**
> * other data to include in the json (in key - value pairs)
>
> Notes on call use

**deal**
* round: what round this deal is for
* hands: list of hands dealt to the player (hands are lists of cards as in newCards)

Called to start a round by providing the hands and specifying what round is beginning.


**clearReady**

Called by the server to reset a clients ready checkbox when a round starts to ensure the round after it won't start without player input.

**startTurn**

Called to indicate the start of a turn and trigger the UI to become interactive again

**newCards**
* cards: list of cards to add to hand

Called to pass drawn cards, may be used in dealing (feet could cause a problem)

**endRound**
* player: the name of the player that has gone out

This indicates that the round is over. The client automatically scores the round and puts itself into 'between rounds' mode to stop any play actions from being taken.

**publicInfo**
* player_names: a list of player names in turn order (first dealer first).
* visible_cards: an ordered list of played cards for each player
    * See [Issue #22](https://github.com/hwoodward/Remote-Card-Games/issues/22) and the segment in commonCode for how we track groups of cards.
* hand_status: an ordered list of players other public information. This is, in order: the turn phase of the player, the number of cards in the player's active hand, and the number of hands after this the player has left (for hand and foot type games).

This is lists of public information for the UI to display, each type of information is separate but provided in turn order. This is listened for in tableView because we do not need to update state based on this information.

**discardInfo**
* topCard: the top visible card
* size: the number of cards in the discard pile

Called to update the discard information in the client after a discard. This is a separate call from publicInfo because discard information is used for rule checking, but the only public info needed for rules checking is the client's own which is already in the client state.