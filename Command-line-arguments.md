See [CommandLineArgs](https://github.com/magarena/magarena/blob/master/src/magic/CommandLineArgs.java) class for a complete list of arguments that can be passed to Magarena via the command line.

``--ai1``, ``--ai2``

Sets the type of AI to use for player 1 and 2 respectively when running an AI vs AI game. If not specified then the default is [``MMABFAST``](https://github.com/magarena/magarena/blob/master/src/magic/ai/MagicAIImpl.java#L13). The various types of AI are defined in the [MagicAIImpl](https://github.com/magarena/magarena/blob/master/src/magic/ai/MagicAIImpl.java) class. For example, ``--ai1 MCTS`` sets player 1 to the monte carlo tree search AI.

``--deck1``, ``--deck2``

Sets the AI player's deck when running an AI vs AI game. If not specified then the default is a random 3-color deck of cards. The following values are currently recognized -

value | description
--- | ---
``@`` | selects a random deck from within the ``decks/`` folder, including ``firemind`` and ``prebuilt`` sub-folders.
``#`` | generates a random single color deck.
``##`` | generates a random two-color deck.
``###`` | generates a random three-color deck.
``{filename}`` | searches for a deck file with the specified name. The ``.dec`` file extension is optional. If the filename has spaces then enclose in double quotes. For example, ``--deck1 "modern.Soul sisters"``.

``--test {test class name}``

Runs a test class which sets up a game that can be used to test a specific gameplay mechanic. A complete list of these test classes can be found in the [``magic.test``](https://github.com/magarena/magarena/tree/master/src/magic/test) package. The name should be self explanatory or there may be more info inside the class. Just the class name should be used as the command line argument, eg. ``--test TestAura``.

``--fps``

Sets the desired frames-per-second for animations such as when playing cards from hand during a game. By default this is 25 fps but setting this to the same rate as your monitor can greatly improve the smoothness of animations (eg. ``--fps 60``).

``--headless``

Can be used to run non-UI AI vs AI games in a console, for example -
```
java -splash: -Xms512M -Xmx1024M -jar Magarena.jar --headless 
--ai1 MCTS --str1 8 --deck1 "legacy.Counter Slivers.dec" 
--ai2 VEGAS --str2 8 --deck2 @ 
--life 1 --games 3 --duels 3 --threads 4

=================== AI vs AI (headless) ====================
Threads : 4
Life : 1
Duels : 3
Games : 3
Using random seed 137951443840714
P1 : monte carlo tree search [8]
P2 : vegas [8]
============================================================
Duel 1 of 3
D1 : Firemind top decks  /  legacy.Counter Slivers
D2 : Prebuilt decks  /  Elves
------------------------------------------------------------
Game  Won  D1  D2  Duration
1     D1   1   0   61.23
2     D1   2   0   24.45
3     D1   3   0   81.87
============================================================
```

### Configuration

#### Windows
Create a shortcut of ``Magarena.exe`` then right click and open the properties dialog. In the Target field add one or more arguments to the end, after the exe.

#### Linux
Make a copy of ``Magarena.sh`` and open in a text editor. Add one or more arguments to the end of [this line](https://github.com/magarena/magarena/blob/master/release/Magarena.sh#L7). For example, the following will run an AI (VEGA) vs AI (MCTS) game where MCTS is limited to 6 seconds thinking time and the maximum cpu cores to use whilst thinking is 4 :-

```
exec java -Xms256M -Xmx512M -noverify -Dmagarena.dir=$magarena_dir -jar $magarena_jar --ai1 VEGAS --ai2 MCTS --str2 6 --threads 4
```

#### Netbeans
``File -> Project properties``. Select ``Run`` category. Choose configuration. Add one or more command line arguments to ``Arguments`` field.

### Additional JVM options using Magarena.exe

Launch4j makes it easier to run Magarena from Windows by creating ``Magarena.exe``. However, all JVM configuration details are compiled into the executable and cannot be changed directly. To pass additional or override the default JVM options create a new text file in the same directory as ``Magarena.exe`` and name it ``Magarena.l4j.ini``. The arguments should be separated with spaces or new lines, environment variable expansion is supported, for example:
```
# Launch4j runtime config
-Dswing.aatext=true
-Dsomevar="%SOMEVAR%"
-Xms512M
-Xmx1024M
``` 