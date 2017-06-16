On the following page we will describe what are the requirements on a Pull Request to be accepted. 

## On what branch should I push to

There are two main branches in GeoNetwork: a stable and an unstable one. The stable one is the latest branch with the name $version.$minor.x The unstable branch is the branch called develop. See more about this in [[Git-merge-branching-good-practices#how-geonetwork-works]].

If you PR is a bug fix, you have to commit it to the stable branch.

If your PR is a new feature, you have to commit it to the unstable branch and go through the [[Committer Guideline]] process.

If your PR is an enhancement of a current feature but not a bug fix, ask on the geonetwork developer mailing list where to commit it.

## Direct PR or commit

If you have privileges to directly commit to GeoNetwork, please, do not abuse it. 

The stable branch does not allow direct commits, but the unstable branch will. This means, you have privileges to commit directly to the unstable branch. For big commits or things other than small improvements, please, use Pull Requests even if you can workaround it, so the tests are run and other developers can check your code.

## Your Pull Request must

For your Pull request to be accepted, please, follow this rules

### Boyscoutting

Anytime you commit something, try to clean the code around it to adapt to latest guidestyles rules. If you improve a function without comments, add comments to it. If you modify a functionality without unit tests, create some unit testing around it. If you fix a functionality not described on the documentation, add at least a small description about it or improve current documentation.

### Clean commit messages and history

Avoid big commits with hundreds of files, try to break commits into understandable things.

Avoid empty or non relevant commit messages like "bug fix" or "improvement".

Try to be as verbose as possible when describing what your code is doing. Better to have duplicated documentation than none.

### No merge commits with current branch

If you are pulling from the official branch to your own branch, always rebase. Never do a merge commit.

### Reviews

For a PR to be accepted, it has to be reviewed at least by another person other than you. Better if more than one person can review it. Don't be shy asking for help or reviewing.

### Testing

All new features or enhancements should have automatic tests.

### Documenting

All new features or enhacencements should have documentation, both on the source code and on the official documentation in https://github.com/geonetwork/doc

### New libraries and dependencies

If you are adding a new library or depencency on the code, you have to document it or point to any existing external documentation that covers:

 * What the library does in the scope of GeoNetwork
 * How it interacts with GeoNetwork or how to extend the current usage on GeoNetwork
 * Pointer to official library tutorials or documentation