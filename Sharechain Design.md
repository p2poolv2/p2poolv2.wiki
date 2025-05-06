
The sharechain in P2Poolvs is a blockchain of valid weak blocks mined
by participating miners. We call these valid weak blocks the shares,
and since they are in a blockchain we call the chain a sharechain.

All the shares are weak bitcoin blocks. This means that all the shares
are completely valid bitcoin blocks apart from the small difference
that they are mined at a much lower difficulty than the current
bitcoin network difficulty.

In the rest of this page we describe the structure of shares, how they
are replicated across the p2p network, our approach to scale the
sharechain. We also present the amount of data that needs to be
replicated as a function of the number of miners, the difficulty
adjustment for controlling the rate of shares included in the share
chain.

## Shares

Here is a simple flow chart:

```mermaid
graph TD;
    A-->B;
    A-->C;
    B-->D;
    C-->D;
```

- share definition
- replication
- difficulty adjustment
- eventual consistency
- BFT Consensus
- compact blocks 
- Data volume sent and received

Aux

- Share rate for small miners
- Scaling the sharechain
