Customizing Magarena[](#Customizing_Magarena)
=============================================

There are a number of customization options available for Magarena. All folders on this page are located in the main game folder (the folder you installed the game in to).

Images[](#Images)
-----------------

It is possible to modify some of the game images in the following image folders :

-   avatars : player avatars, must be 120x120
-   hqcards : high quality card images, preferably 312x445
-   tokens : token card images
-   images : you can either empty this folder or put your photo collection in here, which is shown in the game photo gadget during playing
-   symbols : mana and tap symbols

Decks[](#Decks)
---------------

Magarena supports loading and saving player decks in the decks folder. The deck files have as extension .dec and look as follows :

~~~~ {.prettyprint}
# some lands
4 Plains
4 Forest

# some spells
4 Watchwolf
4 Wilt-Leaf Cavaliers
4 Charging Troll
~~~~

Notice that user created deck files can have any number of cards. When the card name is not recognized, it will be ignored and an error message will list the unsupported cards. The custom card shuffler is however disabled when the amount of lands and spells is not equal to 16 and 24. To see other examples of deck files, just save a generated deck with Magarena. The easiest way to edit a deck is to use the build-in deck editor.

Cubes[](#Cubes)
---------------

It is possible to define custom card cubes next to the default cubes. To define a custom card cube, create a text file with a filename ending with **`_`cube.txt** in the mods folder. A cube file contains one card name per line for all cards in the cube. The [legacy](http://magarena.googlecode.com/hg/release/Magarena/mods/legacy_cube.txt) cube contains all cards. When creating a new duel, you can select the cube used to generate the decks.

Themes[](#Themes)
-----------------

Magarena provides the following default themes :

-   wood
-   granite
-   opal

It is however possible to create downloadable user themes. All themes can be found on the [download page](http://code.google.com/magarena/magarena/downloads/list). An overview of how they look can be found [here](/p/magarena/wiki/ThemesScreenshots). There are two ways to place a theme in the mods folder :

-   a theme folder with a name ending with **`_`theme**
-   a theme zip file with a filename ending with **`_`theme.zip**

The theme folder or zip file contain a file called **theme.properties** and any number of image files. The properties file contains all information about the theme. Check out one of the existing theme's contents to see an example. All properties can be left out or have an empty value.

### Avatars[](#Avatars)

It is possible to define custom player avatars in a theme. All avatar image files must be placed into the avatars folder inside the theme folder or zip. The images must be square, can be transparent and should preferably be 120x120. In the theme properties the avatars are then defined as avatar\_1, ..., avatar\_20 with as value the avatar image filename inside the avatars folder. There should be preferably 20 avatars and no gaps in the numbering. See moon theme for an example of custom avatars.

### Textures[](#Textures)

-   texture\_logo : image shown in photo gadget when user has no images
-   texture\_background : tileable background texture used for all screens except game screen
-   texture\_component : tileable texture used for all components
-   texture\_battlefield : texture used for for game screen background or battlefield zone
-   texture\_player : texture used for game screen player zone
-   texture\_hand : texture used for game screen hand zone

### Icons[](#Icons)

-   icon\_life : player life icon
-   icon\_prevent : prevented damage for player icon
-   icon\_poison : poison counters icon
-   icon\_land : number of lands in play icon
-   icon\_hand : number of cards in hand icon
-   icon\_library : number of cards in library icon
-   icon\_graveyard : number of cards in graveyard icon
-   icon\_message : messages icon
-   icon\_small\_battlefield : small battlefield icon
-   icon\_small\_combat : small combat icon
-   icon\_small\_stack : small stack icon
-   icon\_small\_hand : small hand icon
-   icon\_small\_graveyard : small graveyard icon
-   icon\_small\_exile : small exile icon

### Colors[](#Colors)

Colors are either R,G,B or R,G,B,A with all color components in hexadecimal with range 00 to FF.

color\_title\_foreground : foreground color for title bars

color\_title\_background : background color for title bars

color\_icon\_background : background color for battlefield and combat icons (RGBA)

color\_text\_foreground : color for text

color\_name\_foreground : color for names

color\_choice\_foreground : color for choices

color\_common\_foreground : color for common cards

color\_uncommon\_foreground : color for uncommon cards

color\_rare\_foreground : color for rare cards

option\_use\_overlay : the default type of highlighting for the theme

-   true : use overlay to highlight usable cards
-   false: use colored border to highlight usable cards

color\_choice : overlay color to mark regular choices (RGBA)

color\_combat\_choice : overlay color to mark combat choices (RGBA)

color\_choice\_border : border color to mark regular choices (RGBA)

color\_combat\_choice\_border : border color to mark combat choices (RGBA)

color\_selected\_player : color of border around player avatar

color\_game\_border : color of border between battlefield and other zones (RGBA)

color\_viewer\_background : background color of stack and permanents viewer (RGBA)

color\_separator\_background : background color for separator bars

### Values[](#Values)

value\_spacing : spacing in pixels between components

value\_background\_stretch :

-   0 : tile background texture
-   1 : stretch background texture

value\_game\_layout :

-   1 : one texture for entire game screen
-   2 : one shared texture for player and hand zone and one texture for battlefield zone
-   3 : different texture for each zone

value\_game\_stretch : bit flags

-   +1 : stretch battlefield zone texture instead of tile
-   +2 : stretch player zone texture instead of tile
-   +4 : stretch hand zone texture instead of tile

value\_game\_offset : offset in pixels between 3 zones

value\_game\_border : width of border between battlefield and other zones

value\_popup\_opacity : opacity of HQ card popups (0-100)

Stretching preserves aspect ratio and might cut off a part of the image.
