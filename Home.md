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




# Substrate Versions Help

```
	/// `authoring_version` is the version of the authorship interface. An authoring node
	/// will not attempt to author blocks unless this is equal to its native runtime.
	pub authoring_version: u32,

	/// Version of the runtime specification. A full-node will not attempt to use its native
	/// runtime in substitute for the on-chain Wasm runtime unless all of `spec_name`,
	/// `spec_version` and `authoring_version` are the same between Wasm and native.
	pub spec_version: u32,

	/// Version of the implementation of the specification. Nodes are free to ignore this; it
	/// serves only as an indication that the code is different; as long as the other two versions
	/// are the same then while the actual code may be different, it is nonetheless required to
	/// do the same thing.
	/// Non-consensus-breaking optimizations are about the only changes that could be made which
	/// would result in only the `impl_version` changing.
	pub impl_version: u32,

	/// All existing dispatches are fully compatible when this number doesn't change. If this
	/// number changes, then `spec_version` must change, also.
	///
	/// This number must change when an existing dispatchable (module ID, dispatch ID) is changed,
	/// either through an alteration in its user-level semantics, a parameter
	/// added/removed/changed, a dispatchable being removed, a module being removed, or a
	/// dispatchable/module changing its index.
	///
	/// It need *not* change when a new module is added or when a dispatchable is added.
	pub transaction_version: u32,

	/// Version of the state implementation used by this runtime.
	/// Use of an incorrect version is consensus breaking.
	pub state_version: u8,
```
