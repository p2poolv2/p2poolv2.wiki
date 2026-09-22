# P2Poolv2 Testnet4 Launch Plan

## Problem

Testnet4 is under sustained attack exploiting BIP94's 20-minute
minimum difficulty exception. A griefer mines empty diff-1 blocks
every 1201 seconds by inflating timestamps. The real difficulty is ~2
billion. Foundry USA and MARA currently mine with close to a PH/s and
that keeps the difficulty high, disabling anyone else to extend the
chain.

## Solutions Considered

A number of patches have been proposed. They all aim for a softwork so
that people who run non-patched Core will still be able to part of the
chain.

## P2Poolv2 Goals

Our goal is to let the chain proceed with much less hash rate than a
PH/s which is where MARA and Foundary.

For this reason we want to reset difficulty to a 1,000,000. Such that
a few bitaxes can keep the chain moving forward.

We also want to disable diff-1 blocks completely, so that the griefer
can't grief this hard fork.

## Implementation

1. At height 144527, activate the fork.
2. After the activation height do not accept diff-1 blocks, even at
   epoch boundaries. Todo, check why some people do this.
3. At activation height reset difficulty to 1000000.
