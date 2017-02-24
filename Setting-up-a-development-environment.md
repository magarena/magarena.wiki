## Dependencies
Please make sure the following are installed
* Java JDK 1.8 or greater.
* Git

## Get the source code
`git clone https://github.com/magarena/magarena.git`

## Netbeans
1. _File_ -> _New Project_.
2. Select _Java Project with Existing sources_.
3. Click _Next_.
4. _Project Name:_ magarena 
5. _Project Folder:_ select the folder you cloned the source code into.
6. Click _Next_.
7. Add the ``src`` and ``resources`` folders using _Add Folder_.
8. Click _Next_, then _Finish_.

This should load the project into the IDE but there will be loads of errors so lets fix that...

1. _Window_ -> _Files_.
2. Find ``build.xml`` in the project root and right-click to open a popup menu.
3. _Run Target_ -> _Other Targets_ -> _build_.

This should successfully build the project outside of the IDE using Ant. More importantly it will also download all the external libraries required by Magarena to the ``release\lib`` folder. To get rid of the errors create references to these libraries...

1. _File_ -> _Project properties_.
2. Select the _Libraries_ category.
3. Click on the _Add JAR/Folder_ button.
4. Select all the ``jar`` files in ``release\lib``, click _Open_.
5. Click _OK_.

This will trigger a re-scan of the project and all errors should disappear. Now you can run Magarena directly from the Netbeans IDE...

1. _Run_ -> _Run Project_.
2. Select _magic.MagicMain_ if asked to select the main class.

This will run Magarena but it will not show the splash dialog and will use non-optimal VM memory settings. Create Run configurations to fix this...

1. _File_ -> _Project properties_.
2. Select the _Run_ category.

Here are the parameters for the default configuration which replicates the release build and also a developer configuration which enables additional functionality not available in the normal release build.

#### Default Configuration
1. _Configuration_: `<default configuration>`
2. _Runtime Platform_: Project Platform
3. _Main Class_: magic.MagicMain
4. _VM Options_:  
`-DjarFile=dist\magarena-github.jar -Dmagarena.dir=release  -splash:resources\magic\data\textures\splash.jpg -Xmx512m`

#### Developer Configuration
1. _Configuration_: `DevMode`
2. _Runtime Platform_: Project Platform
3. _Main Class_: magic.MagicMain
4. _VM Options_:  
`-DjarFile=dist\magarena-github.jar -DdevMode=true -Dmagarena.dir=release -splash:resources\magic\data\textures\splash.jpg -ea -Xmx512m`

