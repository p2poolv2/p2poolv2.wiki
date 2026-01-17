There are a number of ways to provide PPLNS payout accounting. This is
relevant for the Hydrapool use case and not so much for P2Poolv2, but
we capture it here as this is reflected in the code base.

## Simple Solution

The simplest one is to store all shares and use a determine the
proportional work done by each miner from the shares in this window.

The problem with the solution is that it requires we store all last N
shares and therefore hardware constraints determine how large an N a
pool can support.

P2Pool implemented this approach. So will P2Poolv2. Largely because
the pool difficulty determines that there is a share every 10
seconds. Unlike in a PPLNS centralised pools where all miner's shares
have to be saved to provide this simple PPLNS accounting. For example,
a pool with 30,000 workers, each worker producing a share every 3
seconds will need to store 10,000 shares every second. It is for this
reason that most centralised pools provide a a score based system.

In this post, I will quickly describe the score based system used by
centralised pools.

## Score Based PPLNS Accounting

The key features here are that:

1. we don't need to store all shares.
2. we can slowly decay the reward given to older shares as opposed to
	abruptly stop rewarding a shares.
	

## Exponential Decay

Definitions:

$S_total$ = global score

$S_{miner[i]}$ = miner score

$\alpha$ = decay factor per share

$N$ = effective PPLNS window size (in shares)

$\alpha = exp(-1 / N)$


The on every share submission, say share from miner $i$:

1. Decay scores using a global multiplier $D$. Initially $D = 1$.
   $D = D * \alpha$
2. Credit the submitting miner
   $S_{miner[i]} += w / D$
   $S_{total} += w / D$

With the above approach, real score = stored_score × D. So all miners’
scores decay automatically as D shrinks. We don't need to update the
score of miners that haven't submitted a share. Only that of the miner
that submitted the share.

We also don't need to reset scores after a block is found. The share
decay continues and miners will be paid for older shares until decay.

### Rescale

As D tends to 0 over time, we need to reset D. The convenient trick
here is to scale all miners scores and total score by D one more time
and reset D to 1. This resets the units and lets us multiple with D
again to scale new shares.

```
for miner in miners:
    S_miner[i] *= D
S_total *= D
D = 1
```

The recommendation is to rescale D this every ~1e6 shares or when D <
1e-20.
