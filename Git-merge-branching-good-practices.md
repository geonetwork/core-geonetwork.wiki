# How GeoNetwork works

GeoNetwork has a different git branch per major version: 3.0.x, 3.2.x, 3.4.x,... Then there is another branch for the features: master. Before each new major release, there is a stabilizing period of freezing development, but usually you shouldn't trust that the master branch is stable. Use it on production at your own risk.

The branches are being merged by cherry-picking periodically (at least before each release) forward. This means, all commits on a branch  version numerically low will always end up in master. 

We will always try to fix stuff only the last numeric branch and master. Fixes for older branches can be made, but there is no rule for porting bugfixes backwards. If a developer requests a pull on an older branch, it is their responsability to request another pull to master and the rest of version branches.

# Branching

The leading principal is that master branch (trunk in SVN) has all the commits and the branches of the specific versions are a subset of commits. Master will contain the main developments, holding possible unstable features. Experimental (very very unstable) features should be placed on another branch while being developed until merged on master.

## Basic Workflow for creating a new Major Release

You start with the master branch. Then, you fork to a release version branch: "$major.$minor.x" like "3.8.x". In the beginning the master and the release version branch are the same. 

Then you start committing and pushing bug fixes to the release version branch. At the same time, there are other commits pushed to master. These commits are not for the release version branch, but for a future version.

**These commits pushed to master after creating the release version branch will never be on the release version branch.**

![git basic branching](http://nvie.com/img/git-model@2x.png)

You will never merge from master to the release version branch. No new features are added to the the release version branch.

Master gets all the latest bug fixes from the version branches.

## Merge new feature/bug fix

When adding a new feature you should branch from the master or the specific version you are developing for. If it is a new feature, it has to be the master branch. No new features will be added to any release version branch.

## Still have questions

Ask on one of our mailing lists: https://geonetwork-opensource.org/community.html