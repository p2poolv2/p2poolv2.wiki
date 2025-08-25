## Comparison

P2Poolv2's goal is to enable mining without the centralised control of
a mining pool run by an organisation that can be targeted by
censoring and centralising forces.

As Satoshi said:

> "Governments are good at cutting off the heads of a centrally
controlled networks like Napster, but pure P2P networks like Gnutella
and Tor seem to be holding their own."

## tl;dr

Here's a quick table comparing DATUM and SV2 to P2poolv2.

|                       | DATUM / SV2                | P2Poolv2                               |
|:----------------------|:---------------------------|:---------------------------------------|
| Share accounting      | Centralised                | Decentralised                          |
| Template construction | Can be decentralised       | Decentralised                          |
| Payout                | Custodial for small miners | Non custodial: Coinbase + atomic swaps |


## DATUM and SV2

These are commendable efforts to enable hashers to build their block
templates. However, both the systems leave the share accounting and
payouts in control of a centralised organisation.

Both the protocols have made efforts to allow miners to start
producing shares without requiring an approval of the blocktemplate
from the centralised pool operators.

Yes, they "allow" miners to do start hashing without preapproval.

However, these protocols send the distribution payout from the
centralised server to the template builders. That is, the pay out
distribution is decided by the centralised pools, with the template
builders having no visibility on the share accounting.

In such a setup, the centralised accounting service can stop including
payouts for certain miners. Such a change will only be visible if
share accounting is made transparent, however, even if the share
accounting is transparent, it is already too late for the miner that
is not going to get their payouts from the pool. The image below shows
how the centralised accounting service can stop rewarding shares.

<img src='images/uploads/datum-pplns-accounting.excalidraw.png' width='50%' />

This centralised share accounting remains a potential attack surface.

### Running Centralised Services

Running a centralised service is not free of challenges. One needs
investment to scale out and to protect the service. This usually leads
to providing levers of control to investors whose priorities might
change tomorrow. Or worse still they become an attack vector on the
service.

P2Poolv2 avoids such controls from being exerted on the service.

### Derivatives

All pools built on top of SV2 and DATUM will retain this problem.

<!-- ## Braidpool -->

<!-- Braidpool is an ambitious design that addresses the scale limitations -->
<!-- of the original p2pool by requiring a consistent mempool across mining -->
<!-- nodes' bitcoin nodes.  -->

<!-- In contrast, in P2Poolv2 this part is taken care of on the p2pool's -->
<!-- network using compact blocks for sharing block templates and -->
<!-- broadcasting diffs of templates as they evolve.  -->

<!-- To provide a consistent mempool, Braidpool needs to run a fork of -->
<!-- bitcoin to run a consistent mempool as well as a non-forked bitcoin to -->
<!-- build blocktemplates and publish blocks. -->

<!-- Braidpool's payout mechanism uses the coinbase payout approach just as -->
<!-- P2Poolv2 does. The braidpool payout mechanism might evolve to use LN -->
<!-- atomic swaps as we are doing in P2Poolv2 or there are other approaches -->
<!-- under discussion too. -->

<!-- P2Poolv2 is taking the approach of shipping an early working MVP. The -->
<!-- MVP will release simple sharechain and payout mechanisms, and only -->
<!-- later improve on both the axis as miners and community demand or as -->
<!-- bitcoin evolves. -->
