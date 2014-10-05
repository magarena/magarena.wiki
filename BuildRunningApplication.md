See the documentation for [cloning the repository](http://code.google.com/magarena/magarena/wiki/CloningRepository) before reading this guide.

In order to build the package, we need to use the build.xml file provided, this tells the system how to build and compile the source code. Right click on build.xml, select Run As -\> Ant build.

![](http://wiki.magarena.googlecode.com/hg/screenshots/Building%20Package%20using%20Ant%20tool.jpg)

![](http://wiki.magarena.googlecode.com/hg/screenshots/Build%20Successful.jpg)

If everything was successful then a new “build” directory will be created in the Package Explorer and an executable Magarena.jar file will appear in the “release” directory. Double click on Magarena.jar to launch the application.

If the Ant build fails because it can not find the javac compiler, make sure that tools.jar is added to the Ant’s classpath. You can add items to Ant’s classpath from the Ant \> Runtime preference page.
