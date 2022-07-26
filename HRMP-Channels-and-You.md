# So you want to establish an HRMP channel with another chain?

Well congrats!!

First let's talk about what an HRMP channel is. An HRMP channel enables one way communication between two chains. In order to open this channel you need to make a request to the other chain via the Relay chain. The target chain will then need to accept the request. This of course means you and the target chain will both need to open up a channel to each other in order to enable two way communication.

Alright now let's talk about how to get this done!

In order to establish an HRMP channel between you and another chain you need to execute two extrinsics on the Relay chain

- hrmp.hrmpInitOpenChannel(recipient, proposedMaxCapacity, proposedMaxMessageSize) -> to request a channel to another chain
- hrmp.hrmpAcceptOpenChannel(sender) -> to accept a channel request from another chain

Unfortunately you cannot call these extrinsics directly. In order to call these you will need use XCMP. Luckily polkadot has pallet that allows you to send an XCM message from your chain using an extrinsic! This is the PolkadotXcmp pallet and is included in the [Substrate Parachain template](https://github.com/substrate-developer-hub/substrate-parachain-template). Additionally you will need to use this pallet via sudo, or governance if you have removed sudo. Using this pallet you will send an XCM message to the relay chain that does the following

1. Pays execution fees
2. Runs the needed extrinsic

Below is an example of the extrinsic you will need

```
call: Call
polkadotXcm.send

dest: XcmVersionedMultiLocation
{
  V1: {
    parents: 1
    interior: Here
  }
}
message: XcmVersionedXcm
{
  V2: [
    {
      WithdrawAsset: [
        {
          id: {
            Concrete: {
              parents: 0
              interior: Here
            }
          }
          fun: {
            Fungible: 500,000,000,000
          }
        }
      ]
    }
    {
      BuyExecution: {
        fees: {
          id: {
            Concrete: {
              parents: 0
              interior: Here
            }
          }
          fun: {
            Fungible: 500,000,000,000
          }
        }
        weightLimit: Unlimited
      }
    }
    {
      Transact: {
        originType: Native
        requireWeightAtMost: 3,000,000,000
        call: {
          encoded: 0x1700d1070000e803000000900100
        }
      }
    }
    RefundSurplus
    {
      DepositAsset: {
        assets: {
          Wild: All
        }
        maxAssets: 1
        beneficiary: {
          parents: 0
          interior: {
            X1: {
              AccountId32: {
                network: Any
                id: 0x004df6aeb14c73ef5cd2c57d9028afc402c4f101a8917bbb6cd19407c8bf8307
              }
            }
          }
        }
      }
    }
  ]
}
```