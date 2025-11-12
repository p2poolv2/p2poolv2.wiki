# Rebuilding Blocks From Received Compact Block Shares

P2Poolv2 broadcasts shares as Compact Blocks. We need to provide a way
for receiving peers to construct a block from a received compact
block. That is, we need a way for receiving peers to request
transactions in a received share that they don't have.

## tl;dr

We use an existing store of block templates at each node to serve any
getblktxn requests. We already have a store of block templates for
stratum v1 implementation, and we augment this with any transactions
requested using getblktxn.

## Using Block Template Transaction Pool

Recall that a sending peer has access to all the transactions that
were included in a share it sends. This is because each share is
built from a block template with all the transactions included.

P2Poolv2 nodes currently store block templates for building bitcoin
blocks for validation and/or submitting them to bitcoin. We leverage
the fact that these templates are stored for a long enough period and
missing transactions requested by their peers can be served from this
store.

The sequence diagram below shows the interaction, where P2Poolv2 nodes
interact to build blocks from compact blocks.

The diagram uses the notion of a "txn pool" to capture the set of
transactions available from the block templates the nodes received
from their bitcoin node or while reconstituting a block from a compact
block. In our implementation, these transactions might or might not be
the same data store. However, at an abstract level, all these
transactions appear to be in the node's pool of transactions.

```mermaid
sequenceDiagram

box Node A
participant BA as bitcoin node
participant PA as P2Poolv2 node
end

box Node B
participant PB as P2Poolv2 node
participant BB as bitcoin node
end

box Node C
participant PC as P2Poolv2 node
participant BC as bitcoin node
end

PA ->> BA: GetBlockTemplate
BA ->> PA: Block template
PA ->> PA: Add template txns to txn pool

PA -->> PB: Send new share (cmpctblk)
activate PB
PB ->> PB: Query txn pool
PB ->> PB: Build list of missing txns
loop For each missing Txn
    PB -->>+ PA: Get Missing Txn (getblktxn)
    PA ->> PA: Query txn pool
    PA -->>- PB: Missing Txn (blktxn)
    PB ->> PB: Add to txn pool
end
    alt Difficulty > bitcoin difficulty
	PB ->> BB: GetBlockTemplate (proposal)
	BB ->> PB: Validation result
    else Difficulty > pool difficulty
	PB ->> BB: submitblock
	BB ->> PB: Submit result
    end
    PB ->> PC: Forward received share
    deactivate PB
    loop Every 30 minutes
	PA ->> PA: Prune txn pool
	PB ->> PB: Prune txn pool
    end
```

## Storage Requirements

In our current implementation we generate new block templates on each
node every five seconds, and we retain them for 15 minutes. We can
tweak these parameters, but for now, we store (* 12 15) = 180 block
templates on each node. This buffer is kept large as it is not a large
requirement and we don't want to be caught off guard by a problematic
worker.

To implement the compact block design described above, we need to
augment the block templates store with any transactions retrieved with
getblktxn. We haven't worked the numbers out yet, but instinctively it
should be a fraction of the transactions in the 180 block transactions
we store for the stratum implementation.
