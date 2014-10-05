Groovy Basics[](#Groovy_Basics)
===============================

Groovy files are only a small step away from the source code of Magarena, and closely duplicates Java code. Having a copy of the source code for Magarena (See [Developer Info](/magarena/magarena/wiki/DeveloperInfo)) can be very useful, but not essential.

The Functions can be referred from browsing the [Source code](https://code.google.com/magarena/magarena/source/browse/#hg%2Fsrc%2Fmagic%2Fmodel).

What Groovy Does[](#What_Groovy_Does)
-------------------------------------

Groovy files do nothing unless their related card script refers to them. A `requires_groovy_code` in the script file is essential for them to work.

~~~~ {.prettyprint}
name=Seedborn Muse
image=http://mtgimage.com/card/seedborn%20muse.jpg
value=4.325
rarity=R
type=Creature
subtype=Spirit
cost={3}{G}{G}
pt=2/4
timing=main
requires_groovy_code
oracle=Untap all permanents you control during each other player's untap step.
~~~~

~~~~ {.prettyprint}
[
    new MagicAtUpkeepTrigger() {
        @Override
        public MagicEvent executeTrigger(final MagicGame game,final MagicPermanent permanent,final MagicPlayer upkeepPlayer) {
            return permanent.isOpponent(upkeepPlayer) ?
                new MagicEvent(
                    permanent,
                    this,
                    "Untap all permanents you control."
                ):
                MagicEvent.NONE;
        }
        @Override
        public void executeEvent(final MagicGame game, final MagicEvent event) {
            final MagicPlayer player = event.getPlayer();
            final Collection<MagicPermanent> targets =
                game.filterPermanents(player,MagicTargetFilterFactory.PERMANENT_YOU_CONTROL);
            for (final MagicPermanent target : targets) {
                game.doAction(new MagicUntapAction(target));
            }
        }
    }
]
~~~~

By directly calling methods and functions, Groovy code allows you to create cards which are unable to function as a pure Script file. There is plenty of flexibility, and also some tricks, which can allow a vast majority of cards to be developed.

Working through the example groovy, here's the structure of what's occuring:

-   Square brackets - Each code is enclosed in square brackets.

~~~~ {.prettyprint}
[]
~~~~

Primary function - What this code is triggered from, activated by. What it's doing.

~~~~ {.prettyprint}
new MagicAtUpkeepTrigger()
~~~~

Function body - Enclosed in curly brackets. What occurs when triggered, activated.

~~~~ {.prettyprint}
{}
~~~~

Function specific - In this instance a trigger is activated, and includes a check. These are always overridden

~~~~ {.prettyprint}
@Overide
~~~~

> to replace a default blank trigger.
>
> ~~~~ {.prettyprint}
> public MagicEvent executeTrigger(...
> ~~~~

-   The outcome of the trigger or activation, also Overridden

~~~~ {.prettyprint}
@Override
public void executeEvent(...
~~~~

More detailed explanations can be found on the individual Function groups.

### Tip:[](#Tip:)

Whenever starting a new groovy file, have a look at as many other cards which do similar things with groovy files as you can. If you were going to create the Seedborn Muse example, cards worth looking at would be:

-   Cards that triggered during another players (ie. opponents) turn. eg. [Sheoldred, Whispering One](http://gatherer.wizards.com/Pages/Card/Details.aspx?multiverseid=214382)
-   Cards that affect all permanents you control. eg. [Retract](http://gatherer.wizards.com/Pages/Card/Details.aspx?multiverseid=48573)
-   Cards that untap a permanent. eg. [Alarum](http://gatherer.wizards.com/Pages/Card/Details.aspx?multiverseid=3477)
-   Cards that do something similar, but at a different time. eg. [Village Bell Ringer](http://gatherer.wizards.com/Pages/Card/Details.aspx?multiverseid=222923)

