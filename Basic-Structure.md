Some of the information on this page is likely to change as we are in the process of adding more functionality to the card scripts. We'll try our best to keep this page updated.

Basic structure of a card script[](#Basic_structure_of_a_card_script)
===================================================================

You can examine the structure of a card script by opening any of the text files in release/magarena/scripts/

Below is an example of a card script:

```
name=Abbey Griffin
image=http://magiccards.info/scans/en/isd/1.jpg
value=2.165
rarity=C
type=Creature
subtype=Griffin
cost={3}{W}
pt=2/2
ability=flying;vigilance
timing=main
oracle=Flying, vigilance
```

A card script is a series of name, value pairs separated by the equals sign. Each name can only appear once.

* **name** - Name of the card. (mandatory)  
* **image** - URL to the card's image. (mandatory) Selection criteria from most important to least:
  1. rules text clarity
  2. image quality
  3. recent printing
  4. cropped image
  5. multiple languages
* **value** Community rating of the card from Gatherer. Needed by the AI. (mandatory)  
* **removal** - Bonus to value for removal/direct damage effect, ranges from 1 to 5.  
For example, Vindicate (Destroy target permanent) has removal=5, while Lightning Bolt has removal=3.  
* **rarity** - If a card has different rarities for some prints just choose the most recent. It will only affect the generated decks. Rarity can be Basic (B), Common (C), Uncommon (U), Rare (R) or Mythic (M). (mandatory)  
* **type** Type(s) of card (Artifact/Creature/Instant/etc.). Also used for Supertype. (e.g. Legendary cards.) (mandatory)  
* **subtype** - Subtype(s) of this card.  
* **cost** - Mana cost. (mandatory)  
* **color** - Color(s) of this card. Automatically derived from cost if not specified.  
Only necessary if the card has no colored casting cost. (e.g. Tokens)  
* **pt** - Power/toughness.  
* **mana** - Describes the mana abilities of lands, affects deck generation. See [[Mana Property]]  
* **ability** - Includes all abilities (activated,triggered and static).  
[[List of Abilities]] has a list of available abilities. Abilities are separated by `;` a new line is represented as a combined `;\`  
* **effect** - Instant/Sorcery effect.  
[[List of Effects]] has a list of available effects.  
* **set\_pt** - Sets the power and toughness on a permanent.  
Mainly used on Auras that can animate permanents. (e.g. Living Terrain)  
* **given\_ability** - Grants additional ability to the "attached" card  
Mainly used on Auras that can animate permanents. (e.g. Wind Zendikon) Other Auras would use the Ability "Enchanted `<permanent>` has `<ability>`"  
Supported abilities: [[List of Abilities]] has a list of available abilities.  
* **given\_type** - Grants an additional type to the "attached" card  
* **given\_subtype** - Grants additional subtypes to the "attached" card  
* **given\_color** - Grants additional color to the "attached" card  
For example Angelic Armaments has "`given_color=w`"
* **timing** - Used by the AI. Possible values are found here [[Table of Timings]] (mandatory)
* **oracle** - The oracle text for the card as per Gatherer. Is used to display the card text in the Card Explorer

Another example of a card script:

```
name=Higure, the Still Wind
image=http://magiccards.info/scans/en/pc2/18.jpg
value=3.900
rarity=R
type=Legendary,Creature
subtype=Human,Ninja
cost={3}{U}{U}
pt=3/4
ability=ninjutsu {2}{U}{U};\
        Whenever SN deals combat damage to a player, you may search your library for a Ninja card, reveal it, and put it into your hand. If you do, shuffle your library.;\
        {2}: Target Ninja creature can't be blocked this turn.
timing=main
oracle=Ninjutsu {2}{U}{U}. Whenever Higure, the Still Wind deals combat damage to a player, you may search your library for a Ninja card, reveal it, and put it into your hand. If you do, shuffle your library. {2}: Target Ninja creature can't be blocked this turn.
```

Auras[](#Auras)
=============================

Auras use the enchant property followed by two parameters:

target picker (used by the AI to choose an appropriate target)

-   can't attack
-   can't attack or block
-   can't block
-   copy
-   default
-   defender
-   destroy
-   destroy no regen
-   exile
-   first strike
-   flying
-   gain control
-   haste
-   indestructible
-   lifelink
-   lose flying
-   must attack
-   power
-   pump
-   sacrifice
-   shroud
-   tap
-   toughness
-   trample
-   unblockable
-   weaken `<pt>`

target choice

-   creature
-   pos creature
-   neg creature
-   neg creature or land
-   permanent
-   pos permanent
-   neg permanent
-   neg nonbasic land
-   land
-   pos land
-   neg land
-   artifact
-   pos artifact
-   neg artifact
-   enchantment
-   pos enchantment
-   neg enchantment

An example of an aura card script:

```
name=Boar Umbra
image=http://magiccards.info/scans/en/pc2/58.jpg
value=3.042
rarity=U
type=Enchantment
subtype=Aura
cost={2}{G}
ability=Enchanted creature gets +3/+3.;\
        totem armor
timing=aura
enchant=pump,pos creature
oracle=Enchant creature. Enchanted creature gets +3/+3. Totem armor
```

Cards that require Groovy code[](#Cards_that_require_Groovy_code)
=================================================================

Not all abilities/effects can be implemented in card script. Sometimes, it is necessary to add card specific code.

Starting from 1.34, cards can be scripted using Groovy by specifying the `requires_groovy_code` property in the card script.

Using Groovy script allows us to load the script at runtime, without changing the Magarena.exe file.

When this property is present, the engine will look for a file with the canonical name of the card and the extension .groovy in the scripts folder.

The canonical name for a card is obtained by taking it's name and changing non alphabet characters into underscores.

For example, Angry Mob can be written using Groovy. Its card script is

`Magarena/Angry_Mob.txt`

```
name=Angry Mob
image=http://magiccards.info/scans/en/med/1.jpg
value=2.906
rarity=U
type=Creature
subtype=Human
cost={2}{W}{W}
pt=2+*/2+*
ability=Trample
timing=main
requires_groovy_code
oracle=Trample. As long as it's your turn, Angry Mob's power and toughness are each equal to 2 plus the number of Swamps your opponents control. As long as it's not your turn, Angry Mob's power and toughness are each 2.
```

The corresponding Groovy script is `Magarena/Angry_Mob.groovy`

```Groovy
[
    new MagicStatic(MagicLayer.SetPT) {
        @Override
        public void modPowerToughness(final MagicPermanent source, final MagicPermanent permanent, final MagicPowerToughness pt) {
            if (MagicCondition.YOUR_TURN_CONDITION.accept(source)) {
                final int amount = source.getOpponent().getNrOfPermanents(MagicSubType.Swamp) + 2;
                pt.set(amount, amount);
            } else {
                pt.set(2, 2);
            }
        }
    }
]
```

If the card script specifies the `requires_groovy_code` property, then it requires a separate groovy file. If we take "Guardians' Pledge" as an example, it consists of the following:

-   `release/magarena/scripts/Guardians__Pledge.txt`
-   `release/magarena/scripts/Guardians__Pledge.groovy`

A script file can refer to a specific groovy file using:

-   `requires_groovy_code=[Groovy code cardname/filename]`

For example: `requires_groovy_code=Guardians__Pledge` can be placed on a card script which duplicates the abilities of Guardians' Pledge without having a renamed copy of the groovy file. The referred Groovy code can be either the cardname or the groovy code filename.

Multiple groovy file references are separated by a semi-colon `;`

-   `requires_groovy_code=Firebreathing;Strands of Undeath;Keldon Mantle`

This line is from the `Keldon_Mantle.txt` script file. Notice how it also has to reference its own groovy file.
