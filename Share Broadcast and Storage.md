## Shares

In P2Pool, we need to send the blocktemplate and the work submitted by
ASICs miners that meet the required difficulty set by the pool.

In p2poolv2 the difficulty adjustment works to keep the share rate at
10s. However, p2poolv2 supports uncle shares. Uncle shares are shares
that meet the pool's network difficulty but would have been orphaned
in the linear sharechain built by the original p2pool.

Leaving aside the discussion on shares, their difficulty and uncles,
we still need to make sure that all peers that receive shares can
validate them to 1) meet network difficulty and 2) the blocktemplates
used by the shares are valid bitcoin blocks and finally 3) the
coinbase for the block pays the right amount to the right p2pool
participants. If any of these conditions is not met, peers receiving
the invalid share will ignore the share and will disconnect from the
misbehaving peer.

## Storing Share and Block Templates

We need to store the block templates that the stratum server uses and
the shares that are found by ASIC miners.

### Which Blocktemplates?

We store and broadcast all blocktemplates that peers use to generate
work for ASICs.

However, we often need to generate blocktemplates at a frequent clip -
as low as once every ten seconds. This is to make sure we keep the
ASICs busy and do not exhaust their nonce space.

Does this mean we store the entire blocktemplate? The entire
transaction data can be pretty large with 1000s of transactions.

Instead, we use a couple of tricks to reduce the amount of data we
save.

1. Using the optimisations from BIP 152, we store only the short
   transaction ids of the transactions.

2. We can further optimise this with only storing the deltas between
   two consecutive blocktemplates. Once a minute, we will reset these
   deltas and instead store the entire blocktemplate again.

3. We also store the parts of coinbase that are different in each
   blocktemplate, if any.
   
The above approach reduces the amount of data we need to store, yet we
save a lot of blocktemplates to validate each received share. Instead,
we propose broadcasting shares as compact blocks and validating them
as they arrive. 

### Broadcast Shares as Compact Blocks

Each share found by a p2poolv2 node is broadcast using compact block
protocol. We provide the same p2p protocol to disseminate compact
blocks as used in bitcoind and further will improve it later using
[bitcoin FIBER](https://bitcoinfibre.org/).

Each compact block is about 20-30kB and broadcast four to five shares
in every ten second interval results in storage requirement of about
(/ (* (* 5 (* 30 1024)) 8640) (* 1024 1024)) = 1.26GB per day.

#### Further Optimisations

The above approach of transmitting compact blocks opens future
optimisations to use techniques developed in FIBER for transmitting
compact blocks efficiently.

It is also relevant here that all the p2poolv2 nodes will be connected
to each other over at most two hops. This information will be shared
by p2poolv2 node with the bitcoin nodes to improve connectivity even
further. See
[addnode](https://developer.bitcoin.org/reference/rpc/addnode.html)
RPC endpoint for bitcoind.

### Which Shares?

There are two levels at which we need to save shares. We plan to
support remote p2pool nodes as the original p2pool evolved to support.

A remote p2pool node is a node run by some who takes on the challenge
of running and maintaining a server for miners who don't want to or
don't have the capacity to run a local p2pool node.

We provide a two tiered share accounting and reporting system:

#### Local View

A node reports the hashrate of all the users and all the workers for
all users. This is generally expected from all pools and some miners
use this as a health monitoring tool for their setup.

This is similar to solostats.ckpool.org, but with all share submitted
to the node by users.

The [p2poolv2/stats](https://github.com/p2poolv2/stats) repository
provides the service to observe the hashrate of the miners on a local
node.

For the local view, we only store shares as tuples of user identifier
and the difficulty. The server validates the difficulty, but doesn't
store all the data required to validate all historical shares - that
will simply be too much data to store. Instead we will provide an API
for third parties to stream all jobs and mining submit messages and
validate the shares accounted for by the node.

Note that the local view doesn't impact the ability to validate all
the share on the P2Poolv2's sharechain - the sharechain is fully
validated as the shares are all bitcoin blocks that can be validated
to match p2poolv2's network difficulty.

#### Global View

A node also has a dashboard reporting the stats on the
sharechain. These include

1. The share chain explorer - like mempool.space.
2. Filter share chain for a user - like solostats.ckpool.org.

The shares on the sharechain be be validated, and all nodes validated
the sharechain as the shares arrive.

