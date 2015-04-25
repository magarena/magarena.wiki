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

2. Prepare repo
  * Update card values, format lists, and cubes
  * Remove added cards from scripts_missing folder
  * Build release zips using "make zips"

3. git tag [ver] [commit]; git push [remote] master --tags

4. Create a new release on github via https://github.com/magarena/magarena/releases/edit/[ver] and upload the zip files to the release page

5. Fix the labels using the correct-release-label rule from the Makefile

6. Update version field in magarena.github.io/_config.yml, create a release post in magarena.github.io/_posts, commit and push the changes

7. Announce the release on forum as an announcement
