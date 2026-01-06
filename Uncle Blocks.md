An uncle block is a block that failed the race to be the top of the
main chain. Miners instead refer to the uncle blocks and are rewarded
for doing so. This incentive makes the DAG of share blocks stronger as
a block that loses the race to be the tip still gets rewarded for the
work done.

A block can be referenced by multiple blocks as uncle blocks. This can
happen naturally as shares are mined concurrently at different miners.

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
4. A block can't refer to an uncle or an ancestor.

In the image below, `u` is an uncle block. It is referenced by
`q`. `r` is a fork point as its parent is `p`, but it still refers to
uncle `u`. `l` can not refer to `u` as `l`s parent `q` refers to `u`
already.

<img src='uncles.png' alt='P2Poolv2 Uncle Blocks'/>

In the case of a fork, built on top of `u` all the uncle relationships
on the older main chain are no longer taken into account for payout
distribution. This is shown in the image below.

<img src='uncles-fork.png' alt='P2Poolv2 Uncle Blocks With Fork'/>

## PPLNS Rewards

All shares that include uncle blocks receive an bonus for doing
so. The incentive is that all shares will maximally include uncles,
making the DAG stronger.

**Uncle blocks are included in the PPLNS accounting with a 90%
weight**. That is uncle blocks are discounted by 10%.

When collecting shares for PPLNS accounting, we include the uncle
blocks and **include the entire weight of the uncle blocks while
traversing the DAG of shares**.

## Difficulty Adjustment and Uncle Blocks

Each block in the DAG tracks the cumulative work done up to that
block, we call it `chain work` in the code base.

Each block's chain work includes the work done by the uncles it refers
to. Therefore, we pay for the work done in the uncles and we track the
work done as the chain work too.

For difficulty adjustment this means when look at the cumulative
difficulty of the chain. So the total difficulty up to a block
includes the sum of work done along the main chain and all the uncle
blocks referenced from the main chain blocks.

## Transactions

Transactions in the uncle blocks are not confirmed. So spends in uncle
blocks are not considered valid. Also, any outputs created in uncle
blocks are not spendable.

However, since we reward uncle blocks for the work, the coinbases of
the uncle blocks are spendable. No other outputs generated in uncle
block are spendable.
