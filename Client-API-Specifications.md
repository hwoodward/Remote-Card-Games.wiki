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

**startTurn**

Called to indicate the start of a turn and trigger the UI to become interactive again

**visibleCards**
* discardPile: a tuple of the card on top of the discard pile and the length of the discard pile
* melds: an ordered list of player names and their cards
    * For example: `[(Helen, [Card1, Card2, Card3, ...]), (Miriam, [Card1, Card2, Card3, ...]), (Sheri, [])]`
