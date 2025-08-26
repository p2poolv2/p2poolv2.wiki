# tl;dr 

We conclude that a p2poolv2 instance should target to support 1000
mining sites, or 1000 peers.

The above number is a requirement if all miners run p2poolv2
nodes. However, we know from the original p2pool that often a number
of mining sites got together under an umbrella of a single p2pool
node. So this 1000 number can be lower, but we set ourselves a goal
to support a 1000 node p2p network.

# Number of Miners Needed for 1% Hashrate (2025 estimates)?

The total hashrate in August 2025 is hovering around 1000 Eh/s or a
billion tera hashes.

Conservatively assume a 100 Th/s average hashrate per machine.

This gives us an estimate total number of machines close to billion /
100 = 10 million machines globally.

This number is most likely higher with a lower average hashrate per
machine. But let's conservatively assume we have 10 million ASICs
miners globally.

For 1% global hashrate, we need 100,000 ASICs machines.

** Assuming we attract miners with an average of 100 ASIC machines, i.e. we start from relatively small mining farms, we need to support 1000 miners per p2pool instance. **

# Why is This Number Important?

This number tells us the approximate size of p2p network we need to
support, as well as the amount of traffic we can generate per peer and
the amount of traffic we will need to process per peer.

We will see the number "1000 miners" in a lot more of these wiki
pages.
