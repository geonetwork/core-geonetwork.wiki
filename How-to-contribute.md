On the following page we will describe what are the requirements on a Pull Request to be accepted. 

:toc: macro
:toc-title:
:toclevels: 9

## On what branch should I push to

There are always two main branches in GeoNetwork: a stable and an unstable one. The stable one is the latest branch with the name $version.$minor.x The unstable branch is the branch called master.

See more about this in [[Git-merge-branching-good-practices#how-geonetwork-works]].

## Direct PR or commit

Use Pull Requests even if you can push directly, so the tests are run and other developers can check your code before it gets merged.

## Your Pull Request must

For your Pull request to be accepted, please, follow this rules

### Boyscoutting

Anytime you commit something, try to clean the code around it to adapt to latest guide styles rules. If you improve a function without comments, add comments to it. If you modify a functionality without unit tests, create some unit testing around it. If you fix a functionality not described on the documentation, add at least a small description about it or improve current documentation.

### Clean commit messages and history

Avoid big commits with hundreds of files, try to break commits into understandable things.

Avoid empty or non relevant commit messages like "bug fix" or "improvement". Always be as explicit as possible on commit messages, even if you are planning on writing a long documentation on the Pull Request afterwards.

Try to be as verbose as possible when describing what your code is doing in commit messages, comments, variable naming, function naming,... Better to have duplicated documentation than none.

### No merge commits with current branch

If you are pulling from the official branch to your own branch, always rebase. Never do a merge commit. Remember that you can push --force to the branch you are working in to avoid merge messages.

### Reviews

For a PR to be accepted, it has to be reviewed at least by another person other than you. Better if more than one person can review it. Don't be shy asking for help or reviewing.

### Testing

All new features or enhancements should have automatic tests.

### Documenting

All new features or enhancements should have documentation, both on the source code and on the official documentation in https://github.com/geonetwork/doc

### New libraries and dependencies

If you are adding a new library or dependency on the code, you have to document it or point to any existing external documentation that covers:

 * What the library does in the scope of GeoNetwork
 * How it interacts with GeoNetwork or how to extend the current usage on GeoNetwork
 * Pointer to official library tutorials or documentation

## I created a Pull Request, what now?

You have to wait for review first and merging later. Please, be quick answering reviewers comments and doing the requested changes. Pull Requests with requested changes or questions will be closed after a few months of inactivity.

In the meantime, if you actively review other open pull requests, even if you have not been explicitly asked to review, that will lower the amount of reviewing work from the core developer group, making your pull request closer to review.