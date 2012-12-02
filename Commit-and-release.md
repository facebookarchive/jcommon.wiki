Please review the README.txt file 

https://github.com/facebook/jcommon/blob/master/README.txt

All code changes and non-trivial pom or other changes should be submitted as a pull request, and someone from the committers list should merge it (offline, in a local repo to avoid the 'merge' commit).

These individuals are also overloaded to be the ones who can do releases of jcommon.  Release means here a fixed-version release where we use the maven-release plugin properly to create tags, update revision for dev, and push the tagged revision to sonatype.  For releases, ideally the releaser should create an issue with any notes on changes (git log --oneline since last release perhaps, and/or summarize that).  This isn't strict.
If there is a snapshot issue for pushes, it should be closed (see below).

Anyone with push rights to sonatype may push a snapshot rev.  For this, one issue should be created for the
snapshot rev, and comments should be added for each push.

