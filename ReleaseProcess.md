Release Process[](#Release_Process)
===================================

Magarena is released monthly, around the last weekend of the month. This page documents the process of releasing a new version of Magarena

Requirements[](#Requirements)
-----------------------------

-   has push access to https://github.com/magarena/magarena
-   has push access to https://github.com/magarena/magarena.github.io
-   permissions to post announcement on forum

Procedure[](#Procedure)
-----------------------

1. Write release notes for the new version in README.txt file

2. git tag <ver> <commit>

3. git push <remote> master --tags

4. Build release zips using "make zips"

5. Create a new release on github via https://github.com/magarena/magarena/releases/edit/<ver> and upload the zip files to the release page

6. Update version field in magarena.github.io/_config.yml and create a release post in magarena.github.io/_posts

7. Commit the push the new version of the website

8. Announce the release on forum as an announcement
