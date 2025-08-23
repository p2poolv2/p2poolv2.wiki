
1. Provide an open source implementation of a sharechain based mining
pool.
2. The share chain will support UTXO and Bitcoin Script based
transaction support.

## MVP

### Stratum Server

- [x] Build our own stratum server in Rust. [See Stratum crate](https://github.com/pool2win/p2pool-v2/tree/main/stratum).
- [x] Test with community to make sure we support diverse range of firmware. [See test server](https://test.hydrapool.org).
- [x] Setup benchmarking for stratum server. [Our apache jbench setup](https://github.com/pool2win/p2pool-v2/tree/main/load-tests).

### PPLNS Server

- [ ] Extend stratum server to track shares for PPLNS accounting.
- [ ] Use PPLNS accounting to build payout from coinbase.

### Share Chain
A sharechain with capped number of participants.

- [x] Integrate with stratum server talking to local miners.
- [x] Save shares in a local database
- [x] CLI to query the state of the chain, reset it, etc.
- [ ] Broadcast shares to the P2P network using bitcoin P2P
  protocol. Implement inv, getdata, etc p2p messages.
- [ ] Compute difficulty based on the participants in the p2p network.
- [ ] Send the computed difficulty to stratum server for use in
  workbase construction.

## Transaction Support

- [x] Add support for transactions using rust-bitcoin.
- [x] Mark transactions as spent.

## Performance

- [ ] Build a performance test suite.

## Swaps



## Swaps off-chain

- [-] Support off chain atomic swaps between sharechain and btc.
  There's a PR for this that needs to be merged. [Atomic Swaps PR](https://github.com/pool2win/p2pool-v2/pull/137).
