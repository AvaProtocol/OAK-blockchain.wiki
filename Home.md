# Let's talk about committing to this repo.
We follow the [gitflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) workflow. This allow us to incorporate and release new node versions separately from adding new features.

We have two main branches.
1. master -> Every merge to this branch should also coincide with a release
2. develop -> This is what you merge feature branches into

Whenever you want to add a new feature you will open a branch from the `develop` branch. The `develop` branch is protected and requires our unit tests to pass before merge. We also ask that you update the [CHANGELOG](https://github.com/OAK-Foundation/OAK-blockchain/blob/master/CHANGELOG.md) under the `[Unreleased]` with any changes you are making.

# Time to release

## Update CHANGELOG
Update the [CHANGELOG](https://github.com/OAK-Foundation/OAK-blockchain/blob/master/CHANGELOG.md) by adding a new release version.

### Node Version Bump
If you are updating the node version, updating all substrate repos to new versions, then you need to do the following.
* Bump the version in [the Node `Cargo.toml`](https://github.com/OAK-Foundation/OAK-blockchain/blob/master/node/Cargo.toml)
* Bump the `spec_version` in the runtimes for all chains.
* Add a new release to the [CHANGELOG](https://github.com/OAK-Foundation/OAK-blockchain/blob/master/CHANGELOG.md). The label for this will be the new Node version, and the date. List the new substrate package version.

### Runtime Feature Release
If you are releasing new features, i.e. a runtime upgrade, then you need to do the following.
* Update the correct versions in the runtimes for all chains (see below for information on what versions to update). Please note that the versions should be the same for all chains.
* Add a new release to the [CHANGELOG](https://github.com/OAK-Foundation/OAK-blockchain/blob/master/CHANGELOG.md). move all items from the `[Unreleased]` section to your new release. The label for this release will be the new `spec_version`.
