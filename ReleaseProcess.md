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

1. Create a release branch to perform release work so as not block work on master

2. Write release notes for the new version in README.txt file

3. Prepare repo
  * Update card values, format lists, and cubes
  * Remove added cards from scripts_missing folder
  * Build release zips using "make zips"

4. git tag [ver] [commit]; git push [remote] master --tags

5. Create a new release on github via https://github.com/magarena/magarena/releases/edit/[ver] and upload the zip files to the release page

6. Fix the labels using the correct-release-label rule from the Makefile

7. Update version field in magarena.github.io/_config.yml, create a release post in magarena.github.io/_posts, commit and push the changes

8. Announce the release on forum as an announcement

9. Merge release changed back to master and delete release branch
