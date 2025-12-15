In P2Pool, we need to send the blocktemplate and the work submitted by
ASICs miners that meet the required difficulty set by the pool.

In p2poolv2 the difficulty adjustment works to keep the share rate at
10s. However, p2poolv2 supports uncle shares. Uncle shares are shares
that meet the pool's network difficulty when added, however, the main
chain continues to build on their sibling instead. These uncles blocks
were orphaned in the linear sharechain built by the original p2pool.

Leaving aside the discussion on shares, their difficulty and uncles,
we still need to make sure that all peers that receive shares can
validate them to 1) meet network difficulty and 2) the blocktemplates
used by the shares are valid bitcoin blocks and finally 3) the
coinbase for the block pays the right amount to the right p2pool
participants. If any of these conditions is not met, peers receiving
the invalid share will ignore the share and potentially even
disconnect from the misbehaving peer.

# Shares

A share is captured as a bitcoin compact block that meets the pool's
network difficulty. Some shares will meet the bitcoin network
difficulty and these shares end up being broadcast to the bitcoin p2p
network and eventually become valid bitcoin blocks.

In other words - shares are weak compact blocks.

We need to store these shares, but we also need to validate any shares
received from peers.

## Broadcast Shares as Compact Blocks

Each share found by a p2poolv2 node is broadcast using compact block
protocol. We provide the same p2p protocol to disseminate compact
blocks as used in bitcoind. Once mature p2poolv2's nodes should
connect to and leverage [FIBER](https://bitcoinfibre.org/) as well.

It is also relevant here that all the p2poolv2 nodes will be connected
to each other over at most two hops. This information will be shared
by p2poolv2 node with the bitcoin nodes to improve connectivity even
further. See
[addnode](https://developer.bitcoin.org/reference/rpc/addnode.html)
RPC endpoint for bitcoind.

In theory, an average of two hops is the latency required to broadcast
a share across the the network. With a thousand nodes in the network
(log 1000 2) ~= 10 connections per node. Our goal is to aim for at
least 50 connections per node and with a 1000 node network we get a
diameter of about two hops.

With a well connected graph where each node connects to 50 other
nodes, and assuming two hop latency for a share, with each latency
assumed to be 300ms, we get expected number of shares per 10s interval
as 1.06 (see [[Expected Number of Shares]]). For the rest of this
discussion we simply assuming one share per 10 second interval.

Each compact block is about 20-30kB and broadcast one share in every
ten second interval results in storage requirement of about (/ (* (*
30 1024) 8640) (* 1024 1024 1024.0)) ~ 250 MB per day. We use as the
average share rate.

## Bandwidth Required

We find the bandwidth required at a node when receiving one share
every ten seconds. Each received share is gossiped to 50 other nodes,
which results in a strong connections between nodes - and gives a high
probabiliy of a strongly connected graph where each node has a path to
each other node.

### Bandwidth Requirement and Latency Concerns

Each node receives one share every ten seconds and has to re-transmit
them to all 50 peers.

Incoming Bandwidth: (* 0.1 30) = 3 kB/s = 24 kbps

Outgoing Bandwidth (50 peers): (* 0.1 30 50) = 150 kB/s = (/ (* 150.0 8) 1024) = 1.2 Mbps

We should add a buffer of the compact block transaction requests with
10% overhead to outgoing bandwidth and this gives us a peak bandwidth
requirement of **1.5 Mbps for outgoing bandwidth**.

However, these shares are not transmitted over a ten second period,
but instead have to be sent out as soon as possible. So instead of
bandwidth required, we work out the latency to transmit a share to 50
peers at various upload bandwidths available.

| Upload Bandwidth </br>(Mbps) | Latency - 1 peer </br>(ms) | Latency - 10 peer </br>(ms) | Latency - 50 peers </br>(ms) |
|:-----------------------------|:---------------------------|-----------------------------|------------------------------|
| 10                           | 24.6                       | 246                         | 1230                         |
| 100                          | 2.4                        | 24                          | 123                          |
| 1000                         | 0.25                       | 2.5                         | 12                           |


Seeing the high latency for smaller bandwidth nodes, we will
dynamically adjust the number of peers in response to the latency of
transmitting messages to peers. We will still maintain a minimum of 10
peers at each node.

We will not drop low bandwidth peers as it hurts the network
connectivity, and we don't want nodes to get into the "chasing
latency" game we saw in the original p2pool. Instead, we are using
uncles so that even if a low latency peer finds a share on the
previous block, it has improved chances of getting paid for the work
when the block is later included as an uncle by a higher latency peer.

# Which Shares?

There are two levels at which we need to save shares. We plan to
support remote p2pool nodes as the original p2pool evolved to support.

A remote p2pool node is a node run by some who takes on the challenge
of running and maintaining a server for miners who don't want to or
don't have the capacity to run a local p2pool node.

We provide a two tiered share accounting and reporting system:

## Local View

A node reports the hashrate of all the users and all the workers for
all users. This is generally expected from all pools and some miners
use this as a health monitoring tool for their setup.

This will be the Grafana based dashboard we already released for
Hydrapool, with all shares submitted to the node by miners directly
connected to this node. Such a dashboard will also end a miner running
a p2poolv2 node to monitor the health of their miners.

For the local view, we store shares as tuples of user identifier, the
difficulty, the extranonces and the merkle root. This lets all users
of a node to validate their proportion of the work on the node. Just
like in Hydrapool we provide an API for third parties to download all
jobs and mining submit messages and validate the shares accounted for
by the node.

Note that the local view doesn't impact the ability to validate all
the share on the P2Poolv2's sharechain - the sharechain is fully
validated as the shares are all bitcoin blocks that can be validated
to match p2poolv2's network difficulty.

## Global View

A node also has a dashboard reporting the stats on the
sharechain. These include

1. The share chain explorer - a Grafana dashboard with all the shares
   in the share chain.
2. Filter share chain for a user - the same view as above filtered for
   a certain miner.
