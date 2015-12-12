Game Design[](#Game_Design)
===========================

This game is fanware based on a very popular fantasy card game. It focuses on playing against a computer opponent with both generated multicolor decks and constructed decks. Creating an advanced AI is the main focus of this project. A custom cards Cube was carefully composed for the purpose of getting challenging generated decks. There is a build-in deck editor to make your own decks as well as a number of pre constructed decks included with the game.

There are some requirements we feel are needed to provide a challenging game:

-   no cards with multiple targets/choices of cards or permanents

This is due to the thinking time required from the AI, the possible choices rises dramatically for each target or choice beyond the first. To prevent long waiting times for an optimal choice from the AI, these cards are not currently supported.

Added requirement for use in the Cube:

-   all cards must be good on their own : no combo or very narrow cards
-   maximum converted mana cost is 9
-   maximum three colors in mana cost
-   strong focus on multicolor : no cards that only work well in monocolor

The goal of this project is not to support every card possible but to support all cards that the AI can handle well. Player versus player or online play is not in our development plans and most likely will never be, there are other projects more suitable for that.
