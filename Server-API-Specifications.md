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

**updatePublicInfo**
* visible_cards: list of cards to add to a player's part of the visible set
* hand_status: list of other public information about the player. Order of information in the list specified by the ruleset

Called when a player plays cards in front of them, triggers updating the visible set of cards for all clients