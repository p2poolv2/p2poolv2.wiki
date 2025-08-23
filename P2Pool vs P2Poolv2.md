## P2Poolv2 - Whats New?

In comparison to P2Pool, our work with v2 is focussed on a few key
goals:

1. Support payouts for miners without consuming block space. see
   [atomic swaps docs](https://github.com/pool2win/p2pool-v2/blob/main/docs/atomic-swap/p2pool-2-lightinig-example.md)
2. Scale the sharechain to reduce the orphan rate, see [[Sharechain Design]].

The above goals are motivated to enable p2pool to scale to enough
miners so that we can meaningfully reduce their variance in payouts.

The above changes are possible because of the evolution of bitcoin
itself to support LN payouts and atomic swaps, as well as the research
and development gone into DAG and uncles based chains.

