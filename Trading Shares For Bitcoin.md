
# TL;DR

**Note:This is slightly outdated. We will publish an update soon.**

## Miner Trading Experience

We want to provide the equivalent of the following trading experience
to the miner.

1. A Miner starts mining on P2Poolv2 and earns shares on the share
   chain. These earnings are captured as a coinbase output on the
   P2Poolv2 block.
1. The amount on the coinbase is always one, and based on the share
   chain difficulty the work done by a share can be computed.
1. The Miner enters a contract with a market maker to trade P2Poolv2
   coinbase outputs for BTC.
1. At any given time, if the miner has any P2Poolv2 coinbase outputs
   in the current trading window, the miner's P2Poolv2 coinbase
   outputs are traded for BTC.
1. The market maker buys the P2Poolv2 coinbase outputs and when the
   time comes to compute who is paid how much from the pool, the
   market maker gets paid in lieu of the miner who sold their
   coinbases to the market maker.

<img src='images/uploads/trading-shares.png' alt='Trading Coinbases' width='90%'/>

----

# Payout User Story for P2Poolv2

The original P2Pool was a blockchain of shares contributed by
miners. Think of it as a blockchain of bitcoin weak blocks. However,
P2Pool encountered a scaling limitation when bitmain put a limit on
the size of the bitcoin coinbase transaction.

P2Pool used to pay all miners directly from the coinbase, however,
with the limit imposed by bitmain, P2Pool could no longer scale to
accomodate more than a few hundred miners. This was not enough
hashrate for providing any meaningful reduction in payout variance.

To scale P2Pool, we need a payout mechanism that works past this limit
imposed by bitmain on the number of outputs in a coinbase
transaction. In P2Poolv2 we provide transactions on the P2Poolv2
blockchain and then support trading of P2Poolv2 coinbase transactions
for BTC.

By paying only a few market makers, say 10-50 market makers, via
coinbase, and paying other miners when market makers buy their
coinbases, we can scale the payout mechanism of P2Poolv2.

# Background

The original P2Pool was a blockchain where each block is a share mined
by a miner.

The miner built their own blocktemplate and broadcast it. All other
miners validated the shares the miner broadcasts as solutions for the
blocktemplate.

## P2Poolv2's sharechain

The v2 sharechain is exactly the above, with two differences:

1. Transactions support on the sharechain. These transactions are
   structured exactly as bitcoin - using Script and the UTXO model. We
   use rust-bitcoin to implement these, in effort to be as close to
   bitcoin as possible.

1. The coinbase of each block has a single output, paying the miner an
   amount derived from their share of the pool's hashrate - we use
   PPLNS here.

<img src='images/uploads/trading-shares-pool-txs.png' alt='P2Poolv2 and Bitcoin Blocks' width='75%'/>

## P2Poolv2's Payout Structure

In P2Poolv2 miners with largest hashrate share are paid via the
coinbase and the others have to trade their coinbases with market
makers (or the largest miners) to get BTC for their shares.

The figure below shows a coinbase from P2Poolv2 where the market
makers are paid from the pool coinbase. The miners instead are paid
out when they trade their P2Poolv2 coinbase outputs for BTC.

<img src='images/uploads/trading-shares-coinbase-tx.png' alt='P2Poolv2 Coinbase Tx' width='25%'/>

## Trading Window for P2Poolv2 Coinbases

There are a couple of constraints that we need to keep in mind when
enabling the trade of p2pool coinbase for BTC.

1. A P2Poolv2 coinbase maturity. The coinbases can be traded after a
   day's worth of blocks. Given blocks are every 30s on P2Poolv2, we
   have to wait for 2880 blocks before the coinbases can be spent.
2. PPLNS accounting window. After a certain depth, coinbases can no
   longer be traded as the shares are they are no longer used for
   calculating payout distributions for the next bitcoin coinbase.

Coinbase maturity is required just like in bitcoin, to avoid miners
from selling their shares and then reorging the chain. We keep this
close to a day like in bitcoin to protect against such reorg attacks.

The accounting window is required as once PPLNS window moves past a
depth, the share no longer is taken into account when deciding on the
payout distribution for the block being mined.

The figure below shows the trading window, with 100 block maturity and
two week long PPLNS window. The times are shown as bitcoin heights.

<img src='images/uploads/trading-shares-window-includes-pplns-window.excalidraw.png' alt='Trading Window' width='90%'/>

## Conclusion

Trading shares for BTC enables P2Poolv2 to over come any coinbase size
limitations imposed by mining firmwares. It also enables futures
contracts for hashrate albeit with a very short delivery window.
