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