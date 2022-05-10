## Parachain Bootnodes
* onfinality: `/dns4/node-6914661379459780608-0.p2p.onfinality.io/tcp/11509/ws/p2p/12D3KooWPPAxTYwLeD7g6qkKnHaBwTQJReM99tsPr5Hme1mfH99u`
* blockdaemon: `/dns4/oak-turing-bootnode-01.bdnodes.net/tcp/30333/p2p/12D3KooWL9phojBkHLWaATRmzjh4YN6NKtdGPufNpPegHF3NDios`
* aws (corvus-wild): `/ip4/52.54.129.175/tcp/30333/ws/p2p/12D3KooWP9zsTXEzP2KHd7p2vGyjBvb9kpTQPmwgsSSDve3RdthQ`
* aws (prophet-foremost): `/ip4/52.7.253.72/tcp/30333/ws/p2p/12D3KooWS8HqfDjWtNHYJJUANfufEAC6rGKaZHMznhTinsdESL2Q`

## Relay Chain Bootnodes
```
    "/dns/p2p.0.kusama.network/tcp/30333/p2p/12D3KooWJDohybWd7FvRmyeGjgi56yy36mRWLHmgRprFdUadUt6b",
    "/dns/p2p.1.kusama.network/tcp/30333/p2p/12D3KooWC7dnTvDY97afoLrvQSBrh7dDFEkWniTwyxAsBjfpaZk6",
    "/dns/p2p.2.kusama.network/tcp/30333/p2p/12D3KooWGGK6Mj1pWF1bk4R1HjBQ4E7bgkfSJ5gmEfVRuwRZapT5",
    "/dns/p2p.3.kusama.network/tcp/30333/p2p/12D3KooWRp4qgusMiUobJ9Uw1XAwtsokqx9YwgHDv5wQXjxqETji",
    "/dns/p2p.4.kusama.network/tcp/30333/p2p/12D3KooWMVXPbqWR1erNKRSWDVPjcAQ9XtxqLTVzV4ccox9Y8KNL",
    "/dns/p2p.5.kusama.network/tcp/30333/p2p/12D3KooWBsJKGJFuv83ixryzMsUS53A8JzEVeTA8PGi4U6T2dnif",
    "/dns/kusama-bootnode-0.paritytech.net/tcp/30333/p2p/12D3KooWSueCPH3puP2PcvqPJdNaDNF3jMZjtJtDiSy35pWrbt5h",
    "/dns/kusama-bootnode-0.paritytech.net/tcp/30334/ws/p2p/12D3KooWSueCPH3puP2PcvqPJdNaDNF3jMZjtJtDiSy35pWrbt5h",
    "/dns/kusama-bootnode-1.paritytech.net/tcp/30333/p2p/12D3KooWQKqane1SqWJNWMQkbia9qiMWXkcHtAdfW5eVF8hbwEDw"
```

### Prep
* Grab binary and chain_spec files from: https://github.com/OAK-Foundation/OAK-blockchain/releases/download/v1.2.7.2/turing-latest.zip
* At a minimum, machine specs:
```
Location: TBD
CPU: 16 cores & 64GB Memory
Machine type: 2386 / AMD
RAM: 16GB
Storage: 500GB
```

### Start Command
```bash
oak-collator \
  --name=COLLATOR_NAME \
  --base-path=PATH_TO_DATA_DIR \
  --chain=PATH_TO_PARACHAIN_SPEC \
  --node-key=NODE_KEY \
  --collator \
  --force-authoring \
  --bootnodes=/dns4/node-6914661379459780608-0.p2p.onfinality.io/tcp/11509/ws/p2p/12D3KooWPPAxTYwLeD7g6qkKnHaBwTQJReM99tsPr5Hme1mfH99u \
  --bootnodes=/ip4/52.54.129.175/tcp/30333/ws/p2p/12D3KooWP9zsTXEzP2KHd7p2vGyjBvb9kpTQPmwgsSSDve3RdthQ \
  --bootnodes=/ip4/52.7.253.72/tcp/30333/ws/p2p/12D3KooWS8HqfDjWtNHYJJUANfufEAC6rGKaZHMznhTinsdESL2Q \
  --state-cache-size=0 \
  -- \
  --chain=PATH_TO_RELAY_CHAIN_SPEC \
  --execution=wasm \
  --no-telemetry \
  --bootnodes RELAY_CHAIN_BOOTNODE_P2P_ADDRESS \
  --bootnodes RELAY_CHAIN_BOOTNODE_P2P_ADDRESS \
  --bootnodes RELAY_CHAIN_BOOTNODE_P2P_ADDRESS
```