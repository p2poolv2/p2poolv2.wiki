
1. Provide an open source implementation of a sharechain based mining
pool.
2. The share chain will support UTXO and Bitcoin Script based
transaction support.

## MVP

A sharechain with capped number of participants.

- [x] Integrate with stratum server talking to local miners.
- [x] Save shares in a local database
- [x] CLI to query the state of the chain, reset it, etc.
- [ ] Broadcast shares to the P2P network using bitcoin P2P
  protocol. Implement inv, getdata, etc p2p messages.
- [ ] Run share accounting from received shares for payout
  distribution.
- [ ] Build coinbase for paying out top 20 miners [ignore others for
  now].
- [ ] Send the coinbase to stratum server to use in all next workbases.
- [ ] Compute difficulty based on the participants in the p2p network.
- [ ] Send the computed difficulty to stratum server for use in
  workbase construction.

## Transaction Support

- [ ] Add support for transactions using rust-bitcoin.

## Performance

- [ ] Build a performance test suite.
- [ ] Revisit async architecture to support parallel processing of events.

## Swaps

- [ ] Support atomic swaps on chain between sharechain and btc.


## Swaps off-chain

- [ ] Support off chain atomic swaps between sharechain and btc.

## Extend Uncles Chain Design

- [ ] Increase number of uncles to support more miners
