Welcome to the P2Poolv2 wiki. The sidebar lists every page, grouped by
topic. Reach us on our chat at [Matrix](https://matrix.to/#/#p2poolv2:matrix.org).
Visit our github project: [Reboot P2Pool](https://github.com/orgs/p2poolv2/projects/1).

---

## New here?

Start with [[System Design]] for the overview, then [[P2Pool vs P2Poolv2]]
for what we change and why. From there:

- [[Sharechain Design]] — how shares chain together, and the core data structure
- [[Payout mechanism - Trading Shares For Bitcoin]] — how miners get paid, non custodially
- [[Shares For Small Miners]] — what participating looks like if you are not a large miner
- [[Developer Setup Notes]] — to get a node running locally

Every page is listed in the sidebar, grouped by topic.

---

# Quick Start

To run a node

[Install just](https://github.com/casey/just?tab=readme-ov-file#packages) and run a local node:

```
just run
```

The above will use the default config file `config.toml`. You need to
be running a local bitcoin node that the p2pool node will talk to.

We also support a local signet for testing and development
purposes. There is a docker setup for a signet that p2pool can easily
talk to.

To run bitcoin signet for testing/development:

```
cd docker
docker compose build
./run-p2pool.sh signet bitcoind
```

docker compose build will also build other containers for cpuminer and ckpool, which 
 
To run multiple local nodes for development and testing, see [[Multiple Development Nodes]].

# Motivation

Bitcoin mining pools are centralisation pressure in the bitcoin mining
industry. We need an open source software stack that can be run by
participants to fulfil the role of mining pool.

P2Poolv2 is rebooting the original P2Pool for bitcoin with latest
facilities available in bitcoin and uses modern programming languages
and libraries like rust-bitcoin.

At a very high level, P2Poolv2 does the following

## Sharechain

Builds a blockchain of mining shares, where all the shares produced by
all miners are replicated at all the nodes. The accounting of work
done by miners to determine payouts is run by all participating nodes,
so no centralised entity controls this accounting, and all
participants can independently compute the rewards due to all miners.

The share chain support uncle blocks to reduce the number of orphan
blocks.

<img src='images/uploads/uncles-chain.excalidraw.png' alt='Sharechain uncles' width='50%'/>

## Sharechain Blocks

Each share chain block contains a bitcoin block or enough data to
build the bitcoin block it mined. Apart from pointing to the bitcoin
block, the share also has the coinbase for the miner who mined the
share as and a set of transactions for the sharechain.

<img src='images/uploads/sharechain-block.excalidraw.png' alt='Sharechain block' width='50%'/>

The transaction support on sharechain enables miners to trade their
shares with other miners or market makers in a non-custodial manner as
described next.

### Non Custodial Payouts

The payouts are made through the bitcoin block's coinbase, so miners
are always in control of their rewards. Miners can sell their shares
to other parties in exchange of bitcoin. The buyers of the shares then
control the reward from the bitcoin coinbase.

The atomic swap workflow is described
[here](https://github.com/pool2win/p2pool-v2/blob/main/docs/atomic-swap/p2pool-2-lightinig-example.md)

The scripts that enable the atomic swap over LN are described
[here](https://github.com/pool2win/p2pool-v2/blob/main/docs/atomic-swap/htlc_scripts.md).
