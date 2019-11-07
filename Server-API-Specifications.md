## Server API for Client to call
This lists the calls the server knows how to receive. Any other calls will prompt an error.

API calls are passed on a connection between the server and client using JSON format, so the name is specified in quotes in the code exactly as it appears here. The server knows what client it received a call from, so that is never needed in the data specification.

Format of this doc:
> **value for the action key**
> * other data to include in the json (in key - value pairs)
>
> Notes on call use

**discard**
* cards: list of cards discarded (in case some games allow multiple)

Indicates a player has finished their turn (by discarding), triggers updating the visible cards and activating the next client

**drawCards**

Prompts the server to return a list of cards from the draw pile (length specified by rules)

**publicInfo**
* visible_cards: list of cards to add to a player's part of the visible set
* hand_status: list of other public information about the player. Order of information in the list hard coded (see clientAPI for ordering)

Updates the players public information after it changes, this information is never deserialized on the server side, but simply rebroadcast all public information to all players immediately.