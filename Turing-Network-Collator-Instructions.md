Parachain Bootnodes:
* onfinality: `/dns4/node-6914661379459780608-0.p2p.onfinality.io/tcp/11509/ws/p2p/12D3KooWPPAxTYwLeD7g6qkKnHaBwTQJReM99tsPr5Hme1mfH99u`
* aws (corvus-wild): `/ip4/52.54.129.175/tcp/30333/ws/p2p/12D3KooWP9zsTXEzP2KHd7p2vGyjBvb9kpTQPmwgsSSDve3RdthQ`
* aws (prophet-foremost): `/ip4/52.7.253.72/tcp/30333/ws/p2p/12D3KooWS8HqfDjWtNHYJJUANfufEAC6rGKaZHMznhTinsdESL2Q`

### Start Command
```bash
oak-collator \
  --name=COLLATOR_NAME \
  --base-path=PATH_TO_DATA_DIR \
  --chain=PATH_TO_PARACHAIN_SPEC \
  --node-key=NODE_KEY \
  --rpc-cors=all --rpc-methods=Unsafe --unsafe-ws-external \
  --collator \
  --force-authoring \
  --bootnodes PARACHAIN_BOOTNODE_P2P_ADDRESS \
  -- \
  --chain=PATH_TO_RELAY_CHAIN_SPEC \
  --execution=wasm \
  --rpc-cors=all --rpc-external --ws-external \
  --no-telemetry \
  --bootnodes RELAY_CHAIN_BOOTNODE_P2P_ADDRESS
```