Mana property in card script[](#Mana_property_in_card_script)
=============================================================

The mana property is used to determine the ease a Land can produce mana of a certain color. The colors are w (white), u (blue), b (black), r (red), and g (green).

-   `r4` means it is very suitable to produce red mana, like a Mountain.
-   `r3` could be for instance : can easily produce red mana, but land comes into play tapped
-   `r2` could be for instance : the land deals 1 damage to you when producing red mana
-   `r1` could be for instance : a non self-replenishable counter is removed to produce red mana
-   `r0` means it cannot produce red mana at all, but this is omitted.

In the deck generator, to determine if a land is suitable for your deck, the sum is calculated for all the colors of the profile. In the case of a land producing mana of multiple colors, this sum must be 5 or greater.

Take for instance Vivid Crag : `w1u1b1r3g1`. This land will only be included in decks that contain red and at least two other colors.

Care must be taken for lands that can produce more than two colors of mana. Having a value of 3 e.g. `w3u3b3r3g3` or `w3u3b3`, will make that land be considered for dual-color decks (as the total of any two colors will be over 5). These will not always be the appropriate choice, as lands that can produce any color regularly have a more severe drawback than those that produce two colors, and lands that can produce three colors are not the optimal choice for dual-colored decks.
