A new version is released at the end of each month via an announcement in the [forum](http://www.slightlymagic.net/forum/viewforum.php?f=82). The next expected release date can be found in the README.txt file which can be viewed using the *Main Menu -\> Help -\> README* option.

If you would prefer to stay up-to-date on a more regular basis then daily builds can be downloaded from the [build server](https://buildhive.cloudbees.com/job/magarena/job/magarena/). The installation procedure is the same as for the main release.

###Updating from an earlier version
**Please do not extract the zip file into the existing folder**. Instead, unzip the file to a brand new folder and use the Import function to migrate existing data to the new version.

###What's New
Please refer to the new version forum announcement or click on *Help -\> README* from Magarena's Main Menu to see what has changed since the last release.

### Importing previous settings and preferences
If you have already installed a previous version of Magarena then you will want to retain your settings and preferences in a new version. This can be done using the Import dialog.

The import dialog is automatically displayed when you run a new version of Magarena the first time. You can also run it at any time from the Main Menu screen via the _Settings -> Import_ option.

When you click _Import_, you will be asked to select an existing Magarena folder and the import process will begin.

#### Cards Images
Your collection of card images is also migrated when using import. Where you store these images can __add a few seconds or a few minutes__ to the import process. By default, card images are stored in the `<install>/Magararena` folder. In this case, when you run import the images will be __copied__ to the new installation of Magarena - not only can this take a while, but you will need an appropriate amount of free space on your hard drive, although once complete, you can remove the existing installation to free up space.

A better way of storing your images is to designate a common folder outside of any specific Magarena installation. To do this, open the preferences dialog and change the location of the Card Images Directory setting. If you have already downloaded images into an existing Magarena installation, you will need to move the `<install>/Magarena/cards` and `<install>/Magarena/tokens` folders to the new location. Now when you import, it will simply copy the path to the images location instead of every single image. 

#### Low Quality Image Updater
As part of the import process you can optionally decide to check your existing collection of card images for low quality images and to download better quality images if available. __This can take a few minutes to run.__

