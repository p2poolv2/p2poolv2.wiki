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
to each other over a small number of hops (see [Number of
Hops](#number-of-hops) below). This information will be shared
by p2poolv2 node with the bitcoin nodes to improve connectivity even
further. See
[addnode](https://developer.bitcoin.org/reference/rpc/addnode.html)
RPC endpoint for bitcoind.

### Number of Hops

We model the p2poolv2 network as a random $r$-regular graph: $n$
nodes, each with $r$ peers. The diameter of this graph is the number
of hops a share needs to reach the farthest node.

We use the bounds proved by Bollobás and Fernandez de la Vega for
almost every $r$-regular graph of order $n$, with $r \ge 3$ fixed and
$n \to \infty$:

> **Theorem 1.** Let $r \ge 3$ and $\varepsilon > 0$ be fixed and
> define $d = d(n)$ as the least integer satisfying
> $$(r-1)^{d-1} \ge (2+\varepsilon)\, r n \log n.$$
> Then a.e. $r$-regular graph of order $n$ has diameter at most $d$.
>
> **Theorem 3.** The diameter of a.e. $r$-regular graph of order $n$
> is at least
> $$\lfloor \log_{r-1} n \rfloor + \left\lfloor \log_{r-1} \log n -
> \log_{r-1} \frac{6r}{r-2} \right\rfloor + 1.$$
>
> — B. Bollobás and W. Fernandez de la Vega, "The diameter of random
> regular graphs", *Combinatorica* 2(2), 1982, pp. 125–134.

Together these give
$\text{diam} = \log_{r-1} n + \log_{r-1} \log n + O(1)$.

The paper closes with a conjecture, not proved there, that for large
$r$ the diameter lies between $d_1$, the largest integer with
$r(r-1)^{d_1-1} \le (2-\varepsilon)\, n \log n$, and $d_2$, the
smallest integer with $r(r-1)^{d_2-1} \ge (2+\varepsilon)\, n \log n$.

Applying these with $\log$ as the natural log and $\varepsilon \to 0$:

| Nodes $n$ | Peers $r$ | Lower bound (Thm 3) | Upper bound (Thm 1) | Conjectured range |
|:----------|:----------|:--------------------|:--------------------|:------------------|
| 1,000     | 10        | 3                   | 7                   | 4–5               |
| 1,000     | 20        | 3                   | 6                   | 3–4               |
| 1,000     | 33        | 2                   | 5                   | 2–3               |
| 10,000    | 10        | 5                   | 8                   | 5–6               |
| 10,000    | 20        | 4                   | 7                   | 4–5               |
| 10,000    | 33        | 3                   | 6                   | 3–4               |

The theorems are asymptotic, so at a thousand nodes the bounds are
indicative only, and the proved bounds are wide. With 10 peers per
node, a share needs between 3 and 7 hops to reach every node in a 1000
node network, and probably 4 or 5.

A diameter of two hops is not reachable with a practical number of
peers. Even the conjectured bound needs $r(r-1) \ge 2 n \log n$, or
about 119 peers per node for 1000 nodes.

Here $r$ is the total number of connections a share is relayed over,
inbound and outbound together, not just the connections a node dials.

Network size enters through $\log_{r-1} n$: each ten-fold increase in
$n$ adds about one hop.

With a well connected graph where each node connects to 10 other
nodes, and assuming two hop latency for a share, with each latency
assumed to be 300ms, we get expected number of shares per 10s interval
as 1.06 (see [[Expected Number of Shares]]). For the rest of this
discussion we simply assuming one share per 10 second interval.

Each compact block is about 20-30kB and broadcast one share in every
ten second interval results in storage requirement of about `(/ (* 30
8640) 1024.0)` ~ `250 MB` per day using 30kB size. This is around `(*
250 14)` 3.5GB for a fortnight worth of shares. We use as the average
share rate. Two weeks is our PPLNS window we always retain data for,
see [[Pruning]].

## Bandwidth Required

We find the bandwidth required at a node when receiving one share
every ten seconds. Each received share is gossiped to 10 other nodes,
which results in a strong connections between nodes - and gives a high
probabiliy of a strongly connected graph where each node has a path to
each other node.

### Bandwidth Requirement and Latency Concerns

Each node receives one share every ten seconds and has to re-transmit
them to all 10 peers.

Incoming Bandwidth: `(/ 30 10) = 3 kB/s = 24 kbps`

Outgoing Bandwidth (10 peers): `(* 0.1 30 10) = 30 kB/s = (/ (* 30.0 8) 1024) = 0.23 Mbps`

We should add a buffer of the compact block transaction requests with
10% overhead to outgoing bandwidth and this gives us a average bandwidth
requirement of **0.25 Mbps for outgoing bandwidth**.

However, these shares are not transmitted over a ten second period,
but instead have to be sent out as soon as possible. So instead of
bandwidth required, we work out the latency to transmit a share to 10
peers at various upload bandwidths available.

With 10 peers, at various uplink bandwidths the latency to broadcast a
compact to the last peer is:

| Upload Bandwidth </br>(Mbps) | Latency - 10 peer </br>(ms)                     |
|:-----------------------------|:------------------------------------------------|
| 10                           | `(* (/ (/ (* 10 30 8 ) 1024) 10.0) 1000)` = 200 |
| 100                          | 20                                              |
| 1000                         | 2                                               |

With 100Mbps we still have a latency of 20ms before the last peer is
sent the compact block.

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
of a node validate their proportion of the work on the node.

Note that the local view doesn't impact the ability to validate all
the share on the P2Poolv2's sharechain - the sharechain is fully
validated as the shares are all bitcoin blocks that can be validated
to match p2poolv2's network difficulty.

[TODO: Add screenshot]

## Global View

A node also has a dashboard reporting the stats on the
sharechain. These include

1. The share chain explorer - a Grafana dashboard with all the shares
   in the share chain.
2. Filter share chain for a user - the same view as above filtered for
   a certain miner.

[TODO: Add screenshot]
