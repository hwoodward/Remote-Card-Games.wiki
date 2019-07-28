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

### Game Rules Class
Specify a lot of things that might change between games

Specifies:
1. Card values for scoring (based on character and possibly suit)
1. What cards to include in a deck when generating the draw pile
    1. might specify how many decks to include as well
1. Behavior if the draw pile runs out
1. How to check if a meld is valid (a client does the check but this has the rules)
    1. this may rely on defining which cards fall into special categories, like wilds and threes in hand and foot.
    1. this code will rely on knowing how we are storing melds, see [issue #22](https://github.com/hwoodward/Remote-Card-Games/issues/22)
1. Number of cards to draw
1. Any special draw options and when they are legal, such as picking up the pile 

Goal is to make a sort of enum of the different rule sets for each game and have the server specify it to the clients at game start so everyone uses the same rules, allowing multiple games to be played via this interface eventually.

Initially intend to just make a RuleSet that specifies hand and foot and then generalize and enumerate much later.