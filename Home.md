# Let's talk about committing to this repo.
We follow the [gitflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) workflow. This allow us to incorporate and release new node versions separately from adding new features.

We have two main branches.
1. master -> Every merge to this branch should also coincide with a release
2. develop -> This is what you merge feature branches into

Whenever you want to add a new feature you will open a branch from the `develop` branch. The `develop` branch is protected and requires our unit tests to pass before merge. We also ask that you update the [CHANGELOG](https://github.com/OAK-Foundation/OAK-blockchain/blob/master/CHANGELOG.md) under the `[Unreleased]` with any changes you are making.

# Time to release
