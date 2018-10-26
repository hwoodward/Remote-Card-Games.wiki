## Client API for Server to call
This lists the calls the client knows how to receive. Any other calls will prompt an error.

API calls are passed on a connection between the server and client using JSON format, so the name is specified in quotes in the code exactly as it appears here.

Format of this doc:
> Exmaple : data specification
>* notes on call use

newCards: list of cards to add to hand
* called to pass drawn cards, may be used in dealing (feet could cause a problem)

startOfTurn: NO DATA
* called to indicate the start of a turn and trigger the UI to become interactive again