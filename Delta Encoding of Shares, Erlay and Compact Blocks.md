# Delta Encoding of Shares, Erlay and Compact Blocks

We considered leaning on the compact blocks relay to help with share
broadcast and rehydration. However, we ran into a critical issue that
can result in uncle blocks inflation. When a share arrives at a node
with a transaction the receiver has not yet seed, we need a round trip
to fetch the transaction. This delay can be as high as 200-300ms if
peers are distant across the planet. During this interval, we will
generate uncle blocks, which we want to limit.

We instead switch to use BIP 333/Erlay like set reconciliation along
with a `txs_and_share` message to eliminate the required round trip.

## Compact Block Missing Transactions Creates Uncle Blocks

If we use compact blocks a node that receives a compact block with a
missing transaction will continue to build on the existing tip without
extending it with the new block received as a compact block. This will
result in miners working to find uncle shares. The round trip protocol
required to rehydrate the share and thus validate it can be up to
300ms. Given 10s block time we are aiming for in p2poolv2, this is
about **3% of the time is spent mining uncle blocks when a peer has
not seen a transaction included in a compact block**.

## Slipstream etc

Private mempools are now creating new challenges for p2poolv2. The
rate of unseen transactions in a block is only going up.

When a new bitcoin block is received, bitcoind will have the
transaction and therefore our new getblocktemplate will continue to
provide new work as normal, without increasing the uncles rate.

If a p2poolv2 node works on private mempool and builds a share with
unseen transactions, all peers will need to fetch those transactions
and will generate uncles or will turn the received share into an
uncle. In either case, our uncle rate goes up when we have to fetch
missing transactions.

## Original P2Pool Delta Protocol

The original p2pool used a custom protocol to disseminate transactions
included in shares. The goal of the protocol was to reduce the latency
to validate a share and to submit a bitcoin block if one was
found. The goal for the delta protocol is to enable each node to
immediately build a full bitcoin block without round trips to fetch
missing transactions.

Avoiding round trips to fetch missing transactions becomes important
for us since we are aiming for a 10s block time on p2poolv2 share
chain.

The problems with P2Pool delta protocols are the state maintained for
all peer connections and tracking txs seen by each node with messages
likes `have_tx`, `losing_tx`. This is a set reconciliation protocol
which consumes a fair amount of bandwidth and requires fragile state
maintenance. The implementation had to include 20 seconds time out
periods to clear state to avoid unbounded memory usage, and often
disconnected peers if stale state was discovered at a peer. The
disconnections and resyncing state from scratch most likely
contributed to the 12% stale rate seen by p2pool.

## Use Minisketch/Erlay/BIP 330

The p2pool delta protocol is a custom set reconciliation
protocol. Pieter Wuille, Gregory Maxwell, and Gleb Naumenko described
Minisketch to efficiently synchronise tx sets on at peers. Their work
eliminates complex fragile state as well as `have_tx` like messages
with tx hashes exchanged and acknowledged by peers.

We propose running an Erlay set reconciliation every two seconds. This
alone does not guarantee that a node receiving a share has all the
transactions included in the share. We therefore the augment the share
message with the transactions we know the receiving peer didn't have
up to the last Erlay sync.

### Txs And Share Messages

We want to keep the share small for propagation and storage. Therefore
we don't include any transactions we suspect the receiver might not
have in the share itself. Instead we send a TxsAndShare package
message.

```
txs_and_share {
   txs: vec![Transaction],
   share: Share
}
```

The receiving peer adds txs to the tx store, validates the share,
stores it locally and forwards it to peers with any txs it suspects
the peers might not have.


## Claude's Conclusion

If the goal is zero uncle rate from missing txs: Erlay + `txs_and_share`
achieves it at equivalent bandwidth to compact blocks.

If the goal is simplicity and fast implementation: compact blocks
achieves nearly the same outcome — the miss rate is low, the uncle
cost is small, and the protocol is stateless and trivially
implementable.

If uncle rate from missing txs is the primary concern and engineering
resources are available: Erlay + `txs_and_share` is the principled
choice. If shipping a correct, simple, maintainable protocol is the
priority: compact blocks is hard to argue against given the marginal
performance difference.

https://claude.ai/share/3e260d13-12ef-423b-be33-d9d6d87e333e

### Note on the conclusion

Claude ran an analysis for bandwidth usage which was more or less
similar. Coupled with the very low expected uncle rate from missing
transactions, it made the conclusion above.

### The uncle cost of a rare round trip

At 200–400ms RTT and a 10-second share interval:
```
uncle_rate_increase = miss_rate × RTT / share_interval
                    = 0.03 × 300ms / 10,000ms
                    = 0.09%
```

At 3% miss rate and 300ms RTT that is 0.09% additional uncle
rate. Tiny.  Compare to p2pool's observed 12%+ stale rate from
stateful protocol failures. Compact blocks with occasional round trips
would have been dramatically better.
