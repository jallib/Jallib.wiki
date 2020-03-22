## How files are included in a release, and how to go about generating a new release.


The purpose of this document is to describe how files are included into a release. The whole repository contains many libraries and samples, some are tested, some aren't, so here's the way we decide how a library or a sample goes to a release package.

Also, we describe how to generate a new release, and how to announce it to the 'world'.


## Validation criteria

All jal files must follow these rules:

 1. **it must pass the "jallib.py validate sample.jal"**
 1. **it must compile against the jallib repository, without any warnings (and errors...)**
 1. **if the file is a library, there must be at least one sample, available for at least one target chip**


## The validation process

 1. Each committer is responsible enough to know when the time has come for his library or sample to be included in a release.
 1. This means when there's a lot of debates on jallib's group, if people still disagree or have strong suggestions (about API, performances, implementation), then the file should **not** be included.
 1. If everybody agrees, and if the committer feels he has enough tested it, then he adds the file' path into the **TORELEASE** file (sorted, please keep order).
 1. When a file is added to **TORELEASE** file, it may be necessary (usually it is) to update **CHANGELOG** to add a very brief description of what's been added. This is very important to track changes over the version, and contemplate progress :)

**Note**: this process of filling **TORELEASE** file is a continuous process. This means TORELEASE must be populated as soon as the library or sample is ready, not waiting the last minute before the release. Why ? As soon as it's populated, it's not forgotten, it's available on weekly builds "bee" packages, since it's done, other members may want to give a look and review, etc...


## "When do we release ?"

Once enough (new or updated) files have been included, once everybody is happy, a new release *can* be created. There's no criteria written in the marble, it usually goes with compiler updates, or with major enhancements, or just because "it's been a long time".

The release is a 3 step process:

 1. An announcement is made to the jallib list, of your intention to generate a release. Since the next step (creating the beta), is a time-consuming process, it is best to allow a few days before taking the next step, to see if anyone knows of a missing file, or 'this Great Library' that really should be included in this release.
 1. A beta is created (see below for detailed instructions). Release packages are put under the jallib group's file section, so it's publicly available to developers (but not on download section, as it may confuse users). We usually wait at least 2 weeks, to let people have a look, test, etc..
 1. If everything is OK past these 2 weeks, a final release is created.

**Note**: "if everything is OK" usually means there's no packaging error (eg. documentation hasn't been generated, this file shouldn't be in this directory, ...). If a file is missing in the release (eg. this Great Library), it can't be added between the beta and the final release. It should have been before (see "The validation process"). A new beta could be created to include this package, but this would make the whole release late, penalizing everybody. So this is something to discuss on jallib group, in case it happens. 

**Note**: During this 'beta release' time-frame, developers should consider a 'feature freeze' to be in effect -- Do not add new entry to TORELEASE. If you feel a library isn't stable enough, you can remove it from TORELEASE.

### Creating the beta release

Creating the beta is done acting on the current repository (not creating a new beta branch). The name "beta" should occur in package filenames. If version is "1.3", then packages will include "1.3beta" version in their filename.

Beta can be created by following the instructions within \tools\JallibWinSetup\Jallib Release Instructions.txt

Packages are uploaded to justanotherlanguage.org/downloads/

A beta release is also created on GitHub. The contents of **CHANGELOG** is used as release notes.

The whole 'beta release' recipe looks like:
- To be completed.

### Creating the final release

Final release is created by renaming the beta package to make it the final package.

The beta release on GitHub is then made final.

