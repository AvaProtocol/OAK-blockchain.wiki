## Pre-requisites
- [Neumann Testnet](https://polkadot.js.org/apps/?rpc=wss%3A%2F%2Fneumann.api.onfinality.io%2Fpublic-ws#/explorer)
- Please send your wallet address ("collator wallet") to the OAK team so that they can distribute the correct number of tokens for the bond.
- Confirm the receipt of seed amount.
- Once the above is confirmed, the larger amount will be sent to your address

## How to join
Using a given wallet (let's call this the "collator wallet") with enough for the candidacy bond above:

_From the collator's node (ie, not the full/bootnode api):_
1. Infra: Spin up a collator based on network specs & wait for the blocks to sync to the latest. e.g. grab neumann.json + 4 units @ 100GB of storage.
2. RPC: Connect to the new collator rpc endpoint. Call RPC `author.rotateKeys`. It should return a 0x string.
3. RPC: Call RPC `author.insert key` to set the "collator wallet's" public key.

_From the [bootnode:](https://polkadot.js.org/apps/?rpc=wss%3A%2F%2Fneumann.api.onfinality.io%2Fpublic-ws#/extrinsics)_

4. Extrinsic: Call `session.setKeys` extrinsic, Pass rotateKeys as keys param. Pass 0x0 as proof param. (Use non-sudo account)
e.g.
```bash
keys: 0x3ce1db7cf34b72d75cf628fh349bfuoi382be4e717d66d254a3b160231235
proof: 0x0
```

5. Extrinsic: Call `collatorSelection.registerAsCandidate` extrinsic. Current bond is `10000000000000000`

6. Send the public address for your collator to the OAK team to be monitored. New session in NEU starts every 6 hours.


## How to leave
Using the same registered collator wallet:
1. Extrinsic: call `collatorSelection` > `leaveIntent()`
2. Wait till the (6 hour) session ends, and monitor that your collator address is no longer producing blocks.