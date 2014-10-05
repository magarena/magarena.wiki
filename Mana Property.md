Mana property in card script[](#Mana_property_in_card_script)
=============================================================

The mana property is used to determine the ease a permanent can produce mana of a certain color. The colors are w (white), u (blue), b (black), r (red), and g (green).

-   `r4` means it is very suitable to produce red mana, like a Mountain.
-   `r3` could be for instance : can easily produce red mana, but land comes into play tapped
-   `r2` could be for instance : the land deals 1 damage to you when producing red mana
-   `r1` could be for instance : a counter is removed to produce red mana
-   `r0` means it cannot produce red mana at all, but this is omitted.

In the deck generator, to determine if a land is suitable for your deck, the sum is calculated for all the colors of the profile. In the case of a land producing mana of multiple colors, this sum must be 5 or greater.  
Take for instance Vivid Crag : `b1g1r3u1w1`. This land will only be included in decks that contain red and at least two other colors.
