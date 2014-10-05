Release Process[](#Release_Process)
===================================

Magarena is released monthly, around the last weekend of the month. This page documents the process of releasing a new version of Magarena

Requirements[](#Requirements)
-----------------------------

-   knows the special URL that triggers the build on Jenkins
-   permissions to add new downloads/update home page on google code
-   permissions to post announcement on forum

Procedure[](#Procedure)
-----------------------

Write release announcement in README.txt file

Update [SandBoxForHomePage](/magarena/magarena/wiki/SandBoxForHomePage) wiki page with release announcement (copy from README.txt)

Update links to download the release on [SandBoxForHomePage](/magarena/magarena/wiki/SandBoxForHomePage)

Build release zips using "make zips"

Add a release tag to the github mirror

1.  git tag

        <ver>

        <commit>

2.  git push

        <remote>

    master --tags

Upload the zip files to the release page [https://github.com/magarena/magarena/releases/tag/](https://github.com/magarena/magarena/releases/tag/)

    <ver>

Copy content of [SandBoxForHomePage](/magarena/magarena/wiki/SandBoxForHomePage) to the home page (under Administer tab, click on project summary)

Move the previous release announcement to [ArchivedUpdates](/magarena/magarena/wiki/ArchivedUpdates)

Announce the release on forum as an announcement
