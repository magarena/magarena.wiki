Some of the information on this page is likely to change as we are in the process of adding more functionality to the card scripts. We'll try our best to keep this page updated (*last updated to natural language scripts in Magarena 1.49*).

Base structure of a card script[](#Base_structure_of_a_card_script)
===================================================================

You can examine the base structure of a card script by opening any of the text files in release/magarena/scripts/

Below is an example of a card script:

~~~~ {.prettyprint}
name=Abbey Griffin
url=http://magiccards.info/query?q=%21abbey%20griffin
image=http://mtgimage.com/card/abbey%20griffin.jpg
value=2.165
rarity=C
type=Creature
subtype=Griffin
cost={3}{W}
pt=2/2
ability=flying;vigilance
timing=main
~~~~

A card script is a series of name, value pairs separated by the equals sign. Each name can only appear once.

**name=** name of the card. (mandatory)  
**image=** URL to the card's image. (mandatory)  
**value=** Community rating of the card from Gatherer. Needed by the AI. (mandatory)  
**removal=** Bonus to value for removal/direct damage effect, ranges from 1 to 5. For example, Vindicate (Destroy target permanent) has removal=5, while Lightning Bolt has removal=3.  
**rarity=** If a card has different rarities for some prints just choose the most recent. It will only affect the generated decks. Rarity can be Common, Uncommon, Rare or Mythic. (mandatory)  
**type=** Type(s) of card (Artifact/Creature/Instant/etc.). Also used for Supertype. (e.g. Legendary cards.) (mandatory)  
**subtype=** Subtype(s) of this card.  
**cost=** Mana cost. (mandatory)  
**color=** Color(s) of this card. Automatically derived from cost if not specified. Only necessary if the card has no colored casting cost. (e.g. Tokens)  
**pt=** Power/toughness.  
**mana=** describes the mana abilities of lands, affects deck generation. See [ManaProperty] (/magarena/magarena/wiki/ManaProperty)  
**ability=**: Includes all abilities (activated,triggered and static). [List of Abilities](/magarena/magarena/wiki/AbilityList) has a list of available abilities. Abilities are separated by ';' a new line is represented as a combined ';\\'  
**effect=**: Instant/sorcery effect. [List of Effects](/magarena/magarena/wiki/EffectList) has a list of available effects.  
**set\_pt=** Sets the power and toughness on a permanent. Mainly used on Auras that can animate permanents. (e.g. Living Terrain)  
**given\_ability=** grants additional ability to the "attached" card
    -mainly used on Auras that can animate permanents. (e.g. Wind Zendikon) Other Auras would use the Ability "Enchanted `<permanent>` has `<ability>`"
    -supported abilities: [List of Abilities](/magarena/magarena/wiki/AbilityList) has a list of available abilities.  
**given\_type=** grants an additional type to the "attached" card  
**given\_subtype=** grants additional subtypes to the "attached" card  
**given\_color=** grants additional color to the "attached" card  
    -for example Angelic Armaments has "given\_color=w"  
**timing=** Used by the AI. possible values are found here [Timings](/magarena/magarena/wiki/TimingTable) (mandatory)

Another example of a card script:

~~~~ {.prettyprint}
name=Higure, the Still Wind
url=http://magiccards.info/query?q=!higure,%20the%20still%20wind
image=http://mtgimage.com/card/higure,%20the%20still%20wind.jpg
value=3.900
rarity=R
type=Legendary,Creature
subtype=Human,Ninja
cost={3}{U}{U}
pt=3/4
ability=Ninjutsu {2}{U}{U};\
        Whenever SN deals combat damage to a player, you may search your library for a Ninja card, reveal it, and put it into your hand. If you do, shuffle your library.;\
        {2}: Target Ninja creature can't be blocked this turn.
timing=main
~~~~

Enchantments[](#Enchantments)
=============================

Enchantments use the enchant property followed by two parameters:

target picker (used by the AI to choose an appropriate target)

-   can't attack or block
-   copy
-   default
-   defender
-   destroy
-   destroy no regen
-   first strike
-   flying
-   haste
-   indestructible
-   lifelink
-   pump
-   sacrifice
-   shroud
-   tap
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

An example of an enchantment card script:

~~~~ {.prettyprint}
name=Boar Umbra
url=http://magiccards.info/roe/en/179.html
image=http://magiccards.info/scans/en/roe/179.jpg
value=3.900
rarity=U
type=Enchantment
subtype=Aura
cost={2}{G}
given_pt=3/3
ability=totem armor
timing=aura
enchant=pump,pos creature
~~~~

Cards that require Groovy code[](#Cards_that_require_Groovy_code)
=================================================================

Not all abilities/effects can be implemented in card script. Sometimes, it is necessary to add card specific code.

Starting from 1.34, cards can be scripted using Groovy by specifying the `requires_groovy_code` property in the card script.

Using Groovy script allows us to load the script at runtime, without changing the Magarena.exe file.

When this property is present, the engine will look for a file with the canonical name of the card and the extension .groovy in the scripts folder.

The canonical name for a card is obtained by taking it's name and changing non alphabets into underscores.

For example, Spirit of the Night can be written using Groovy. Its card script is

`Magarena/Spirit_of_the_Night.txt`

~~~~ {.prettyprint}
name=Spirit of the Night
url=http://magiccards.info/mr/en/44.html
image=http://magiccards.info/scans/en/mr/44.jpg
value=4.437
rarity=R
type=Legendary,Creature
subtype=Demon,Spirit
cost={6}{B}{B}{B}
pt=6/5
ability=flying;trample;haste;protection from black
timing=main
requires_groovy_code
~~~~

The corresponding Groovy script is `Magarena/Spirit_of_the_Night.groovy`

~~~~ {.prettyprint}
[
    new MagicStatic(MagicLayer.Ability) {
        @Override
        public long getAbilityFlags(final MagicPermanent source,final MagicPermanent permanent,final long flags) {
            return permanent.isAttacking() ?
                flags | MagicAbility.FirstStrike.getMask() :
                flags;
        }
    }
]
~~~~

If the card script specifies the `requires_groovy_code` property, then it requires a separate groovy file. If we take "Guardians' Pledge" as an example, it consists of the following:

-   release/magarena/scripts/Guardians\_\_Pledge.txt
-   release/magarena/scripts/Guardians\_\_Pledge.groovy

A script file can refer to a specific groovy file using:

-   `requires_groovy_code=[Groovy code cardname/filename]`

For example: `requires_groovy_code=Guardians__Pledge` can be placed on a card script which duplicates the abilities of Guardians' Pledge without having a renamed copy of the groovy file. The referred Groovy code can be either the cardname or the groovy code filename.

Multiple groovy file references are separated by a semi-colon ';'

-   requires\_groovy\_code=Firebreathing;Strands of Undeath;Keldon Mantle

This line is from the `Keldon_Mantle.txt` script file. Notice how it also has to reference its own groovy file.
