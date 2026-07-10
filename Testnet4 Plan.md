# P2Poolv2 Testnet4 Launch Plan

## Problem

Testnet4 is under sustained attack exploiting BIP94's 20-minute
minimum difficulty exception. A griefer mines empty diff-1 blocks every
1201 seconds by inflating timestamps, filling ~92% of the chain with
blocks containing zero transactions. The real difficulty is ~2 billion,
but normal block production is suppressed. Foundry USA and MARA
currently mine ~36 real-difficulty blocks per epoch (~7.6% of all
blocks) at an estimated combined ~869 TH/s. Their blocks carry
transactions but the chain remains dominated by empty diff-1 blocks.

## Goal

Launch P2Poolv2 on testnet4, demonstrate decentralized mining with
real-difficulty blocks, and transition to a patched chain that
permanently eliminates the diff-1 exploit.

## Approach

### Step 1 -- Prove P2Poolv2 on the current chain (July-August 2026)

Rent 100 TH/s of SHA256 hashrate and point it at P2Poolv2 running
on the standard testnet4 chain (no patch).

How it works:
- The griefer's inflated timestamps mean our blocks always have
  timestamps BEFORE the previous block's timestamp.
- The 20-minute rule never fires for our blocks (negative time
  delta). The walk-back code returns real difficulty (~2B).
- Each P2Poolv2 block carries 2 billion times more chainwork than a
  diff-1 block. Any competing diff-1 block at the same height is
  reorged out regardless of propagation timing.
- Our blocks include mempool transactions, confirming real activity.

Expected results:
- ~1 block per day (~28 blocks over 4 weeks)
- Each block confirms pending testnet4 transactions
- P2Poolv2 share chain and payout logic validated end-to-end
- Demonstrates P2Poolv2 working on a live adversarial network

Cost: $3.12/day, ~$87 for a 4-week run.

Duration: 4 weeks starting mid-July 2026.

Success criteria:
- P2Poolv2 finds >= 20 real-difficulty blocks in 4 weeks
- All blocks accepted into the canonical chain
- P2Pool share chain tracks shares and pays out correctly
- At least one miner besides the rental is contributing shares

### Step 2 -- Patch and fork at epoch boundary (August 2026)

Deploy a patched Bitcoin Core (based on v31) that disables the
20-minute minimum difficulty exception after a specific block height.
Target epoch boundary: height 147168 (~August 10, 2026).

The patch (github.com/p2poolv2/bitcoin):
- Add nMinDiffDisableHeight consensus parameter
- Set nMinDiffDisableHeight = 147168 for testnet4
- Gate the 20-minute rule and PermittedDifficultyTransition
  on height < nMinDiffDisableHeight
- At the fork height, reset difficulty to 1,000,000 (not diff-1)

Why reset to 1,000,000 instead of 1: the patch disables the
20-minute minimum difficulty exception, which means blocks with
nBits matching diff-1 (nProofOfWorkLimit) would require the walk-back
difficulty after the fork. A reset to exactly diff-1 would conflict
with the patch logic. Resetting to 1,000,000 avoids this: it is low
enough for any hashrate to mine but clearly distinct from the
minimum difficulty special case.

Why the fork height must be a retarget boundary: after the fork, the
20-minute walk-back code is no longer executed. Non-retarget blocks
simply inherit the previous block's nBits. At a retarget boundary, the
difficulty is computed fresh from the epoch's timing, giving a clean
starting point. At a non-retarget height, the fork would inherit
whatever nBits the previous block had -- potentially diff-1 from an
attacker block, propagating diff-1 indefinitely.

Coordinate with Foundry USA and MARA:
- Ask them to run the patched bitcoind
- Their ~869 TH/s mines through the first epoch rapidly
- After a few retargets, difficulty stabilizes at ~121M with
  10-minute blocks

What happens at height 147168:
- Difficulty resets to 1,000,000 at the fork point
- The 20-minute exception is disabled: all subsequent blocks must
  meet real difficulty regardless of timestamp gaps
- Attacker's diff-1 blocks are consensus-invalid on the fork
- Normal retarget ramps difficulty up to match available hashrate

Ramp-up to equilibrium with difficulty reset to 1,000,000:

| Scenario                    | First epoch  | Epochs to equilibrium |
|-----------------------------|--------------|----------------------|
| Foundry/MARA (869 TH/s)    | 3 hours      | ~4 epochs (~2 days)  |
| 100 TH/s rental            | 1 day        | ~5 epochs (~12 days) |
| 10 TH/s rental             | 10 days      | ~6 epochs (~2 months)|

Note: standard (unpatched) nodes will NOT follow the fork. The patch
changes what nBits value GetNextWorkRequired returns, so blocks mined
by patched nodes fail the exact nBits match on standard nodes whenever
the timestamp gap exceeds 20 minutes. The patched chain is a separate
network from height 147168 onward, sharing genesis and history up to
147167.

Duration: Patch distribution and coordination in late July.
Fork activates ~August 10 at height 147168.

Success criteria:
- Patched chain rejects all diff-1 blocks after fork height
- Difficulty ramps up and stabilizes at ~10 minute block intervals
- Zero empty/griefer blocks on the patched chain
- P2Poolv2 miners producing blocks with transactions

## Expected Outcomes

Step 1 delivers:
- Public proof that P2Poolv2 finds real-difficulty blocks on testnet4
- Confidence for miners to point hashrate at P2Poolv2
- End-to-end validation of the share chain and payout system

Step 2 delivers:
- A testnet4 chain free of the diff-1 exploit
- Reliable 10-minute blocks with real transactions
- A clean environment for P2Poolv2 development and testing

## Total Expense

All cost estimates use the Braiins hashrate marketplace price of
$31,182.10 per EH/s/day ($0.031182 per TH/s/day) as of July 2026.

| Item                                     | Cost         |
|------------------------------------------|--------------|
| Step 1: 100 TH/s rental, 4 weeks        | ~$87         |
| Step 2 (Foundry/MARA switch)             | $0           |
| Step 2 (100 TH/s fallback, 2 months)    | ~$187        |
| Patch development and testing            | Done         |
| **Total (Foundry/MARA cooperate)**       | **~$87**     |
| **Total (self-fund fallback)**           | **~$274**    |
