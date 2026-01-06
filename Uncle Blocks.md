# Uncle Blocks

**A block can be referenced by multiple blocks as uncle blocks.** This
can happen naturally as shares are mined concurrently at different
miners.

If we reject the shares that refer to a block that has already been
included as an uncle or don't give the uncle referral bonus, then
miners have the incentive to exclude references to any uncles. The
risk of losing a potential share will be higher than the reward bonus
from including a reference to an uncle.

Here are the rules for referencing uncle blocks:

1. Each share can reference up to three uncle blocks, i.e. blocks not on
the main chain.
2. Uncles can be referenced up to maximum of three depth from the tip.
3. Uncle blocks are not on the main chain.

In the image below, `u` is an uncle block. It is referenced by `q` and
`m`. `r` is a fork point as its parent is `p`, but it still refers to
uncle `u`.

<img src='uncles.png' alt='P2Poolv2 Uncle Blocks'/>

In the case of a fork, built on top of `u` all the uncle relationships
on the older main chain are no longer taken into account for payout
distribution. This is show inn in the image below.

<img src='uncles-fork.png' alt='P2Poolv2 Uncle Blocks'/>
