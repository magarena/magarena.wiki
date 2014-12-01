A new version of Magarena is released around the end of each month with an announcement and download links on the [main web-page](https://magarena.github.io/). If you would prefer to stay up-to-date on a more regular basis then daily builds can be downloaded from the [build server](https://buildhive.cloudbees.com/job/magarena/job/magarena/), the [[installation procedure|Getting-Started]] is the same as for the main release.

:warning: **Please do not extract the zip file into an existing Magarena folder**. Instead, unzip the file to a brand new folder and use the import dialog (see next section) to migrate existing data to the new version.

### Importing previous settings and preferences
If you have already installed a previous version of Magarena then you will want to retain your settings and preferences in a new version. This can be done using the Import dialog.

The import dialog is automatically displayed when you run a new version of Magarena the first time. You can also run it at any time from the Main Menu screen via the _Settings -> Import_ option.

When you click _Import_ you will be asked to select an existing Magarena folder and the import process will begin.

#### Card Images
You won't want to be downloading the card images each time you upgrade Magarena so your local image collection is also migrated when using import. Where you store these images can __add a few seconds or a few minutes__ to the import process. By default, card images are stored in `<install>/Magarena/cards` and `<install>/Magarena/tokens`. In this case when you run import the `cards` and `token` image directories will be __copied__ to the new installation of Magarena. Not only can this take a while you will also need an appropriate amount of free space on your hard drive, although once complete you can remove the existing installation to free up space.

__A better way of storing your images__ is to designate a common folder outside of any specific Magarena installation. To do this, open the preferences dialog and change the location of the Card Images Directory setting. If you have already downloaded images into an existing Magarena installation you should move the `cards` and `tokens` directories in `<install>/Magarena` to the new location. Now when you import it will simply copy the path to the images location instead of every single image. 

#### Low Quality Image Updater
As part of the import process you can optionally decide to check your existing collection of card images for low quality images and to download better quality images if available. __This can take a few minutes to run.__

