A new version of Magarena is released around the end of each month with an announcement and download links on the [main web-page](https://magarena.github.io/). If you would prefer to stay up-to-date on a more regular basis then daily build zip files can be downloaded from the [build server](https://buildhive.cloudbees.com/job/magarena/job/magarena/), the [[installation procedure|Getting-Started]] is the same as for the main release.

:warning: **Please do not extract the zip file into an existing Magarena folder**.  
Unzip the file to a brand new folder and use the import dialog (see next section) to migrate existing data to the new version.

### Importing previous settings and preferences
If you have already installed a previous version of Magarena you can import your settings and preferences into the new version during startup via the import dialog. The import dialog is automatically displayed when you run a new version of Magarena the first time. You can also run it at any time from the Main Menu screen via the _Settings -> Reset & Restart_ option.

#### Card Images
Your local image collection is also migrated when using import. By default, card images are stored in `<install>/Magarena/cards` and `<install>/Magarena/tokens` and these folders will be moved to the same folder structure in the new installation. If you have designated a folder "outside" of a Magarena to store images then the directory path will be copied instead.