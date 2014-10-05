In this documentation I will describe how to set up the Eclipse IDE (current version – Indigo) using the MercurialEclipse plugin version control system to checkout a copy of the Magarena repository, clone the repository and import it as a project into Eclipse. This documentation will hopefully help new developers who are not familiar with Eclipse to quickly get started in setting up the development environment and working on the project.

Firstly, we need to checkout a copy of the project repository from [http://code.google.com/magarena/magarena/source/checkout](http://code.google.com/p/magarena/source/checkout) and then clone the repository. In order to do this we need to download and install a plugin from within Eclipse called MercurialEclipse which is a version control system - it allows us to clone the repository for the project, keep track of latest versions of the stable releases, checking out and making changes to the project source code.

First we need to load up the Eclipse IDE, and then select Help -\> Eclipse Market Place. The Eclipse Market Place allows us to search for and download any Eclipse compatible plugin, and in this case, we are going to download the MercurialEclipse plugin. Another way of downloading this plugin is to download it directly from the website [http://www.javaforge.com/project/HGE](http://www.javaforge.com/project/HGE).

![](http://wiki.magarena.googlecode.com/hg/screenshots/MercurialEclipse%20plugin.jpg)

Once MercurialEclipse has been downloaded and installed, in Eclipse select File -\> Import. You should now see the Mercurial import source, select the option "Clone Existing Mercurial Repository".

![](http://wiki.magarena.googlecode.com/hg/screenshots/Clone%20Mercurial%20Repository.jpg)

For the Repository location, enter the URL [https://code.google.com/magarena/magarena/](https://code.google.com/p/magarena/) in the URL box.

![](http://wiki.magarena.googlecode.com/hg/screenshots/Repository%20location.jpg)

You may also want to change the parent directory or the clone directory name to your liking. After all that is done, click Finish and the cloned repository will appear in Eclipse. Read about how to compile the source code on the [Building a running application](http://code.google.com/magarena/magarena/wiki/BuildRunningApplication) page.
