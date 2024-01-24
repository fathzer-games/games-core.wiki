A move generator is responsible for finding the possible move at any step of a game.  
By extension, it should maintain an internal representation of the game (for instance, the chess board), and allow evaluation functions to access to information about the game state.

# Move
A move is an action the player can take (play a card, move a chess piece, etc).

The game **ALWAYS** ends when a player cannot make any move. This means that doing nothing, should be considered as a move like any other.  
Typically in [Reversi game](https://en.wikipedia.org/wiki/Reversi), when a player can't place any disk, it should pass; Passing is a move!


# Move sorter