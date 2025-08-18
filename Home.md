
The wiki captures the motivation for P2Poolv2, lays out the plan for
building P2Poolv2 and finally presents the system design.

## Quick Start

To run a node

[Install just](https://github.com/casey/just?tab=readme-ov-file#packages) and run a local node:

```
just run
```

The above will use the default config file `config.toml`. You need to be running a local bitcoin node that the p2pool node will talk to.

We also support a local signet for testing and development purposes. There is a docker setup for a signet that p2pool can easily talk to.

To run bitcoin signet for testing/development:

```
cd docker
docker compose build
./run-p2pool.sh signet bitcoind
```

docker compose build will also build other containers for cpuminer and ckpool, which 
 
To run multiple local nodes for development and testing, see [[Multiple Development Nodes]].

## Motivation

Bitcoin mining pools are centralisation pressure in the bitcoin mining
industry. We need an open source software stack that can be run by
participants to fulfil the role of mining pool.

P2Poolv2 is rebooting the original P2Pool for bitcoin with latest
facilities available in bitcoin and uses modern programming languages
and libraries like rust-bitcoin.

At a very high level, P2Poolv2 does the following

### ShareChain

Builds a blockchain of mining shares, where all the shares produced by
all miners are replicated at all the nodes. The accounting of work
done by miners to determine payouts is run by all participating nodes,
so no centralised entity controls this accounting.

### Non Custodial Payouts

The payouts are made through the bitcoin block's coinbase, so miners
are always in control of their rewards. Miners can sell their shares
to other parties in exchange of bitcoin. The buyers of the shares then
control the reward from the bitcoin coinbase.

Follow the links to read more.

[[Plan]]

[[System Design]]

[[Sharechain Design]]

[[Developer Setup Notes]]

[[Multiple Development Nodes]]

[[Presentations]]
