Magic Triggers[](#Magic_Triggers)
=================================

Triggers with branches are referred to by those further down the branch.

For example:

> `MagicDethroneTrigger` refers to `MagicWhenSelfAttacksTrigger`, which refers to the `MagicWhenAttacksTrigger`.

Using a trigger closer to the top of the branch gives more control over the effects. In fact in the above example, `MagicDethroneTrigger` and `MagicWhenSelfAttacksTrigger` could both be replaced with the `MagicWhenAttacksTrigger`, using conditions to match either circumstance.

Many of the branched Triggers exist for the Natural Language Scripting, and would not normally be needed in a Groovy file, and may mean the card can be scripted instead. Use the Trigger that most closely reflects the trigger needed by the card.

Triggers will activate for each instance occurring during a game, regardless of whose turn it is:

-   Phase and Step triggers will also activate during an opponents turn.
-   `MagicWhenAttacksTrigger` will activate for each creature that attacks.

'Self' always refers to the permanent the trigger is on, and 'Other' is every permanent except the permanent the trigger is on.

List of Triggers[](#List_of_Triggers)
=====================================

Phase and Step triggers

[MagicAtBeginOfCombatTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicAtBeginOfCombatTrigger.java)

[MagicAtDrawTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicAtDrawTrigger.java)

[MagicAtEndOfCombatTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicAtEndOfCombatTrigger.java)

[MagicAtEndOfTurnTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicAtEndOfTurnTrigger.java)

[MagicAtUntapTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicAtUntapTrigger.java)

[MagicAtUpkeepTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicAtUpkeepTrigger.java)

[MagicAtYourUpkeepTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicAtYourUpkeepTrigger.java)

-   [MagicCumulativeUpkeepTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicCumulativeUpkeepTrigger.java)

[MagicEchoTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicEchoTrigger.java)

[MagicFadeVanishCounterTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicFadeVanishCounterTrigger.java)

Replacement Triggers

-   [MagicIfDamageWouldBeDealtTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicIfDamageWouldBeDealtTrigger.java)
-   [MagicIfLifeWouldChangeTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicIfLifeWouldChangeTrigger.java)
-   [MagicIfPlayerWouldLoseTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicIfPlayerWouldLoseTrigger.java)
-   [MagicWouldBeMovedTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWouldBeMovedTrigger.java)

Regular Triggers

[MagicCannotBeBlockedTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicCannotBeBlockedTrigger.java)

[MagicProtectionTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicProtectionTrigger.java)

[MagicWhenAttacksTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenAttacksTrigger.java)

[MagicAnnihilatorTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicAnnihilatorTrigger.java)

[MagicExaltedTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicExaltedTrigger.java)

[MagicBattalionTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicBattalionTrigger.java)

[MagicBattleCryTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicBattleCryTrigger.java)

[MagicWhenSelfAttacksTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenSelfAttacksTrigger.java)

-   [MagicDethroneTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicDethroneTrigger.java)

[MagicWhenAttacksUnblockedTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenAttacksUnblockedTrigger.java) - When a creature attacks and isn't blocked

[MagicWhenBecomesBlockedTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenBecomesBlockedTrigger.java)

-   [MagicBecomesBlockedPumpTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicBecomesBlockedPumpTrigger.java)
-   [MagicFlankingTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicFlankingTrigger.java)
-   [MagicRampageTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicRampageTrigger.java)
-   [MagicWhenSelfBecomesBlockedTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenSelfBecomesBlockedTrigger.java)

[MagicWhenBecomesStateTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenBecomesStateTrigger.java)

-   [MagicWhenBecomesMonstrousTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenBecomesMonstrousTrigger.java)

[MagicWhenBecomesTapped](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenBecomesTapped.java)

-   [MagicWhenSelfBecomesTapped](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenSelfBecomesTapped.java)

[MagicWhenBecomesUntapped](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenBecomesUntapped.java)

-   [MagicWhenSelfBecomesUntapped](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenSelfBecomesUntapped.java)

[MagicWhenBlocksTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenBlocksTrigger.java)

-   [MagicWhenBlocksOrBecomesBlockedTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenBlocksOrBecomesBlockedTrigger.java)
-   [MagicWhenBlocksPumpTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenBlocksPumpTrigger.java)
-   [MagicWhenSelfBlocksTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenSelfBlocksTrigger.java)

[MagicWhenClashTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenClashTrigger.java)

[MagicWhenComesIntoPlayTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenComesIntoPlayTrigger.java)

-   [MagicBloodthirstTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicBloodthirstTrigger.java)
-   [MagicChampionTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicChampionTrigger.java)
-   [MagicComesIntoPlayWithCounterTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicComesIntoPlayWithCounterTrigger.java)
-   [MagicDevourTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicDevourTrigger.java)
-   [MagicEntersDamageTargetTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicEntersDamageTargetTrigger.java)
-   [MagicLivingWeaponTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicLivingWeaponTrigger.java)
-   [MagicRavnicaLandTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicRavnicaLandTrigger.java)
-   [MagicTappedIntoPlayTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicTappedIntoPlayTrigger.java)
-   [MagicTappedIntoPlayUnlessTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicTappedIntoPlayUnlessTrigger.java)
-   [MagicTappedIntoPlayUnlessTwoTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicTappedIntoPlayUnlessTwoTrigger.java)
-   [MagicTributeTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicTributeTrigger.java)
-   [MagicUnleashTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicUnleashTrigger.java)

[MagicWhenCycleTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenCycleTrigger.java)

-   [MagicWhenOtherCycleTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenOtherCycleTrigger.java)

[MagicWhenDamageIsDealtTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenDamageIsDealtTrigger.java)

-   [MagicDamageGrowTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicDamageGrowTrigger.java)
-   [MagicSpecterTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicSpecterTrigger.java)
-   [MagicThiefTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicThiefTrigger.java)
-   [MagicWhenSelfCombatDamagePlayerTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenSelfCombatDamagePlayerTrigger.java) - When 'this permanent' deals combat damage to a player
-   [MagicWhenSelfDamagePlayerTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenSelfDamagePlayerTrigger.java)

[MagicWhenDrawnTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenDrawnTrigger.java)

-   [MagicMiracleTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicMiracleTrigger.java)

[MagicWhenLeavesPlayTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenLeavesPlayTrigger.java)

-   [MagicLeavesDamageTargetTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicLeavesDamageTargetTrigger.java)
-   [MagicLeavesGainLifeTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicLeavesGainLifeTrigger.java)
-   [MagicLeavesReturnExileTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicLeavesReturnExileTrigger.java)
-   [MagicWhenSelfLeavesPlayTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenSelfLeavesPlayTrigger.java)

[MagicWhenLifeIsGainedTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenLifeIsGainedTrigger.java)

[MagicWhenLifeIsLostTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenLifeIsLostTrigger.java)

[MagicWhenLoseControlTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenLoseControlTrigger.java)

[MagicWhenOtherComesIntoPlayTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenOtherComesIntoPlayTrigger.java)

-   [MagicLandfallTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicLandfallTrigger.java)

[MagicWhenOtherDiesTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenOtherDiesTrigger.java)

[MagicWhenDiesTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenDiesTrigger.java)

-   [MagicModularTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicModularTrigger.java)
-   [MagicPersistTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicPersistTrigger.java)
-   [MagicSoulshiftTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicSoulshiftTrigger.java)
-   [MagicUndyingTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicUndyingTrigger.java)

[MagicWhenOtherDrawnTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenOtherDrawnTrigger.java)

[MagicWhenOtherPutIntoGraveyardTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenOtherPutIntoGraveyardTrigger.java)

-   [MagicWhenDiscardedTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenDiscardedTrigger.java)

[MagicWhenOtherSpellIsCastTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenOtherSpellIsCastTrigger.java)

-   [MagicExtortTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicExtortTrigger.java)
-   [MagicProwessTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicProwessTrigger.java)
-   [MagicWhenYouCastSpiritOrArcaneTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenYouCastSpiritOrArcaneTrigger.java)

[MagicWhenPutIntoGraveyardTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenPutIntoGraveyardTrigger.java)

-   [MagicFromGraveyardToLibraryTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicFromGraveyardToLibraryTrigger.java)
-   [MagicMadnessTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicMadnessTrigger.java)

[MagicWhenSpellIsCastTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenSpellIsCastTrigger.java)

-   [MagicCascadeTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicCascadeTrigger.java)
-   [MagicReplicateTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicReplicateTrigger.java)
-   [MagicStormTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicStormTrigger.java)

[MagicWhenTargetedTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenTargetedTrigger.java)

[MagicWhenSelfTargetedTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenSelfTargetedTrigger.java)

-   [MagicHeroicTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicHeroicTrigger.java)

[MagicWhenTurnedFaceUpTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenTurnedFaceUpTrigger.java)

-   [MagicWhenSelfTurnedFaceUpTrigger](https://code.google.com/magarena/magarena/source/browse/src/magic/model/trigger/MagicWhenSelfTurnedFaceUpTrigger.java)

