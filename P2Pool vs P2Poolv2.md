# Original P2Pool

The original [P2Pool](http://p2pool.in/) was developed in Python, used
a linear share chain and payout miners directly from coinbase outputs.

Some of the biggest complaints miners had about P2Pool were:

1. [Orphan blocks](https://bitcointalk.org/index.php?topic=153232.0) -
   P2Pool ran into high latency issues and since it used a linear
   chain, the number of orphan blocks increased as more miners joined
   the pool. When P2Pool was first built, mechanisms like uncle blocks
   and DAGs had not yet deployed in production, so these were
   understandably not used by P2Pool.
   
2. [Incorrect hashrate reporting per
   miner](https://bitcointalk.org/index.php?topic=413112.0) - P2Pool
   didn't use per miner vardiff and only used the entire pool's
   difficulty in stratum work, resulting in low sample rate for
   estimating miner hashrate. Low estimates of hashrate confused
   miners into thinking P2Pool wasn't working correctly.
   
3. [Payout ate into block
   space](https://bitcointalk.org/index.php?topic=2135429) - P2Pool
   paid miners directly from the coinbase. In the P2Pool era, bitcoin
   hadn't yet developed Lightning Network or Ark to scale payouts
   using L2 trading. The use of block space to pay miners lead to hard
   economical limits on how large a pool could grow and thus how much
   variance reduction the pool could offer.

4. [Code Complexity](https://github.com/p2pool/p2pool) - With older
   style python code (pre python3) and zero test coverage the P2Pool
   code base was very hard to maintain and extend, which meant P2Pool
   couldn't innovate as bitcoin evolved.

# P2Poolv2 - How Do We Solve These Problems

P2Poolv2 rebuilds P2Pool from the ground with a completely new design
that is informed by the challenges P2Pool faced. The details of the
[[Sharechain Design]] are described in a separate page. In this page
we describe the design choices made by P2Poolv2 that help address the
challenges faced by P2Pool.

# DAG of Shares

P2Poolv2 uses a DAG of shares where each share can refer to uncle
shares. By using uncle shares we reduce the number of orphan shares
and enable a larger number of miners to participate in the pool. As
more miners can join the pool, the hashrate goes up and pool's
variance is further reduced.

The [[Uncle Blocks]] page describes uncle shares in details. Here we
mention some of the salient characteristics:

1. A share can refer to at most three uncle shares,
2. Each uncle is rewarded for the work down with a 10% discount,
3. Each referring share receives a 10% bonus for referring to an
   uncle, and
4. Each uncle can be included as an uncle only by a single share.

The uncle mechanism reduces the chances of miner's work not being
rewarded due to latency or sudden fluctuations in pool hashrate as
large miners join or leave.

# Stratum With Local Vardiff

P2Pool did not use a local vardiff per miner and only used the entire
pool difficulty for each attached miner. This resulted in very poor
estimates for the miner hashrate leaving miners disillusioned with
P2Pool, thinking the stratum implementation didn't work properly.

We have a working Stratum v1 implementation that deploys vardiff for
each miner connected to a P2Poolv2 node. The target share time for
local node is 3s for each miner. This is the target share time used in
CKPool and enables a high precision of hashrate reporting for each
miner connected to P2Poolv2.

By separating the local dashboard that reports each miner's hashrate
from a global network wide dashboard we can report individual miner
hashrate and track global pool performance in different dashboards.

<img src='images/uploads/worker-hashrate.png' alt='Accurate Worker Hashrate Reporting' width='90%'/>

*Accurate Worker Hashrate in P2Poolv2 Local Dashboard*


# Sharechain with Script Transaction Support

P2Pool's direct coinbase payouts imposed an economic limit on the
number of miners the pool could grow to. There has been work done to
mitigate this concern. The most thought out solution we have come
across is the Belcher payment channels proposal and we briefly discuss
that here before describing P2Poolv2's approach.

Chris Belcher
[explains](https://bitcointalk.org/index.php?topic=2135429) the issue
of P2Pool's payout scalability limitation in detail and argues for a
constant size payout solution. Belcher proposed a payment channels
based solution which was dependent on hubs to orchestrate channel
management and liquidity management. Belcher acknowledged the
dependence on hubs as a problem and proposed a tiered approach of hubs
to tackle the issue. I incorporated that proposal into a DAG based
share chain to propose a [version of
Braidpool](https://github.com/pool2win/braidpool/blob/8d0724f9fb191ddbd5e02afa20f847fc0249f128/proposal/proposal.pdf).

I later elaborated the Braidpool proposal into
[Radpool](https://radpool.xyz) to replace the centralised hub in
Belcher's proposal with a PoW backed federation.

After these long detours, the suggestion by Matt Corallo to provide a
share chain coinbase output as a tradable asset made a lot more
sense. 

Matt's idea is that if we build a share chain that supports Script and
UTXO based bitcoin like transactions. Further if each share has a
share chain coinbase rewarding the miner with a share chain output,
then we can build solutions where miners can trade their hashrate
represented as share chain outputs for BTC.

One early solution we are building is that the top N miners are paid
for their work directly in the bitcoin coinbase and the other smaller
miners trade their share chain outputs with the larger miners (or even
other market makers) for BTC. This is the central idea in P2Poolv2's
payment mechanism.

[[Sharechain Design]] captures the design of P2Poolv2 share chain and
[[Payout mechanism - Trading Shares For Bitcoin]] explains how the share trading market
will be developed on P2Poolv2's sharechain. [[Shares For Small Miners]]
shows how even small home miners can earn a share once every
two weeks with a high probability, making sure they get at least one
share to sell for BTC in a two week window.

# Rust and Industry Standard Software Practices

P2Pool suffered from the problem of building a system programming
product using Python when the programming language system was still
not ready for systems programming. The lack of testing frameworks and
asyncio frameworks in 2010s resulted in a complicated code base that
didn't have proper test coverage. As the complexity grew the code base
became harder to extend and change. Even as the problems with the
design became clear, it was hard to change P2Pool. Adding support for
transactions and layer two solutions will be very hard on the P2Pool's
python code base.

With mature Rust bitcoin ecosystem, robust support for testing and
async frameworks, we have a fantastic opportunity to reboot
P2Poolv2. This reboot will address the problems faced by P2Pool and
build a code base that can be maintained and extended as bitcoin
continues to evolve.
