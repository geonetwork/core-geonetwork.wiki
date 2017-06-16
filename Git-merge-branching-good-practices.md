# How GeoNetwork works

GeoNetwork has a different git branch per major version: 3.0.x, 3.2.x, 3.4.x,... Then there is another branch for the unstable experimental features: develop. Before each new major release, there is a stabilizing period of develop, but usually you shouldn't trust that the develop branch is stable. Use it on production at your own risk.

The branches are being merged periodically (at least before each release) forward. This means, all commits on a branch  version numerically low will always end up in all the branches with higher versions. Consider the number of develop as infinite, so all commits from all numeric branches end up in develop.

We will always try to fix stuff only the last numeric branch and develop. Fixes for older branches can be made, but there is no rule for porting bugfixes backwards.

# Theory

The leading principal is that master branch (trunk in SVN) has all the commits and the branches of the specific versions are a subset of commits. All commits on branches will eventually end up on master.

Master will contain the main developments, holding possible unstable features. Experimental (very very unstable) features should be placed on another branch.

## Basic Workflow 

You start with the master. Then, you start a release version branch: svbranch. In the beginning the master and svbranch are the same. 

Then you start committing and pushing to svbranch. At the same time, there are other commits pushed to master. These commits are not for svbranch, but for a future version (maybe because they are unstable). 

**These commits pushed to master after creating svbranch will never be on svbranch.**

![git basic branching](http://nvie.com/img/git-model@2x.png)

At some point, you can merge svbranch to master, so the features pushed to this branch are also available on master. You can do it as often as you want. 

You should never merge from master to svbranch, unless you are pretty sure no unstable features will be drag fro master to svbranch. (Which, if this guideline is correctly adopted, will not happen often). 

After a release version is frozen, svbranch will be merged back to master, so master gets all the latest changes.

## Merge new feature/bug fix

When adding a new feature you should branch from the master or the specific version you are developing for. If you want to include your feature in an existing specific version, you have to clone that specific version.

Otherwise, if you merge your feature on master and then want to move that feature to a specific version, you will drag all the commits on master to the specific version.

Picture it as a flux. Once you push something to a branch, it is dissolved in that branch and you cannot remove it anymore.

### I need to cherry pick something

You don't. If you want to cherry pick it's because someone (probably you) messed things up. 

What does a normal pull request ask you to merge? You have to see only the commits you have done. If there are commits on your side that you don't want to merge, just create a new clean branch based on the version you want to merge to, cherry pick there, check everything is ok and then pull request. 

**Never cherry pick directly to master or a release version branch.**

## Merging to master and to some release version branch

Just follow the guidelines described before. 

Work on the release version branch and then, when the specific version has this commit pushed, ask for merging this release version branch to master.

This way, commits will go first to the release version branch and then directly to master.

## What about commits on the specific version that should not be on branch (like changing the version number)?

Just do it first on the specific version, commit, push, merge with master and change it again on master.

A bit dirty, but better than breaking the flux.

## Still have questions

Try here: http://nvie.com/posts/a-successful-git-branching-model/