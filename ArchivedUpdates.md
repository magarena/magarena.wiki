Archived Updates[](#Archived_Updates)
=====================================

### 30th August 2014: 1.53 released[](#30th_August_2014:_1.53_released)

This release extends the card script to support more rules text, notably transform cards, flips cards, and the morph mechanic. There are 673 new cards added this release thanks to the work of all the card contributors.

You can now download images for unimplemented cards from the download images dialog and upgrade low quality images to high quality ones during the import process.

### 27th July 2014: 1.52 released[](#27th_July_2014:_1.52_released)

This release adds a new deck chooser that makes it easier to select from the set of prebuilt decks. The card script has also been upgraded to support Channel, Bloodrush, and Madness. There are a total of 261 new cards, many of which are from the M15 core set.

### 30th June 2014: 1.51 released[](#30th_June_2014:_1.51_released)

Every wondered how cards are implemented in Magarena? You can now view the implementation of every card from the card explorer by double-clicking on the card. In addition, this release includes 11 bug fixes and 285 new cards.

### 31th May 2014: 1.50 released[](#31th_May_2014:_1.50_released)

An experimental animation system is included in this release that shows the full size image of the card when it is played by the AI. It is off by default, you can enable it from Settings -\> Preferences -\> Gameplay. More abilities can be scripted directly without Groovy code, such as condition gaining/granting of abilities.

### 27th April 2014: 1.49 released[](#27th_April_2014:_1.49_released)

This release includes 476 new cards and adds support for casting and activating cards from the graveyard. We have also greatly expanded our card scripting and edited many of the existing card scripts to use the original rules text. In addition, you can now import various user generated data as well as download images from a previous install of Magarena.

### 30th March 2014: 1.48 released[](#30th_March_2014:_1.48_released)

The Monte Carlo Tree Search AI can now take advantage of multiple cores to improve its performance, just like the Minimax and Vegas AI. In addition, you can now select player profiles for both human and AI player when starting a new duel. Lastly, we've converted our card script syntax to more closely match the actual rules text.

### 23th February 2014: 1.47 released[](#23th_February_2014:_1.47_released)

On the last day of Pro Tour Born of the Gods, we bring you Magarena 1.47. Before this release, most counters were implemented as charge counters. This release adds support for all counter types to increase our adherence to the game rules. We fixed 18 bugs, added four theme decks and 396 new cards.

### 26th January 2014: 1.46 released[](#26th_January_2014:_1.46_released)

This release includes a new card view that shows all cards in a particular zone at their full resolution. In particular, this view is automatically used during mulligan to make it easier to see all the cards in your hand. We also fixed 11 bugs and added 308 new cards.

### 31st December 2013: 1.45 released[](#31st_December_2013:_1.45_released)

Major changes in this release includes a complete UI revamp to present a simpler, more focused game-like UI, improvements to the card script, and 802 new cards.

### 30th November 2013: 1.44 released[](#30th_November_2013:_1.44_released)

Many users have expressed difficulty in following what is going on in a game. This release includes a number of UI improvements to address this issue. In particular, the message log is always visible in the area above the stack to make it easier to see the last few actions.

The card script has been updated to allow more cards to be expressed in card script without any Groovy code. For this release, our awesome scripters put together 340 new cards.

### 27th Octover 2013: 1.43 released[](#27th_Octover_2013:_1.43_released)

A major feature of this release is support for scripting activated abilities in card script. Many cards which used to require Groovy code are now completely implemented in the card script.

In addition, this release includes 226 new cards, 15 premade decks, 7 bug fixes, and UI improvements.

### 1st Octover 2013: 1.42 Mac bundle released[](#1st_Octover_2013:_1.42_Mac_bundle_released)

1.42 Mac release is now available, requires Java SE 7 JDK.

### 29th September 2013: 1.42 released[](#29th_September_2013:_1.42_released)

Starting from 1.42, Magarena will require the Java 7 instead of Java 6. The Mac release for 1.42 is not available yet as we have not had the chance to test it.

The release fixed 11 bugs, added/updated 53 premade decks, and includes 88 new cards.

### 31th August 2013: 1.41 released[](#31th_August_2013:_1.41_released)

We've broken the record for the number of contributors in a single release yet again! Thanks to [Project Firemind](http://firemind.ch), submitting new cards is easier than ever.

The most often request mechanic of searching your library is now supported. In this release, you'll find a cycle of lands cards for improved mana fixing. In addition, simple "Lord" type effects can now be expressed in the card script without the need to provide a Groovy script.

### 27th July 2013: 1.40 released[](#27th_July_2013:_1.40_released)

This month's release is brought to you by the greatest number of contributors so far. Together, we've fixed 18 bugs, added 92 cards and 13 themes.

The card script has been extended to support more abilities and it is now possible for continuous effects to have permanents gain activated/triggered abilities.

### 30th June 2013: 1.39 released[](#30th_June_2013:_1.39_released)

The release includes 7 bug fixes, 1 premade deck, and 69 new cards. The game engine has been updated to enforce the new Planeswalker and Legendary uniqueness rule that will take effect on July 13.

We have completed conversion of all cards to use Groovy code. Cards are dynamically loaded from files in the Magarena/scripts folder. Changes to files in this folder will take effect when you reload the program.

### 25th May 2013: 1.38 released[](#25th_May_2013:_1.38_released)

This release includes 8 premade decks and 119 cards. More cards have been converted from compiled card code to the dynamically loaded groovy code. On the forum, we started a series of [posts](http://www.slightlymagic.net/forum/viewtopic.php?f=82&t=10323) showing how you can help add more cards to the game.

### 27th Apr 2013: 1.37 released[](#27th_Apr_2013:_1.37_released)

This release includes two new AIs, a honest Monte Carlo Tree Search AI and a cheating Vegas AI. We have been experimenting with an honest Monte Carlo Tree Search AI for a while but its performance was rather poor. The breakthrough was to use a random selection of the opponent's library as the opponent's hand during the random playout phase of the AI.

We [benchmarked](https://code.google.com/magarena/magarena/wiki/AIComparison) all current AIs. The strongest is the cheating version of the Monte Carlo Tree Search AI at level 8. Surprisingly, the honest version at level 8 is the second strongest, outperforming even the cheating Minimax AI at level 8.

### 29th Mar 2013: 1.36 released[](#29th_Mar_2013:_1.36_released)

This release adds support for the Planeswalker card type and includes 13 Planeswalkers. For those who are curious about what the AI is thinking about, it is now possible to peak at the AI's hand using the "s" (switch view) keyboard shortcut. The Minimax AI has been modified to use no more than "AI level" seconds for each decision, a feature borrowed from the Monte Carlo Tree Search AI.

### 23rd Feb 2013: 1.35 released[](#23rd_Feb_2013:_1.35_released)

This release fixed six bugs and added 94 cards, many from the recent set. A major new feature is the support for multiple activated abilities while a card is in hand, making it possible to implement mechanics such as cycling, bloodrush, and overload.

A number of cards which used to be built into the binary was converted to use Groovy script to provide more examples of Groovy scripting in the Magarena/scripts folder.

### 26th Jan 2013: 1.34 released[](#26th_Jan_2013:_1.34_released)

This release fixed seven bugs and added 93 cards. A major feature of 1.34 is the support for using Groovy to add card specific code. Before this, it was necessary to put out a new release whenever new card specific code is added. With the new Groovy support, new card specific code can be added by putting the .groovy file in the scripts folder without any modifications to the program.

### 30th Dec 2012: 1.33 released[](#30th_Dec_2012:_1.33_released)

This is the last release of Magarena for 2012. Enjoy the 217 new cards and bug fixes. See you in 2013 for the January release!

### 30th Nov 2012: 1.32 released[](#30th_Nov_2012:_1.32_released)

This release fixed seven bugs and added three cards. More importantly, we've started to work on a parser for rules text. This will allow us to extend the card scripting support by allowing the actual rules text to be used in the card script.

### 31st Oct 2012: 1.31 released[](#31st_Oct_2012:_1.31_released)

On the 31st October, we bring you Magarena 1.31. This release includes 131 cards, bug fixes, and improvements to the card script.

### 30th Sept 2012: 1.30 released[](#30th_Sept_2012:_1.30_released)

This is weekend is not only the prerelease for Return to Ravnica but also the release of Magarena 1.30. This release includes 88 cards, bug fixes, and card script support for scripting instants and sorceries.

### 25th Aug 2012: 1.29 released[](#25th_Aug_2012:_1.29_released)

The August release is upon us. This release adds 41 premade decks, 228 cards, most of which were contributed by community members. Thanks to all who submitted card scripts.

### 29th July 2012: 1.28 released[](#29th_July_2012:_1.28_released)

This release adds fourteen premade decks,

     BG_Sniper_40.dec, BU_Gluttony_40.dec, BU_Gluttony_60.dec,
     BU_Mind_Mangler_40.dec, BU_Mind_Mangler_60.dec, BU_Nightmare_Control_40.dec,
     GW_Samurai_40.dec, RB_Vampire_Count_40.dec, RG_Rush_40.dec, RW_Flash_40.dec,
     RW_Holy_Fire_40.dec, Rainbow_Dragonlord_60.dec, Relentless_Rats.dec,
     WB_Spirit_Tokens_40.dec, W_Holy_Arms_40.dec
     

fourteen new cards,

     Badlands, Bayou, Goblin King, Granite Gargoyle, Plateau, Roc of Kher Ridges,
     Savannah, Scrubland, Scryb Sprites, Tropical Island, Tundra, Underground Sea,
     Volcanic Island, Wall of Fire
     

and fixed the following bugs

-   Jungle Troll not considered red
-   Ulvenwald Bear's was using Festerhide Boar's ability
-   Nibilis of the Breath's ability cost {U} not {W}
-   Havengul Vampire gets -1/-1 instead of +1/+1
-   Malignus' power and toughness computed wrongly

The color property in the card script is now derived from the cost if it is not specified.

### 1st July 2012: 1.27 released[](#1st_July_2012:_1.27_released)

This release adds three premade decks, 157 new cards, and improvements to the [card script](https://code.google.com/magarena/magarena/wiki/ImplementingCards). Under the hood, there is a major change to the way continous effects are applied to permanents.

### 26th May 2012: 1.26 released[](#26th_May_2012:_1.26_released)

It is the last weekend of May and time for another release of Magarena. This release adds four new premade decks, 47 new cards, and a bunch of bug fixes. For more details, check out the [changelog](http://code.google.com/magarena/magarena/source/browse/release/README.txt#55).

Look forward to hearing your feedback on our [forum](http://www.slightlymagic.net/forum/viewforum.php?f=82) and [issues page](https://code.google.com/magarena/magarena/issues/list).

### 29th April March 2012: 1.25 released[](#29th_April_March_2012:_1.25_released)

1.25 marks the twelfth release of Magarena on this site, the first release was 1.14 back in 28th May 2011. Since then we've had one release on the last week of each month.

April is a slow month for Magarena. We fixed two bugs, improved the Linux launch script thanks to a user suggestion, and improved the Minimax AI.

### 31st March 2012: 1.24 released[](#31st_March_2012:_1.24_released)

We are proud to bring you a new release of Magarena on Earth Day. This release adds support for mulligan and handling of last known information. We've also added some additional keywords to our card script that lets us script most Auras. This release includes 153 new cards and 2 new custom decks.

### 25th February 2012: 1.23 released[](#25th_February_2012:_1.23_released)

Time for a new release of Magarena :) We are now building releases of Magarena using [CloudBees](http://www.cloudbees.com/foss)' DEV@cloud platform, 1.22 was the first release built via Jenkin hosted on DEV@cloud.

The game now show counters for every permanent, not just for creatures, and displays the number of +1/+1 and -1/-1 counters. Thanks to the bug reports, we have fixed the behavior of many cards so that they behave according to the rules. We've also added 42 new cards and 8 new custom decks.

### 28th January 2012: 1.22 released[](#28th_January_2012:_1.22_released)

End of the month and a new release as usual. This release fixed a handful of bugs, adds an option that hopefully makes using the game on a touchscreen easier and adds 17 new decks for you to play around with. There's a known bug ([ issue 112 ](/magarena/magarena/issues/detail?id=112 "aether vial's and Legacy's Allure abilities missing") - AEther Vial's and Legacy's Allure's abilities don't work) that we hope to fix soon. A list of all changes can be found in the [Change Log](http://code.google.com/p/magarena/source/browse/release/README.txt?r=bda15422a9e6#55).

### 26th December 2011: 1.21 released[](#26th_December_2011:_1.21_released)

Happy Boxing Day, our little present to you today is version 1.21 of Magarena. This is the last release for 2011. 2011 has been a great year for Magarena, we've made one release on the last week of every month since May. May Magarena continue to evolve and grow in 2012. Happy holidays and have a wonderful new year.

The following lists the changes found in 1.21:

fixed: Scion of Oona is colorless

fixed: Ruham of the Fomori is colorless

fixed: Volcanic Hammer is an instant instead of a sorcery

fixed: Pulse of the Fields is a sorcery instead of an instant

fixed: Gemstone Mine doesn't remove a counter when tapped for mana

fixed: Woodland Sleuth's Morbid ability triggers even if no creatures died this turn

fixed: Joraga Warcaller

fixed: animated permanents don't lose temporary buffs at end of turn

fixed: cards that deal damage when they enter or leave play can show a wrong description

fixed: echo costs interact with each other and therefor can be wrong

fixed: Roughshod Mentor doesn't give trample to itself

fixed: cards that have their payback cost payed return to hand instead of graveyard when there was no legal target

fixed: Righteousness has the picture of Giant Growth

added zachsoulsister deck

added feather and gold counters to be shown in image mode

added number of cards to cube names in combobox

enabled the option to save a deck between matches

added shortcut keys for Yes and No buttons

added confirmation dialog on exit

added basic historical overview

added Online Documentation item to Help menu

added the following cards:

-   Blighted Agent
-   Charging Bandits
-   Charging Paladin
-   Corrupted Resolve
-   Deadly Grub
-   Untamed Might
-   Vapor Snag

### 26th November 2011: 1.20b released[](#26th_November_2011:_1.20b_released)

This is a bug fix release for 1.20.

-   fixed: creatures with scripted abilities were getting the wrong ones due to an engine bug
-   fixed: Vivid land loses counter even when tapping for the right mana
-   fixed: description of Searing Touch says it deals 3 damage when it should be only 1 damage
-   fixed: opening the Keywords/Readme screen would cause keyboard shortcuts to stop working

Documentation on card script can be found at [ImplementingCards](/magarena/magarena/wiki/ImplementingCards)

### 26th November 2011: Critical bug with card abilities found[](#26th_November_2011:_Critical_bug_with_card_abilities_found)

A critical bug with the way abilities are implemented as been found. Release 1.20 has been deprecated and we are working on a fix. This bug is caused by the recent change to support additional abilities in the engine that violated an earlier assumption on the maximum number of abilities. Our apologies for the oversight.

Thanks to Aswan jaguar, jeffwadsworth, and Suislide2k1 for reporting the bug.

### 25th November 2011: 1.20 released[](#25th_November_2011:_1.20_released)

On this Black Friday, the dev team (beholder, melvin, and wait321) brings you a new release of Magarena. This release fixed a number of errors in the cards, added 154 new cards, and moved card scripts to data folder.

Intrepid users can now add simple cards by writing their own card script, putting the file in the Magarena/scripts folder and restarting the program. Many cards still require writing custom Java code but we hope to make more cards scriptable in the future. Documentation about the card script with be posted shortly.

### 28th October 2011: 1.19 released[](#28th_October_2011:_1.19_released)

This release is brought to you by beholder, melvin, and wait321. There are lots of bug fixes, 541 new cards based on several new mechanics, and an enchanced minimax AI. Thanks to missalexis, we now have a Mac specific download. -- melvin

### 25th September 2011: Bug with Pacifism fixed, old updates archived, added screenshots[](#25th_September_2011:_Bug_with_Pacifism_fixed,_old_updates_archiv)

A creature enchanged with Pacifism could still attack due to a bug in the way the game state is copied for the AI. This has been fixed in the developer build.

Updates before 1.18 has been archived at [ArchivedUpdates](/magarena/magarena/wiki/ArchivedUpdates).

Added a screenshots section to the home page and a Screenshots wiki page. -- melvin

### 23th September 2011: 1.18 released[](#23th_September_2011:_1.18_released)

Version 1.18 is released! This release is brought to you by beholder, melvin, and wait321. We have a ton of new cards, bug fixes, and major changed under the hood. Details in the [README](http://code.google.com/magarena/magarena/source/browse/release/README.txt?r=86e14708b248b85ee8709c3467e5e10151f016e4). -- melvin

### 13th September 2011: Noble Hierarch's missing mana ability fixed[](#13th_September_2011:_Noble_Hierarch's_missing_mana_ability)

Many thanks to all who took the time to report this bug. It has been fixed and will be released as part of 1.18, sometime towards the end of the month. -- melvin

### 29th August 2011: 1.17b released[](#29th_August_2011:_1.17b_released)

This is a bug fix release to patch a critical bug in the sound system. There is a bug in 1.17 that caused the game to crash whenever a sound effect is played, this has been fixed. Thanks to Huggybaby's bug report on the forum.

We have also added a crash log to the game. Whenever the game crashes, it will write some logging data to Magarena/crash.log. Please send us this file when reporting game crashes.

As a small bonus, there are about 30+ new cards in this bug fix release.

See [README](http://code.google.com/magarena/magarena/source/browse/release/README.txt?r=22f9948d325bcf1a2486346ae5cf8460e9b0f91d) for the full changelog. -- melvin

### 26th August 2011: 1.17 released[](#26th_August_2011:_1.17_released)

A new release in time for the weekend :) This release is brought to you by beholder and melvin.

Thanks to the efforts of beholder, a number of cards was added, bringing the total number of cards supported by Magarena to 945. A number of significant issues have also been fixed. For more details, please refer to the [README](http://code.google.com/magarena/magarena/source/browse/release/README.txt?r=e26685c39167396eaf778fe11cc1a7998f258895) -- melvin

### 22nd August 2011: Working Mac startup script[](#22nd_August_2011:_Working_Mac_startup_script)

Thanks to johncpatterson from the forum, we now have a proper working Mac startup script for launching Magarena.

You can download the script from [http://magarena.googlecode.com/files/Magarena.command.1338.zip](http://magarena.googlecode.com/files/Magarena.command.1338.zip)

Just unzip and put it into your Magarena folder, overwriting the old script. With this new script, you can launch Magarena by double clicking the script in the GUI. You can also add it as a shortcut to the dock. -- melvin

### 27th July 2011: 1.16b released[](#27th_July_2011:_1.16b_released)

Many thanks to those who have tried the 1.16 release and provided feedback via the forum. Version 1.16b resolves a couple of show stopping bugs. If you have earlier downloaded 1.16, please update to 1.16b. Sorry for the inconvenience. -- melvin

### 25th July 2011: 1.16 released[](#25th_July_2011:_1.16_released)

Time of the month for another release of Magarena. In version 1.16, the GUI should be much more responsive when playing against the computationally intensive Monte Carlo AI and you can now play against a variant of the Minimax AI that cheats. See the [README](http://code.google.com/magarena/magarena/source/browse/release/README.txt?r=1b3212f2195cbf7aed652561dc7f6d173daa8054) file for a more detailed changelog. -- melvin

### 21st June 2011: 1.15 released[](#21st_June_2011:_1.15_released)

Version 1.15 is available for download. Enjoy. -- melvin

### 20th June 2011: Status of 1.15[](#20th_June_2011:_Status_of_1.15)

Update: The download for 1.15 has been taken down as I have not gotten permission for a new component of the program. Not to worry, version 1.15 will be available once that is resolved.

Version 1.15 is released coming soon. There are 14 new cards and the cards have been reorganized into standard, extended, legacy cubes and all (vintage) cubes.

1.15 includes two core engine changes to the combat damage phase and state-based actions to fix two long standing issues ([issue 7](http://code.google.com/magarena/magarena/issues/detail?id=7&can=1), [issue 11](http://code.google.com/p/magarena/issues/detail?id=11&can=1)). The game also tries to skip certain steps more intelligently so there is less clicking to pass priorirty.

For more details, please read the [README](http://code.google.com/magarena/magarena/source/browse/release/README.txt?r=6d382971bc56c24015f32e004a1b20ed01a2ff50) file -- melvin

### 30th May 2011: 1.14a released[](#30th_May_2011:_1.14a_released)

Release 1.14a is a small bug fix update that fixes two small bugs reported by ubeefx.

-   added the missing sounds folder
-   added "hexproof" to list of keywords on help page.

-- melvin

### 28th May 2011: 1.14 released[](#28th_May_2011:_1.14_released)

Magarena 1.14 is released! There is only one new card in this release but there are various enhancements and bug fixes. All the improvements made by ubeefx in the limited editions are included in this release. Note that Magarena now defaults to "portable mode" where it stores its data files in a folder named "Magarena" that is created together with the executable when you unzip the archive. -- melvin

### 21st May 2011: First post[](#21st_May_2011:_First_post)

The mercurial repository is up and issues have been migrated over from the original site.

**Developers wanted!** If you play Magic: The Gathering, know how to program in Java, and want to contribute to making this a better game, [join our mailing list](http://groups.google.com/group/magarena/subscribe) and make a posting . Or simply make a [server side clone](http://code.google.com/magarena/magarena/source/clones) of the repository and start hacking. -- melvin
