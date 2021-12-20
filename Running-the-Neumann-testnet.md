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
# We are using OnFinality's out of the box rococo relay chain configuration used as a relay testnet
cd resources
onf network bootstrap -f rococo-testnet-relaychain.yaml

# You will want to grab the bootNode p2p address from the output. This will be one of the last things printed.
# Example: /dns4/node-6877013701956485120-0.p2p.onfinality.io/tcp/28848/ws/p2p/12D3KooWSu12pb3HEreJ1dCDi7bBNhTc15QW1gxYEseezBVS9yAJ
```

It should be noted there are few key attributes in the yaml that you might want to change.
* displayName
* name
* nodeName
* count -> for both the `validator` and `bootNode` sections

### Prep the parachain

An important warning. If you build this project on a mac M1 chip it will not be compatible with the docker container. All the commands below should be run on an ubuntu or linux machine.

## Create the chainspec

Before you can launch the parachain you will need to create your chainspec. We will generate our chainspec from `node/src/chain_spec.rs`. 
In our launch we are using the chainspec with the id `neumann`. This is where you would change the genesis state for your parachain. In the 
`neumann_staging_testnet_config` we are using accounts that belong to members of the OAK Network. You might want to change these.
Once you are done editing the chainspec run the following commands.

```bash
cargo build --release 
./target/release/neumann-collator build-spec --disable-default-bootnode --chain=neumann-staging > resources/neumann.json
```

This will create a new chainspec in json format for your chain.

## Generate the genesis state and wasm

Now that you are done changing the source code you can run the following commands to generate the genesis state and wasm.

```bash
# Export genesis state
./target/release/neumann-collator export-genesis-state > genesis-state

# Export genesis wasm
./target/release/neumann-collator export-genesis-wasm > genesis-wasm
```

## Create your image

Your last step of prep work is to create an image containing your latest substrate executable. Please follow the steps [here](https://github.com/OAK-Foundation/task-internal/wiki/Docker). 


### Using the onf-ui (OnFinality) to spin up a parachain chain

We prefer to use the UI to spin up the parachain as you have better control over the chain's parameters.

## Launch a network

1. Navigate to the networks tab
2. Click on "Create Network Spec"
3. For the first screen
    * Input your display name
    * Protocal = `Polkadot Parachain`
    * Input the docker repository where you saved your image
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
        * --parachain-id
        * --force-authoring
        * --chain -> upload your chainspec file
        * --collator
    * Relaychain Arguments
        * --execution = wasm
        * --chain -> upload the relay chain spec
        * --bootnodes -> you saved this earlier from the relay chain launch
6. After you launch it go back in and edit the "Collator Node" spec to remove the `--validator` param

## Lauch the bootnode

Launch a dedicated node on the network. It should be a "Full Node". We usually use the same cloud provider and region as the relay chain. 

## Launch the collators

Once the bootnode is fully up go and get it's P2P address. You will need to update the "collator" spec for your network to reference your parachain bootnode. After the spec is updated you can launch whatever collators you want.

### Hook up the parachain