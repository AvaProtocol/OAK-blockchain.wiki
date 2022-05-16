We run Neumann on OnFinality. The following will detail how you could run a version of our test network on OnFinality.

There are two ways to interact with OnFinality. The first is through their CLI, which tends to lag behind their UI in terms of features. Presently we only use the CLI to stand up a relay chain. The second is their UI. This is our preferred method for standing up a parachain.

[OnFinality reference](https://support.onfinality.io/hc/en-us/articles/4407873248025-Create-a-custom-relay-chain-and-parachain-in-OnFinality) 

### Using the onf-cli (OnFinality) to spin up a relay chain

```bash
# Get the onf command
sudo curl -s https://raw.githubusercontent.com/OnFinality-io/onf-cli/master/scripts/install/install.sh | sudo bash

# Setup with API keys (under Account tab)
# Note: If you're switching workspaces, you'll have to do the setup (you can use the same api keys) and the last prompt asks which workspace
onf setup

# Setup relay chain
# We are using OnFinality's out of the box rococo relay chain configuration used as a relay testnet (https://github.com/OnFinality-io/onf-cli/tree/master/sample/onf-testnet)
cd resources
onf network bootstrap -f rococo-testnet-relaychain.yaml

# You will want to grab the bootNode p2p address from the output. This will be one of the last things printed.
# Example message: 
Updated network spec with new bootnode list:
/dns4/node-6877013701956485120-0.p2p.onfinality.io/tcp/28848/ws/p2p/12D3KooWSu12pb3HEreJ1dCDi7bBNhTc15QW1gxYEseezBVS9yAJ
```

It should be noted there are few key attributes in the yaml that you might want to change.
* displayName
* name
* nodeName
* count -> for both the `validator` and `bootNode` sections

### Prep the parachain

An important warning. If you build this project on a mac M1 chip it will not be compatible with the docker container. All the commands below should be run on an ubuntu or linux machine.

## Create the chainspec

Before you can launch the parachain you will need to create your chainspec. You will generate the chainspec from `node/src/chain_spec.rs`. 
In our launch we are using the chainspec with the id `neumann`. This is where you will change the genesis state for your parachain. You will want to make the following changes to the spec.

1. Update Sudo to your account
2. Update the endowed accounts to accounts you and your team own
3. Create your own accounts for the invulnerables. Please note you need as many of these accounts as the number of initial collators you want to run -> use [subkey](https://docs.substrate.io/v3/tools/subkey/#generating-keys) to generate the accounts 

Once you are done editing the chainspec run the following commands.

```bash
cargo build --release 
./target/release/neumann-collator build-spec --disable-default-bootnode --chain=neumann-staging --raw > resources/neumann.json
```

This will create a new chainspec in json format for your chain. It is worth noting that generating the chain spec is non-deterministic. That means all of your nodes will need to use the file generated at this step, and not another version of it generated from the same executable.

** You need to use the executable you build here for all of the following steps. If you need to rebuild the executable then you will need to redo all the steps from here down.


## Generate the genesis state and wasm

Now that you are done changing the source code you can run the following commands to generate the genesis state and wasm. It is worth noting we have to pass in our chain to the `export-genesis-state` command as the chainspec will change the genesis state.

```bash
# Export genesis state
./target/release/neumann-collator export-genesis-state --chain=neumann-staging > genesis-state

# Export genesis wasm
./target/release/neumann-collator export-genesis-wasm > genesis-wasm

# (optional) Using docker
docker run -it oaknetwork/neumann:X.Y.Z export-genesis-state --chain=neumann-staging > genesis-state
```

## Copy chain spec + genesis files to your local (Optional)

For example, 
```bash
~/code/neumann-launch-01052022
➞  scp user@1234.1234.12:~/OAK-blockchain/genesis-state genesis-state 
```

## Create your image

Your last step of prep work is to create an image containing your latest substrate executable. Please follow the steps [here](https://github.com/OAK-Foundation/task-internal/wiki/Docker). Of course you will want to use your own docker repository.

** Remember, you need to use the executable you built when creating the chainspec.

### Using the onf-ui (OnFinality) to spin up a parachain

We prefer to use the UI to spin up the parachain as you have better control over the chain's parameters.

## Launch a network

1. Navigate to the networks tab
2. Click on "Create Network Spec"
3. For the first screen
    * Input your display name
    * Protocol = `Polkadot Parachain`
    * Input the docker repository where you saved your image, and pick the image you want to use (as a warning it can take a while for a newly pushed image to show up here)
4. For the "Full Node" add the following
    * Parachain Arguments
        * --force-authoring
        * --chain -> upload your chainspec file
    * Relaychain Arguments
        * --execution = wasm
        * --chain -> upload the relay chain spec
        * --bootnodes -> you saved this earlier from the relay chain launch
5. For the "Collator" node add the following
    * Parachain Arguments
        * --force-authoring
        * --chain -> upload your chainspec file
        * --collator
        * --bootnodes -> `FILL_ME_IN` (you will get this value from your “Full Node” once it’s spun up.)
        * remove the --validator param
    * Relaychain Arguments
        * --execution = wasm
        * --chain -> upload the relay chain spec
        * --bootnodes -> you saved this earlier from the relay chain launch

## Lauch the bootnode

Launch a dedicated node on the network. It should be a "Full Node". We usually use the same cloud provider and region as the relay chain. 

## Launch the collators

Once the bootnode is fully up go and get its "P2P" address (Non Internal address). You will need to update the "collator" spec for your network to reference your parachain bootnode. After the spec is updated you can launch your collators. Under the parachain arguments in step 3 of launching a dedicated collator node, add this address in place of `FILL_ME_IN`

## Setup keys in your parachain nodes

Earlier we created some new accounts for the invulnerables in the chainspec. These accounts are used by aura in order to achieve consensus. In order for these accounts to actually be used we need to insert the keys for those accounts into the chain. To do this you need to make an RPC call to each collator (NOT the bootnode) in your parachain. See below for more information on the RPC call.

* Endpoint: `author` -> `insertKey`
* `keyType`: aura
* `suri`: `<the secret phrase(12/24 word mneumonic seed) for the account>`
* `publicKey`: `<the public key (hex)>`

Once you have activated an account for each node you are good to go!

** You can verify this worked by calling `Endpoint: author -> hasKey`.

### Register your parachain

The first thing you need to do is create a parachain slot for `2000`. This just means going to the `Network -> Parachains -> Parathreads` and clicking on the `+ ParaId` button. Once you reserve the `2000` paraId you can register your parachain.

There are two ways to register your parachain.

#### Short term registration
If you are just going to use this testnet for a day you can use `Developer -> Sudo -> paraSudoWrapper.sudoScheduleParaInitialize`. This will register your parachain with the relay chain for a day. Then it will revert to a parathread.

#### Longer term registration
If you plan on using this testnet for any real amount of time you will want to create a parathread then force a lease. In order to do this first create a new parathread for your blockchain (there is a +Parathread button next to the +ParaId button on the Parathreads page on the Polkadot JS UI). Once this is done we will use `Developer -> Sudo -> slots.forceLease` to register your parachain for however long you wish.
