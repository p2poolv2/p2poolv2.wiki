# Share Chain 

The sharechain in P2Poolv2 is a blockchain of weak compact blocks
mined by participating miners. We call these valid weak blocks the
shares, and since they are in a blockchain we call the chain a
sharechain.

All the shares are weak bitcoin blocks. This means that all the shares
are completely valid bitcoin blocks apart from the small difference
that they are mined at a much lower difficulty than the current
bitcoin network difficulty. Some of these shares will meet the bitcoin
network difficulty and in such cases these shares will become valid
bitcoin blocks.

In the rest of this page we describe the structure of shares, how they
are replicated across the p2p network, our approach to scale the
sharechain with uncle blocks. We also present the amount of data that
needs to be replicated as a function of the number of miners.

# Shares

Each share is a compact block and therefore will be around 30kB in
size. We use compact blocks for shares to keep the bandwidth
requirements at each node to the minimum.

If four to five shares are broadcast over the p2poolv2's network every
ten seconds a node receives a share once and transmit to $log_2(n)$
nodes, or about 11 shares every ten seconds.

The bandwidth required at each node with full 4MB blocks is 
`(* (* (/ (* 11 4) 10.0) 8) 5) = 176 Mbps`

**With compact blocks we need `(* (/ (* (/ (* 11 30) 10.0) 8) 1024) 5) = 1.28 Mbps`.**

Apart from the bandwidth, the storage costs of five full blocks every
10 seconds interval will be `(* (/ (* 5 (* 4 8640)) 1024) 7) = 1.1 TB`
each week.

To keep these bandwidth and storage costs under check, we have to
build p2poolv2 with compact blocks as the shares.

# Replication and Scale

Shares are replicated using the bitcoin p2p protocol with messages
like GETHEADERS, GETDATA, etc. We choose to use the bitcoin protocol
as it is well understood and we can lean on the the community to
enable improvements to p2poolv2.

As we have alluded to earlier, we use uncle blocks to scale the
network to provide five times the slots as a linear chain for
accounting calculation. We keep reorganisation logic simpler by only
considering transactions on the main chain. That is transactions in
uncle blocks are never confirmed. Miners have to publish transactions
until they appear in the main chain.

Our goal is not to scale the transaction rate, but to provide more
slots for shares in the share chain so we can accommodate more miners
on the pool.

As discussed in [[Shares For Small Miners]] a **small miner with two
S91s has a 99.9999996% probability of finding a at least one share in
a two week period**.
