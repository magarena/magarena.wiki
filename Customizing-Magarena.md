You can customize the following aspects of Magarena -
* [[Themes|Customizing-Magarena#themes]]
* [[Player avatars|Customizing-Magarena#avatars]]
* [[Decks|Customizing-Magarena#decks]]
* [[Cubes|Customizing-Magarena#cubes]]

## Themes
Themes let you change the look and feel of Magarena. This section describes the technical details of creating your own custom theme. For instructions on installing one of the many existing themes please see the [[Themes]] page.

Themes are located in the `<install>/Magarena/mods` folder. There are two ways to place a theme in the `mods` folder...

-   a theme folder with a name ending with **`_`theme**
-   a theme zip file with a filename ending with **`_`theme.zip**

The theme folder or zip file contains a file called `theme.properties` and any number of image files. The properties file contains all information about the theme. Check out one of the [existing themes](https://github.com/magarena/magarena/wiki/Themes#more-themes) to see an example.

### Configuration file
A theme is defined by its `theme.properties` file. All properties can be left out or have an empty value.
#### Textures
| property | description |
| -------- | ----------- |
| ~~`texture_logo`~~ | ~~image shown in photo gadget when user has no images~~ |
| `texture_background` | tileable background texture used for all screens except game screen |
| `texture_component` | tileable texture used for all components |
| `texture_battlefield` | texture used for for game screen background or battlefield zone |
| `texture_player` | texture used for game screen player zone |
| `texture_hand` | texture used for game screen hand zone |

#### Icons
| property | description |
| -------- | ----------- |
| `icon\_life` | player life icon |
| `icon\_prevent` | prevented damage for player icon |
| `icon\_poison` | poison counters icon |
| `icon\_land` | number of lands in play icon |
| `icon\_hand` | number of cards in hand icon |
| `icon\_library` | number of cards in library icon |
| `icon\_graveyard` | number of cards in graveyard icon |
| `icon\_message` | messages icon |
| `icon\_small\_battlefield` | small battlefield icon |
| `icon\_small\_combat` | small combat icon |
| `icon\_small\_stack` | small stack icon |
| `icon\_small\_hand` | small hand icon |
| `icon\_small\_graveyard` | small graveyard icon |
| `icon\_small\_exile` | small exile icon |

#### Ability Icons
<a href="http://www.slightlymagic.net/forum/download/file.php?id=20727&sid=dd1410f4c2a19c6eca06f39256ec635d&mode=view"><img border="0" alt="W3Schools" src="http://www.slightlymagic.net/forum/download/file.php?id=20727&sid=dd1410f4c2a19c6eca06f39256ec635d&mode=view" width="123" height="162"></a>

Ability icons are overlayed on card images during a game to indicate the abilities of the card. You can change the default icons displayed by specifying new icons via the `theme.properties` file. The maximum size of an ability icon is 26 x 26 pixels.

The current list of ability icons can be found in the [`AbilityIcon`](https://github.com/magarena/magarena/blob/master/src/magic/ui/theme/AbilityIcon.java) class. To override the default icon, add a property to `theme.properties`...

    icon_<ability>=<path to icon file>

where `<ability>` is the ability from the [`AbilityIcon`](https://github.com/magarena/magarena/blob/master/src/magic/ui/theme/AbilityIcon.java) class in lowercase.

Currently, the list of ability icons defined in the [`AbilityIcon`](https://github.com/magarena/magarena/blob/master/src/magic/ui/theme/AbilityIcon.java) class is very small. However, in theory you could have an icon for each ability defined in [`MagicAbility`](https://github.com/magarena/magarena/blob/master/src/magic/model/MagicAbility.java). If you want to add a new ability icon simply add a new enum for the appropriate [`MagicAbility`](https://github.com/magarena/magarena/blob/master/src/magic/model/MagicAbility.java) to [`AbilityIcon`](https://github.com/magarena/magarena/blob/master/src/magic/ui/theme/AbilityIcon.java) including a brief description on the mechanics of the ability (this will be displayed in a tooltip when the mouse cursor is moved over the icon).

The [Sky-blue theme](http://www.slightlymagic.net/forum/viewtopic.php?f=89&t=15039&p=157871) is an example of a theme which contains a new set of ability icons. Note how the icons have been grouped into a separate folder. 


#### Colors
Colors are either R,G,B or R,G,B,A with all color components in hexadecimal with range 00 to FF.

| property | description |
| -------- | ----------- |
| `color\_title\_foreground` | foreground color for title bars |
| `color\_title\_background` | background color for title bars |
| `color\_icon\_background` | background color for battlefield and combat icons (RGBA) |
| `color\_text\_foreground` | color for text |
| `color\_name\_foreground` | color for names |
| `color\_choice\_foreground` | color for choices |
| `color\_common\_foreground` | color for common cards |
| `color\_uncommon\_foreground` | color for uncommon cards |
| `color\_rare\_foreground` | color for rare cards |
| `option\_use\_overlay` | the default type of highlighting for the theme<br>_true_ : use overlay to highlight usable cards<br>_false_: use colored border to highlight usable cards |
| `color\_choice` | overlay color to mark regular choices (RGBA) |
| `color\_combat\_choice` | overlay color to mark combat choices (RGBA) |
| `color\_choice\_border` | border color to mark regular choices (RGBA) |
| `color\_combat\_choice\_border` | border color to mark combat choices (RGBA) |
| `color\_selected\_player` | color of border around player avatar |
| `color\_game\_border` | color of border between battlefield and other zones (RGBA) |
| `color\_viewer\_background` | background color of stack and permanents viewer (RGBA) |
| `color\_separator\_background` | background color for separator bars |

#### Values
| property | description |
| -------- | ----------- |
| `value\_spacing` | spacing in pixels between components |
| `value\_background\_stretch` | _0_ : tile background texture<br>_1_ : stretch background texture |
| `value\_game\_layout` | _1_ : one texture for entire game screen<br>_2_ : one shared texture for player and hand zone and one texture for battlefield zone<br>_3_ : different texture for each zone |
| `value\_game\_stretch` | bit flags<br>_+1_ : stretch battlefield zone texture instead of tile<br>_+2_ : stretch player zone texture instead of tile<br>_+4_ : stretch hand zone texture instead of tile |
| `value\_game\_offset` | offset in pixels between 3 zones |
| `value\_game\_border` | width of border between battlefield and other zones |
| `value\_popup\_opacity` | opacity of HQ card popups (0-100) |

Stretching preserves aspect ratio and might cut off a part of the image.

### Avatars
It is possible to define custom player avatars in a theme. All avatar image files must be placed into the avatars folder inside the theme folder or zip. The images must be square, can be transparent and should preferably be 120x120. In the theme properties the avatars are then defined as avatar\_1, ..., avatar\_20 with as value the avatar image filename inside the avatars folder. There should be preferably 20 avatars and no gaps in the numbering. See moon theme for an example of custom avatars.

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

