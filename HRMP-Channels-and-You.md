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

Below is an example of the extrinsic you will need with helpful comments!

```
call: Call
polkadotXcm.send

dest: XcmVersionedMultiLocation //This object is saying that we want to send the XCM message to the Relay chain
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
      WithdrawAsset: [ //The first instruction is withdrawing money from your chain's sovereign account on the Relay chain. 
        {
          id: {
            Concrete: { // This is telling the Relay chain you want to use it's native token.
              parents: 0
              interior: Here
            }
          }
          fun: {
            Fungible: 500,000,000,000 //I would reccomend withdrawing .5 tokens to use for fees. Any of the tokens not used will be refunded to your account.
          }
        }
      ]
    }
    {
      BuyExecution: { //The second instruction is paying for execution fees.
        fees: {
          id: {
            Concrete: { // This is telling the Relay chain you want to use it's native token.
              parents: 0
              interior: Here
            }
          }
          fun: {
            Fungible: 500,000,000,000 // Use the same number of tokens that you withdrew in the instruction above.
          }
        }
        weightLimit: Unlimited
      }
    }
    {
      Transact: { //This instruction actually runs the needed extrinsic on the Relay chain.
        originType: Native
        requireWeightAtMost: 3,000,000,000 //This is the correct weight for both of the required extrinsics.
        call: {
          encoded: 0x1700d1070000e803000000900100 //This is the encoded call from the Relay chain. We will talk about how to get this later on.
        }
      }
    }
    RefundSurplus, //This instruction collects the tokens we withdrew that were not needed for fees.
    {
      DepositAsset: { //This instruction refunds the unused tokens to our account.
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
                id: HFNjVF9ETyDVd123123rzyZdUKbcF3GesGXttHKF9escAvndW5e //This is the parachain sovereign account for your chain on the Relay chain.
              }
            }
          }
        }
      }
    }
  ]
}
```

This is the extrinsic you will need to use on your chain in order to execute both extrinsics on the Relay chain. You will just need to swap out `call.encoded` for the `Transact` instruction. Note that the funds used to pay for the fees are taken from the sovereign account on the Relay chain. This means you will need to fund that account appropriately before making these calls. Additionally, some Relay chains will lock tokens on your sovereign account for each HRMP channel opened.


Now let's talk about those encoded calls. In order to get the encoded call you will want to setup the extrinsic using the Polkadot.js UI on the Relay chain. You will then copy the `encoded call data`. Below are examples of the two extrinsics with helpful comments.


**Request an HRMP channel**
```
Sending transaction hrmp.hrmpInitOpenChannel(recipient, proposedMaxCapacity, proposedMaxMessageSize)
Initiate opening a channel from a parachain to a given recipient with given channel parameters. 

recipient: 2,001 //The paraId of the target chain.

proposedMaxCapacity: 1,000 //See below for the max value for each relay chain.

proposedMaxMessageSize: 1,024,000 //See below for the max value for each relay chain.
```


**Accept an HRMP channel**
```
Sending transaction hrmp.hrmpAcceptOpenChannel(sender)
Accept a pending open channel request from the given sender. 

sender: 2,001 //The paraId of the target chain.
```


Now all you need to do is use the top extrinsic on your chain with the encoded calls from the bottom extrinsics! You can see if the extrinsic worked by checking the events on the Relay chain. Here is an example event from requesting a channel.

```
hrmp.OpenChannelRequested
Open HRMP channel requested. [sender, recipient, proposed_max_capacity, proposed_max_message_size] 

u32
2,114

u32
2,001

u32
1,000

u32
102,400
```

Now of course in order to accept a channel the target chain will need to request a channel with you first. I have found the following site helpful for confirming there is a channel request open: https://dotsama-channels.vercel.app/#/. A request channel is shown by a dashed red line while and accept request is a solid teal line.

### Relay Chain Specific Configuration

**Rococo**
```
proposedMaxCapacity: 1,000
proposedMaxMessageSize: 102,400
hrmpSenderDeposit: 0
hrmpRecipientDeposit: 0
tokenDecimals: 12
```

**Kusama**
```
proposedMaxCapacity: 1,000
proposedMaxMessageSize: 102,400
hrmpSenderDeposit: 5,000,000,000,000
hrmpRecipientDeposit: 5,000,000,000,000
tokenDecimals: 12
```

**Polkadot**
```
proposedMaxCapacity: 1,000
proposedMaxMessageSize: 102,400
hrmpSenderDeposit: 100,000,000,000
hrmpRecipientDeposit: 100,000,000,000
tokenDecimals: 10
```

### Turing Staging
Parachain sovereign account: 5Ec4AhNzVAVwDR54oqgWQ5YSoPbxXathSrQqTmqkF5o7xe6y

### Turing Network
Encoded account: `0x7061726142080000000000000000000000000000000000000000000000000000`\
[Turing open channel call](https://polkadot.js.org/apps/?rpc=wss%3A%2F%2Frpc.turing.oak.tech#/extrinsics/decode/0x29000101000214000400000000070088526a741300000000070088526a7400060003005ed0b2183c01dc070000140d010004000101007061726142080000000000000000000000000000000000000000000000000000) - do this call but from the sudo tab or via governance.