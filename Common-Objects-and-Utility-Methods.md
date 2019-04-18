## Shared Classes
These are objects and methods shared by the client and server. They are mostly basic components.

### Cards 
1. have a number and a suit (written as a string)
    1. jokers are numbered 0 and have none as a suit
2. correspond to a unique image for display purposes
    1. "Designer" will choose visual design. Translation to a set of image files probably belongs in common code when implemented and not client code though.
3. have utility methods including fetching the card color, print/repr methods, equality checking, and serialization (into a tuple that podsixnet can send over the network properly)
    1. These methods will be unit tested
5. optionally:
    1. deck # (so we can give each deck a unique back)
This class also has static methods defining which cards go into a standard deck and a deck with jokers so that those lists can be combined by the server and shuffled to make a draw pile

### How to keep track of meld groups?
We need a specified format for keeping groups together so we know which wilds are with what sets and can more easily tell if something is a canasta
* Current plan is to make a dictionary in python with an id for each grouping played (possibly representing the natural card in the set) followed by a list of the cards in the set in a shuffle-able order (so you can put red or black cards on top if you want and to allow for duplicates)
* If we were to expand to something like liverpool later we might need more complex dictionary key values, but the idea of an identifier to avoid duplicates and then a list of cards included which allows duplicates can hold.

_Comment: To allow reordering there has to be a sort of 'separate' tracking of the visible cards in both the client state tracker and the UI. This allows the UI version to be reordered. The issue is that reordering would be local and not propogated to all players under the current design (b/c the visible cards are sent to other players via the server which is told the visible cards by the client's state tracker) There are similar issues for player hand reordering requiring double tracking of the list, but that reordering is always meant to be local only._

### Game Rules Class
Specify a lot of things that might change between games

Specifies:
1. Card values for scoring (based on character and possibly suit)
1. What cards to include in a deck when generating the draw pile
    1. might specify how many decks to include as well
1. Behavior if the draw pile runs out
1. How to check if a meld is valid (a client does the check but this has the rules)
    1. this may rely on defining which cards fall into special categories, like wilds and threes in hand  foot.
1. Number of cards to draw
1. Any special draw options and when they are legal, such as picking up the pile 

Goal is to make a sort of enum of the different rule sets for each game and have the server specify it to the clients at game start so everyone uses the same rules, allowing multiple games to be played via this interface eventually.

Initially intend to just make a RuleSet that specifies hand and foot and then generalize and enumerate much later.