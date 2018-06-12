# How GeoNetwork works

## GeoNetwork versions

Each GeoNetwork version is composed on three numbers separated by a dot: **$major.$minor.$patch**.

Changes in **$major** number usually comes when a new big feature is added or when there is some break on the backwards compatibility.

Changes in **$minor** number means new features.

Changes in **$patch** number means new bug fixes.

For each new **minor release** plan (3.2, 3.4, 3.6) we will fork _master_ branch into a branch named $major.$minor.x and freeze the code accepting only _bug fixes_ for some weeks. Once this branch is well tested, we will release the **final version** (3.2.0, 3.4.0, 3.6.0). 

This releases will still receive _bug fixes_ in the form of **patch releases** (3.4.1, 3.4.2,...), but _no new features_. New features will only come with minor releases.

We expect to release a new minor version every six months, but as usual, the real frequency will be determined by the needs and the amount of contributions we receive. Contributions following the community guidelines are welcomed. More contributions, more releases.

## Branches

GeoNetwork has a different** git branch per major version**: 3.0.x, 3.2.x, 3.4.x,... Then there is another branch for the features: **master**. Usually you shouldn't trust that the master branch is stable. Use it on production at your own risk.

The branches are being merged by cherry-picking periodically (at least before each release) forward. This means, all commits on a branch version should always end up in master. Remember that this commits will only be bug fixes.

We will always try to fix stuff only the last numeric branch and master. Fixes for older branches can be made, but there is no rule for porting bug fixes backwards. If a developer requests a pull on an older branch, it is their responsibility to request another pull to master and the rest of version branches.

### Workflow for creating a new Major Release

You start with the master branch. Then, you fork to a release version branch: "$major.$minor.x" like "3.8.x". In the beginning the master and the release version branch are the same. 

Then you start committing and pushing bug fixes to the release version branch. At the same time, there are other commits pushed to master. These commits are not for the release version branch, but for a future version.

**These commits pushed to master after creating the release version branch will never be on the release version branch.**

![git basic branching](http://nvie.com/img/git-model@2x.png)

You will never merge from master to the release version branch. No new features are added to the the release version branch.

Master gets all the latest bug fixes from the version branches.

### Merge new feature/bug fix

When adding a new feature you should branch from the master or the specific version you are developing for. If it is a new feature, it has to be the master branch. No new features will be added to any release version branch.

# Still have questions

Ask on one of our mailing lists: https://geonetwork-opensource.org/community.html