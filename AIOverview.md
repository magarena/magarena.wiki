Artificial Intelligence[](#Artificial_Intelligence)
===================================================

There are multiple AI implementations available in Magarena. The Random AI
always picks a completely random move. The Monte Carlo and Vegas AI depend on
random game simulations to find the best move and are thus non deterministic.

These are the characteristics of the minimax AI :

Minimax game tree

Fast forward and backward tree traversing

Fast iterative scoring system : determines the AI behavior

Alpha-beta pruning and score caching

Multi-threaded

Specific algorithms for :

-   Paying mana costs
-   Playing spells and abilities
-   Picking targets and colors
-   Declaring attackers and blockers

Difficulty level : number of main phases used for lookahead

The AI is limited by how far it can lookahead because the further the more
processing power is needed. The AI will only play the best moves for the period
in time it can lookahead, for instance a full turn. This also means that it
will not try to hold back creatures or removal. To reduce the number of future
game permutations, the AI must sometimes limit the number of choices it makes
locally. The scoring system that is used has a large impact on how the computer
plays and will sometimes result in choices a human player would not generally
make. The AI does not work with fuzzy facts, e.g. it will not try to bluff or
take into account the hand and unused mana of the player. A more detailed
description of the AI can be found on the [Minimax AI page](/magarena/magarena/wiki/AIMinimax) 
and on the [Monte-Carlo Tree Search AI page](/magarena/magarena/wiki/AIMonteCarloTreeSearch).
