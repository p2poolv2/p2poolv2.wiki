Scaling payout mechanism must wait for the trading system to be
functional. Meanwhile supporting ant miners on testnet5 requires
capping the coinbase to a fixed size of as low as 13 P2TR outputs.

The alternatives considered were a fair few, but these two are the
most salient:

## A Head large miners and single randomly selected tail miner

Pay top 12 miners and then roll up the weight of long tail of miners
into a single output paying a randomly selected miner from the long
tail. The random selection is weighted by the number of shares each
miner has in the PPLNS window.

**Pros**

1. Fair on average: every miner's expected payout equals its PPLNS share.
1. Pays the most miners exactly: 12 in every block.
1. Best for mid-sized miners just inside the top 12, who get their exact
   share with no added variance.
1. Simplest to implement: one weighted draw.

**Cons**

1. The single prize is the whole tail's share, which can be a large part
   of the block.
1. Small miners have a much higher variance.
1. Identical miners are treated differently: some identical Bitaxes land
   in the top 12 and are paid every block, the rest share one prize, and
   the cut-off is decided by an arbitrary tie-break.
1. The single random output makes gaming the random seed profitable,
   even for a miner using a single address. Whichever way we choose
   the seed, the last block is the one to grind on.

## A Head of large miners and multiple randomly selected tail miners

Pay the top N miners and then do weighted random selection of miners
of M tail miners. N + M = total coinbase slots = 13.

In this scheme, N is not fixed. Order miners by number of shares, then
a miner is paid while its share is larger than an even split of what
is left over the remaining slots. The M tail slots are filled with one
evenly spaced weighted draw, seeded by the parent share hash.

### Example

To keep the numbers small, take 4 coinbase slots instead of 13, and six
miners holding 100 shares between them.

**Step 1: pick the head.** Walk down the miners, largest first. A
miner is paid exactly while its shares are more than the shares left
divided by the slots left.

| Miner | Shares | Shares left / slots left | Paid exactly?          |
|-------|--------|--------------------------|------------------------|
| A     | 50     | 100 / 4 = 25             | yes, 50 > 25           |
| B     | 20     | 50 / 3 = 16.7            | yes, 20 > 16.7         |
| C     | 10     | 30 / 2 = 15              | no, 10 < 15: stop here |

So N = 2 (A and B are paid exactly) and M = 2 slots are raffled.

**Step 2: raffle the tail.** The tail is C, D, E and F with 30 shares
between them. Each of the 2 raffle slots pays 30 / 2 = 15 shares' worth.
A miner's chance of winning is its shares divided by the prize, so on
average every miner still receives exactly its shares.

| Miner | Shares | Chance of winning | Average payout |
|-------|--------|-------------------|----------------|
| C     | 10     | 10 / 15 = 67%     | 67% x 15 = 10  |
| D     | 8      | 8 / 15 = 53%      | 53% x 15 = 8   |
| E     | 7      | 7 / 15 = 47%      | 47% x 15 = 7   |
| F     | 5      | 5 / 15 = 33%      | 33% x 15 = 5   |

**The draw.**[1, 2] Picking the 2 winners takes three steps:

1. Line up the tail miners in an order set by the parent share hash,
   giving each a stretch as long as its shares. The 30 shares make a
   line from 0 to 30.
1. Use the parent share hash to pick a starting point between 0 and 15.
   Say it picks 12.
1. Place one point at 12 and a second 15 further on, at 27. Each point
   pays the miner whose stretch it lands in.

| Miner | Shares | Stretch on the line | Point lands here? |
|-------|--------|---------------------|-------------------|
| C     | 10     | 0 to 10             | no                |
| D     | 8      | 10 to 18            | yes, at 12        |
| E     | 7      | 18 to 25            | no                |
| F     | 5      | 25 to 30            | yes, at 27        |

```
0         10      18     25   30
|----C----|---D---|---E--|-F--|
            ^              ^
            12             27
```

D and F win one prize each.

The coinbase in this block pays:

| Output | Pays             |
|--------|------------------|
| A      | 50 shares' worth |
| B      | 20 shares' worth |
| D      | 15 shares' worth |
| F      | 15 shares' worth |

Points 15 apart never both land on a miner smaller than 15, so no
miner wins twice, and there are always exactly 2 winners.

**Pros**

1. Fair on average: every miner's expected payout equals its PPLNS share.
1. Smallest possible prize for the cap: never more than 1/13 of the
   block.
1. Small miners are paid far more often.
1. Lowest variance of any fair rule with the same cap. Ran some
   simulations with Claude on this, and it was very clear on variance
   reduction for miners.
1. Miners large enough to be above the threshold are paid exactly in
   every block, as with a plain proportional split.
1. Nothing to gain from splitting hashrate over many addresses, and
   nothing for a single-address miner to gain from gaming the raffle.
1. When the window holds 13 miners or fewer, everyone is paid exactly
   and there is no raffle.

**Cons**

1. Fewer miners are paid exactly in each block than with a single
   tail miner, so mid-sized miners just below the threshold see more
   variance.
1. More consensus code: a threshold loop and an evenly spaced draw,
   which are easy to get subtly wrong (for example, forcing distinct
   winners breaks fairness).
1. At a cap as small as 13, a large miner splitting its hashrate over
   many addresses can still gain a few percent by gaming the raffle.

## Conclusion: the raffled tail

We went with the second scheme, which we call the raffled tail.

Both schemes are fair on average, so the choice comes down to how the
money arrives. A single tail miner turns the whole tail into one large
prize, which makes small miners wait many times longer and makes
gaming the raffle worth doing. The raffled tail spreads the tail over
as many prizes as the cap allows. On testnet5 that means every device,
down to the smallest Bitaxe, is paid several times a day, and large
miners are still paid exactly in every block.

It activates at share chain height 60,000 on testnet5. Shares below
that height keep the proportional payout, so nodes syncing the chain
validate both.

This is a stopgap for testnet5. A cap of 13 outputs does not serve
small miners on mainnet, where the pool finds about one block a week
instead of 50 a day. Scaling payouts on mainnet waits for the share
trading system.

## References

[1] The draw is [stochastic universal
sampling](https://en.wikipedia.org/wiki/Stochastic_universal_sampling)
(Baker, 1987), known in survey statistics as randomized systematic PPS
sampling.

[2] [Hartley and Rao,
1962](https://www.projecteuclid.org/euclid.aoms/1177704564) one random
offset, evenly spaced pointers, and the order of the miners shuffled
by the parent share hash.
