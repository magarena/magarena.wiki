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

[MagicAtBeginOfCombatTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicAtBeginOfCombatTrigger.java)

[MagicAtDrawTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicAtDrawTrigger.java)

[MagicAtEndOfCombatTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicAtEndOfCombatTrigger.java)

[MagicAtEndOfTurnTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicAtEndOfTurnTrigger.java)

[MagicAtUntapTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicAtUntapTrigger.java)

[MagicAtUpkeepTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicAtUpkeepTrigger.java)

[MagicAtYourUpkeepTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicAtYourUpkeepTrigger.java)

-   [MagicCumulativeUpkeepTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicCumulativeUpkeepTrigger.java)

[MagicEchoTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicEchoTrigger.java)

[MagicFadeVanishCounterTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicFadeVanishCounterTrigger.java)

Replacement Triggers

-   [MagicIfDamageWouldBeDealtTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicIfDamageWouldBeDealtTrigger.java)
-   [MagicIfLifeWouldChangeTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicIfLifeWouldChangeTrigger.java)
-   [MagicIfPlayerWouldLoseTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicIfPlayerWouldLoseTrigger.java)
-   [MagicWouldBeMovedTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWouldBeMovedTrigger.java)

Regular Triggers

[MagicCannotBeBlockedTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicCannotBeBlockedTrigger.java)

[MagicProtectionTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicProtectionTrigger.java)

[MagicWhenAttacksTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenAttacksTrigger.java)

[MagicAnnihilatorTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicAnnihilatorTrigger.java)

[MagicExaltedTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicExaltedTrigger.java)

[MagicBattalionTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicBattalionTrigger.java)

[MagicBattleCryTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicBattleCryTrigger.java)

[MagicWhenSelfAttacksTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenSelfAttacksTrigger.java)

-   [MagicDethroneTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicDethroneTrigger.java)

[MagicWhenAttacksUnblockedTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenAttacksUnblockedTrigger.java) - When a creature attacks and isn't blocked

[MagicWhenBecomesBlockedTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenBecomesBlockedTrigger.java)

-   [MagicBecomesBlockedPumpTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicBecomesBlockedPumpTrigger.java)
-   [MagicFlankingTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicFlankingTrigger.java)
-   [MagicRampageTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicRampageTrigger.java)
-   [MagicWhenSelfBecomesBlockedTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenSelfBecomesBlockedTrigger.java)

[MagicWhenBecomesStateTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenBecomesStateTrigger.java)

-   [MagicWhenBecomesMonstrousTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenBecomesMonstrousTrigger.java)

[MagicWhenBecomesTapped](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenBecomesTapped.java)

-   [MagicWhenSelfBecomesTapped](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenSelfBecomesTapped.java)

[MagicWhenBecomesUntapped](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenBecomesUntapped.java)

-   [MagicWhenSelfBecomesUntapped](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenSelfBecomesUntapped.java)

[MagicWhenBlocksTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenBlocksTrigger.java)

-   [MagicWhenBlocksOrBecomesBlockedTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenBlocksOrBecomesBlockedTrigger.java)
-   [MagicWhenBlocksPumpTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenBlocksPumpTrigger.java)
-   [MagicWhenSelfBlocksTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenSelfBlocksTrigger.java)

[MagicWhenClashTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenClashTrigger.java)

[MagicWhenComesIntoPlayTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenComesIntoPlayTrigger.java)

-   [MagicBloodthirstTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicBloodthirstTrigger.java)
-   [MagicChampionTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicChampionTrigger.java)
-   [MagicComesIntoPlayWithCounterTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicComesIntoPlayWithCounterTrigger.java)
-   [MagicDevourTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicDevourTrigger.java)
-   [MagicEntersDamageTargetTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicEntersDamageTargetTrigger.java)
-   [MagicLivingWeaponTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicLivingWeaponTrigger.java)
-   [MagicRavnicaLandTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicRavnicaLandTrigger.java)
-   [MagicTappedIntoPlayTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicTappedIntoPlayTrigger.java)
-   [MagicTappedIntoPlayUnlessTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicTappedIntoPlayUnlessTrigger.java)
-   [MagicTappedIntoPlayUnlessTwoTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicTappedIntoPlayUnlessTwoTrigger.java)
-   [MagicTributeTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicTributeTrigger.java)
-   [MagicUnleashTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicUnleashTrigger.java)

[MagicWhenCycleTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenCycleTrigger.java)

-   [MagicWhenOtherCycleTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenOtherCycleTrigger.java)

[MagicWhenDamageIsDealtTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenDamageIsDealtTrigger.java)

-   [MagicDamageGrowTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicDamageGrowTrigger.java)
-   [MagicSpecterTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicSpecterTrigger.java)
-   [MagicThiefTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicThiefTrigger.java)
-   [MagicWhenSelfCombatDamagePlayerTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenSelfCombatDamagePlayerTrigger.java) - When 'this permanent' deals combat damage to a player
-   [MagicWhenSelfDamagePlayerTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenSelfDamagePlayerTrigger.java)

[MagicWhenDrawnTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenDrawnTrigger.java)

-   [MagicMiracleTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicMiracleTrigger.java)

[MagicWhenLeavesPlayTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenLeavesPlayTrigger.java)

-   [MagicLeavesDamageTargetTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicLeavesDamageTargetTrigger.java)
-   [MagicLeavesGainLifeTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicLeavesGainLifeTrigger.java)
-   [MagicLeavesReturnExileTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicLeavesReturnExileTrigger.java)
-   [MagicWhenSelfLeavesPlayTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenSelfLeavesPlayTrigger.java)

[MagicWhenLifeIsGainedTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenLifeIsGainedTrigger.java)

[MagicWhenLifeIsLostTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenLifeIsLostTrigger.java)

[MagicWhenLoseControlTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenLoseControlTrigger.java)

[MagicWhenOtherComesIntoPlayTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenOtherComesIntoPlayTrigger.java)

-   [MagicLandfallTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicLandfallTrigger.java)

[MagicWhenOtherDiesTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenOtherDiesTrigger.java)

[MagicWhenDiesTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenDiesTrigger.java)

-   [MagicModularTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicModularTrigger.java)
-   [MagicPersistTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicPersistTrigger.java)
-   [MagicSoulshiftTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicSoulshiftTrigger.java)
-   [MagicUndyingTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicUndyingTrigger.java)

[MagicWhenOtherDrawnTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenOtherDrawnTrigger.java)

[MagicWhenOtherPutIntoGraveyardTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenOtherPutIntoGraveyardTrigger.java)

-   [MagicWhenDiscardedTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenDiscardedTrigger.java)

[MagicWhenOtherSpellIsCastTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenOtherSpellIsCastTrigger.java)

-   [MagicExtortTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicExtortTrigger.java)
-   [MagicProwessTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicProwessTrigger.java)
-   [MagicWhenYouCastSpiritOrArcaneTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenYouCastSpiritOrArcaneTrigger.java)

[MagicWhenPutIntoGraveyardTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenPutIntoGraveyardTrigger.java)

-   [MagicFromGraveyardToLibraryTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicFromGraveyardToLibraryTrigger.java)
-   [MagicMadnessTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicMadnessTrigger.java)

[MagicWhenSpellIsCastTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenSpellIsCastTrigger.java)

-   [MagicCascadeTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicCascadeTrigger.java)
-   [MagicReplicateTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicReplicateTrigger.java)
-   [MagicStormTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicStormTrigger.java)

[MagicWhenTargetedTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenTargetedTrigger.java)

[MagicWhenSelfTargetedTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenSelfTargetedTrigger.java)

-   [MagicHeroicTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicHeroicTrigger.java)

[MagicWhenTurnedFaceUpTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenTurnedFaceUpTrigger.java)

-   [MagicWhenSelfTurnedFaceUpTrigger](https://github.com/magarena/magarena/blob/master/src/magic/model/trigger/MagicWhenSelfTurnedFaceUpTrigger.java)

