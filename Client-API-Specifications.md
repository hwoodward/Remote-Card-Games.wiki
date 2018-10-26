## Client API for Server to call
This lists the calls the client knows how to receive. Any other calls will prompt an error.

Format of this doc:
<name of the action> : <objects being passed>
* notes on how this is used

newCards: list of cards to add to hand
* called to pass drawn cards, may be used in dealing (feet could cause a problem)

startOfTurn: NO DATA
* called to indicate the start of a turn and trigger the UI to become interactive again