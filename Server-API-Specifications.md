## Server API for Client to call
This lists the calls the server knows how to receive. Any other calls will prompt an error.

API calls are passed on a connection between the server and client using JSON format, so the name is specified in quotes in the code exactly as it appears here. The server knows what client it received a call from, so that is never needed in the data specification.

Format of this doc:
> Exmaple : data specification
>* notes on call use

discard: NO DATA (for now,  later will be a card)
* indicates a player has finished their turn, triggers activating the next client

drawCards: NO DATA
* prompts the server to return a list of cards from the draw pile (length specified by rules)