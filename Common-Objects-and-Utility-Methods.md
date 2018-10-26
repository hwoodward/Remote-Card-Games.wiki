## Shared Classes
These are objects and methods shared by the client and server. They are mostly basic components.

### Cards 
1. have a character and a suit
2. have a corresponding image for the client to display
    1. "Designer" will choose visual design -- font, face cards, back.
3. optionally:
    1. deck # (so we can give each deck a unique back)

### How to keep track of meld groups?
We need a specified format for keeping groups together so we know which wilds are with what sets and can more easily tell if something is a canasta
* Leaning towards just making a set of sets which python handles pretty smoothly

### Game Rules
Specify a lot of things that might change between games

Specifies:
1. Card values for scoring (based on character and possibly suit)
1. What cards to include in a deck when generating the draw pile
    1. might specify how many decks to include as well
1. Behavior if the draw pile runs out
1. How to check if a meld is valid (a client does the check but this has the rules)
    1. this may rely on defining which cards fall into special categories, like wilds and threes in hand  foot.
1. The conditions under which a player can pick up the pile