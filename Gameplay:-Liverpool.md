If a feature described below isn't working for you please let us know, possibly through a feature request.


## Rules for playing with cards
Liverpool is a variant of Rummy. <br>
Each game consists of seven rounds. <br>
The object is to get as few points as possible.<br>

### Set-up
* Multiple decks are used for Liverpool -- the number of decks needed will depend on the number of players present (we currently use 0.6 x #players, rounded up).  If the draw pile runs out, then the discard pile is reshuffled.
* Each player is dealt a hand of 11 cards. 
* the draw pile is placed on the table, once play begins discards will be placed beside it.

* _In normal play the top card is flipped onto the discard pile before the first player starts their turn, but this has not yet been implemented in this software._


### The Play

* The player to the left of the dealer draws one card.
* To play cards one must first meld (play the required sets or runs). No additional sets or runs can be initiated.  Once melded, the player can play cards on the sets and runs of other melded players.  
* To end the turn, the player discards one card on top of the pile, and it is the turn of the player to their left.*
* The next player can either pick up the top discard or draw a card.  Should that player decline the discard, then the other players have the opportunity to buy the top discard, but at the cost of taking the top card of the draw pile as well.  Should multiple players wish to purchase the card then the player closest to the left of the current player has precedence.  In the on-line version requests to purchase the card must be received within a few seconds (currently set in rules to 3 seconds) of the player clicking on the draw pile.  Note that if the top discard is picked up, the next card in the discard pile is NOT available for purchase.  The player who purchases a card does not get to play until it is their turn.
* The round ends when a player has played all their cards (that player will have zero points for the round).

Each round of Liverpool has a different meld requirement.  To meld the player must play the required number of sets and/or runs.  The player cannot initiate any additional sets or runs, but can play on the sets/runs of other players.  A set consists of three or more cards with the same rank (or number), a run is sequential cards of the same suit (e.g. hearts: 3,4,5,6).  Aces can be played high or low, but not both (King, Ace, 2, 3 is not a valid run). <br>
Jokers are wild.  In sets there must be more natural cards than wild cards, and in runs there must be at least two natural cards between any two wilds.


### Special Cards and Scoring

* Cards in the player's hand count against them.  Cards on the board have no value.<br>
Card values (including special cards):
* Jokers - wild -- worth 20 points
* 2 through 9 -- worth 5 points
* 10, J, Q, K -- worth 10 points
* Aces -- worth 15 points

### Rounds <br>
Each round has a different meld requirement:
* Two sets
* One set / One run
* Two runs
* Three sets
* Two sets / One run
* One set / Two runs
* Three Runs <br>
The final round has an additional requirement -- the player must meld all their cards at once, with NO discard.  _**This rule is not enforced by the software.**_


_Rules to a version of Liverpool with slightly different rounds and scoring can be found [here](http://www.rummy-games.com/rules/liverpool-rummy.html)._
 
## How to play in the app

On-line card manipulation is very similar to [Hand and Foot](https://github.com/hwoodward/Remote-Card-Games/wiki/Gameplay:---HandAndFoot)
* Like Hand and Foot, to draw click on the draw pile in the upper left corner.  
To discard select a single card using a mouse click and then click on the discard button twice.

Unlike HandAndFoot, in Liverpool each player can play on any other player's board.  Therefore, to clarify which set or run a card is to be played on, to prepare cards for play, select the cards with a mouseclick, and then click on the appropriate button for a set or run (cards must be prepared one set or run at a time).  <br>
If eligible to buy a card a note will appear in the space beneath the board.  If you wish to buy it, then type 'y' on the keyboard.  You will only have a few seconds to do this. <br>
Wilds are usually assigned automatically-- the only time there is ambiguity in their placement is if they can be placed either High or Low on a run.  In this case when you try to play the prepared cards you will see a note in the space beneath the board will ask if you wish to play high or low. Respond by typing 'h' or 'l'.  While it's possible for the position of an Ace to also be ambiguous (e.g. if there is a run from 2 to King) it's sufficiently unlikely that the game simply automatically places the Ace below the 2.

If a player drops out mid-round (after the cards have been dealt) then that players sets and runs will disappear, and the buttons associated with each players sets and runs might not be properly mapped to the remaining players.  It is best to take note of everyone's scores from previous rounds, quit the round and restart the game (this version of the software enables players to start the game at any round).