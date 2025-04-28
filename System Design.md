
P2Poolv2 is designed to use FOSS components available and to provide
components that can be used to build FOSS mining pools with various
configurations of payout and consensus mechanism, if required.

At a high level, P2Poolv2 is composed of the following components.

1. Stratum server - we are using ckpool here.
2. Controller node - the p2poolv2 controller node that communicates
   with the stratum node and any other parties if required. In the
   case of p2poolv2 the other parties are the other miners working on
   the pool.

The image below shows the interaction between the two components.

![Component Interaction](./overview.excalidraw.png "P2Poolv2 Component
Interaction")

The controller node has the following responsibilities.

1. Accept shares from stratum server.
2. Communicate the current pool difficulty and coinbase to stratum
   server.
3. Run share accounting to decide which miners are paid how much.
4. Communicate with other parties in the pool - other miners - to
   co-ordinate payouts.

