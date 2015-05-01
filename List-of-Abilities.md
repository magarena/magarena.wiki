Keywords[](#Keywords)
---------------------

-   `(text)` = optional text
-   `text...` = repeatable text
-   `[text1|text2|..]` = a choice between text1 and text2
-   `SN` = used to represent a card name/name of source
-   `<choice>` = a target or spell/permanent/player
-   `<group>` = a group of `<choice>`, eg 'All players', 'each green creature', 'tapped lands you control'
-   `<amount>` = number in words
-   `<n>` = number in digits
-   `<color>` = a color type, eg 'Red', 'Green'
-   `<ability>` = an Ability
-   `<effect>` = an Effect, see [List of Effects](/magarena/magarena/wiki/EffectList) for a list of available effects.
-   `<condition>` = a Condition, see [List of Conditions](/magarena/magarena/wiki/ConditionList) for a list of available conditions.
-   `<pt change>` = a change in power and/or toughness, eg '+1/+1', '-2/-2' or '+3/-1'
-   `<cost>` = any cost, see [List of Costs](/magarena/magarena/wiki/CostList) for a list of all extra costs available.
-   `<mana cost>` = a mana cost, eg '{2}{G}{G}', '{1}{G/W}'
-   `<token name>` = the full name of a token, eg '3/3 green Centaur creature token'
-   `<counter type>` = the name of a counter, eg '+1/+1', 'charge', '-1/-1', 'time'
-   `<condition>` = A restriction on when an ability can be activated or effect takes place, see [List of Conditions](/magarena/magarena/wiki/ConditionList) for a list of conditions available.

For an explanation of all the keywords, have a look here : [http://en.wikipedia.org/wiki/List\_of\_Magic:\_The\_Gathering\_keywords](http://en.wikipedia.org/wiki/List_of_Magic:_The_Gathering_keywords)

Evergreen keywords[](#Evergreen_keywords)
-----------------------------------------

-   Deathtouch
-   Defender
-   Double strike
-   Equip `<mana cost>`
-   First strike
-   Flying
-   Flash
-   Haste
-   Hexproof
-   Indestructible
-   Intimidate
-   `<land>`walk
-   Lifelink
-   Protection from `[all colors|<color>|colored spells|monocolored|<type>|<subtype>]`
-   Reach
-   Shroud
-   Trample
-   Vigilance

Other Keywords[](#Other_Keywords)
---------------------------------

-   Annihilator
-   `<subtype>`cycling `<mana cost>`
-   Battle cry
-   Bloodthirst `<n>`
-   Bestow `<mana cost>`
-   Bushido `<n>`
-   Buyback `<n>`
-   Cascade
-   Champion a `<sub type>`
-   Changeling
-   Cumulative upkeep `<mana cost>`
-   Cycling `<mana cost>`
-   Devour `<n>`
-   Echo `<mana cost>`
-   Evoke `<mana cost>`
-   Evolve
-   Exalted
-   Extort
-   Fading `<n>`
-   Fear
-   Flanking
-   Flashback `<mana cost>`
-   Graft `<n>`
-   Horsemanship
-   Infect
-   Kicker `<mana cost>`
-   Level up `<mana cost>` `<n>` - n used by AI, Max Level
-   Living weapon
-   Madness `<mana cost>`
-   Miracle `<mana cost>`
-   Modular `<n>`
-   Ninjutsu `<mana cost>`
-   Persist
-   Poisonous `<n>`
-   Rampage `<n>`
-   Reinforce `<n>` - `<mana cost>`
-   Replicate `<mana cost>`
-   Retrace
-   Scavenge `<mana cost>`
-   Scry `<n>`
-   Shadow
-   Soulbond
-   Soulshift `<n>`
-   Split Second
-   Storm
-   Totem armor
-   Transmute `<mana cost>`
-   Undying
-   Unearth `<mana cost>`
-   Unleash
-   Vanishing `<n>`
-   Wither

Keyword Actions[](#Keyword_Actions)
-----------------------------------

-   Attach
-   Counter
-   Detain
-   Exile
-   Regenerate
-   Sacrifice
-   Tap
-   Untap

Non keywords[](#Non_keywords)
-----------------------------

Ability Words are not used in Magarena (eg, Chroma, Morbid, Heroic). They only serve a cosmetic effect and have no game rule impact. Ability Words are omitted to contain just their game rule text, many of which can be found below.

-   `(SN)` attacks each turn if able.
-   `(SN)` can block creatures with shadow as though `[they didn't have|SN had]` shadow.
-   `(SN)` can block only creatures with flying.
-   `(SN)` can't attack or block.
-   `(SN)` can't attack.
-   `(SN)` can't be blocked by `[Humans|Tokens|Walls].`
-   `(SN)` can't be blocked by `<color>` creatures.
-   `(SN)` can't be blocked except by `[Slivers|Walls]`
-   `(SN)` can't be blocked except by creatures with flying `(or reach)`.
-   `(SN)` can't be blocked.
-   `(SN)` can't be countered `(by spells or abilities)`.
-   `(SN)` can't be the target of black or red spells your opponents control.
-   `(SN)` can't be the target of nongreen spells or abilities from nongreen sources.
-   `(SN)` can't block.
-   `(SN)` doesn't untap during `[your|its controller's]` untap step.
-   {T}, Pay 1 life: Add `<mana>` to your mana pool.
-   {T}, Remove a charge counter from SN: Add `<mana>` to your mana pool.
-   {T}, Sacrifice SN: Add `<mana>` to your mana pool.
-   {T}: Add `<mana>` to your mana pool.
-   {T}: Add `<mana>` to your mana pool. SN deals 1 damage to you.
-   `<cost> (,<cost>...)`: `<effect>`
-   As an additional cost to cast SN, `<cost>`
-   As SN enters the battlefield, choose an opponent.
-   As SN enters the battlefield, you may pay 2 life. If you don't, SN enters the battlefield tapped. \#Could be extended to 'As SN enters the battlefield, `(you may)` `(pay)` `<cost>`. If you don't, `<effect>`
-   As long as `<condition>`, SN `[(gets <pt change>)|(and) has <ability>]`.
-   At the beginning of combat on your turn, `<effect>`
-   At the beginning of each other player's draw step, `<effect>`
-   At the beginning of each upkeep, `<effect>`
-   At the beginning of the end step, `<effect>`
-   At the beginning of your draw step, `<effect>`
-   At the beginning of your end step, `<effect>`
-   At the beginning of your upkeep, `<effect>`
-   can't activate abilities
-   Cast SN only `<condition>`
-   Cast SN with AI only `<condition>` \# Mainly for effects that target a player but effect a permanent/battlefield. \# _MUST_ be the first ability listed for correct function.
-   enters with counter +/+1 for each kick `<mana cost>` \# Multikicker \<mana cost\> with separate enters effect.
-   `[Equipped|Enchanted]` creature `(has)` `<ability>`.
-   `[Equipped|Enchanted]` creature gets `<pt change>` `(and (has) `<ability>` (and `<ability>`...))`.
-   If a spell or ability an opponent controls causes you to discard SN, put it onto the battlefield instead of putting it into your graveyard.
-   If SN would be put into a graveyard from anywhere, reveal SN and shuffle it into its owner's library instead.
-   Loyalty `<n>`
-   Monstrosity `<n>` `<mana cost>`
-   `(other)` `<chosen>` get`(s)` `<pt change>`
-   `(other)` `<chosen>` `[have|has]` `<ability>`
-   `(other)` `<chosen>` can't `<ability>` #The ability here must begin with `can't`
-   Sacrifice SN: Add `<mana>` to your mana pool.
-   SN enters the battlefield tapped unless you control a`(n)` `<subtype>` or a`(n)` `<subtype>`.
-   SN enters the battlefield tapped unless you control two or fewer other lands.
-   SN enters the battlefield with `<amount>` `<counter type>` counter`(s)` on it.
-   SN gets `<pt change>` for each `<choice>`
-   SN `[(gets <pt change>)|(and) has <ability>]` as long as `<condition>`
-   SN's power and toughness are each equal to the number of `<group>`
-   SN's power is equal to number of `<group>`
-   SN's toughness is equal to the number of `<group>`
-   When SN becomes the target of a spell or ability, sacrifice it.
-   When SN dies, `<effect>`
-   When SN enters the battlefield, `(if it was kicked,)` `<effect>`
-   When SN is put into a graveyard from anywhere, its owner shuffles his or her graveyard into his or her library.
-   When SN is put into a graveyard from anywhere, shuffle it into its owner's library.
-   When SN is put into a graveyard from the battlefield, `<effect>`
-   When SN leaves the battlefield, `<effect>`
-   When SN leaves the battlefield, each player return`(s)` all cards exiled with it to the battlefield under `[its|their]` owner`['s|s']` control.
-   When SN leaves the battlefield, each player return`(s)` the exiled card`(s)` to the battlefield under `[its|their]` owner`['s|s']` control.
-   When SN leaves the battlefield, each player returns to the battlefield all cards he or she owns exiled with SN.
-   When `<choice>` becomes the target of a`(n)` `[spell|ability]`, `<effect>`
-   When `<choice>` deals damage to you, `<effect>`
-   When `<choice>` deals combat damage to an opponent, `<effect>`
-   Whenever a`(n)` `<choice>` attacks or blocks, `<effect>`
-   Whenever a`(n)` `<choice>` attacks you, `<effect>`
-   Whenever a`(n)` `<choice>` becomes tapped, `<effect>`
-   Whenever a`(n)` `<choice>` blocks, `<effect>`
-   Whenever a`(n)` `(other)` `<choice>` dies, `<effect>`
-   Whenever a`(n)` `(other)` `<choice>` enters the battlefield `(under your control)`, `<effect>`
-   Whenever a`(n)` `(other)` `<choice>` is put into a graveyard from the battlefield, `<effect>`
-   Whenever a player casts a`(n)` `<choice>` spell, `<effect>`
-   Whenever a player draws a card, `<effect>`
-   Whenever an opponent draws a card, `<effect>`
-   Whenever another `<choice>` dies, `<effect>`
-   Whenever another `<choice>` enters the battlefield `(under your control)`, `<effect>`
-   Whenever another `<choice>` is put into a graveyard from the battlefield, `<effect>`
-   Whenever SN and at least two other creatures attack, `<effect>`
-   Whenever SN attacks or blocks, `<effect>`
-   Whenever SN attacks, `<effect>`
-   Whenever SN becomes blocked by a creature, SN gets `<pt change>` until end of turn.
-   Whenever SN becomes blocked, `<effect>`
-   Whenever SN becomes blocked, it gets `<pt change>` until end of turn.
-   Whenever SN becomes tapped, `<effect>`
-   Whenever SN becomes untapped, `<effect>`
-   Whenever SN blocks or becomes blocked, `<effect>`
-   Whenever SN blocks or becomes blocked by a `<choice>`, `<effect>`
-   Whenever SN blocks, `<effect>`
-   Whenever SN deals combat damage to a creature, put a +1/+1 counter on SN.
-   Whenever SN deals combat damage to a player `<effect>`
-   Whenever SN deals combat damage to a player, that player discards `<amount>` card(s) (at random).
-   Whenever SN deals damage to `[a player|an opponent]`, that `[player|opponent]` discards `<amount>` card`(s)`.
-   Whenever SN deals damage to a creature, put a +1/+1 counter on SN.
-   Whenever SN deals damage to an `[opponent|player]`, `<effect>`
-   Whenever SN or another `<choice>` dies, `<effect>`
-   Whenever SN or another `<choice>` enters the battlefield `(under your control)`, `<effect>`
-   Whenever SN or another `<choice>` is put into a graveyard from the battlefield, `<effect>`
-   Whenever SN or another `<choice>` leaves the battlefield, `<effect>`
-   Whenever you cast a spell that targets SN, `<effect>`
-   Whenever you cast a`(n)` `<choice>` spell, `<effect>`
-   Whenever you draw a card, `<effect>`
-   Whenever you scry, `<effect>`
-   You control enchanted `<choice>`
-   You may `(pay)` `<cost>` rather than pay SN's mana cost.

Effect Suffixes[](#Effect_Suffixes)
-----------------------------------

These can be added to the end of an effect to further limit when an activated ability may be activated.

-   Activate this ability `(only)``(if)` `<condition>`

