
P2Poolv2 is designed to use FOSS components available and to provide
components that can be used to build FOSS mining pools with various
configurations of payout and consensus mechanism, if required.

At a high level, P2Poolv2 is composed of the following components.

1. Stratum server - we are using ckpool here.
1. Controller node - the p2poolv2 controller node that communicates
   with the stratum node and any other parties if required. In the
   case of p2poolv2 the other parties are the other miners working on
   the pool.

The image below shows the interaction between the two components.

![Component overview](images/uplods/overview.excalidraw.png "Component Overview")
<img src='/images/uploads/overview.excalidraw.png' alt='P2Poolv2 Component Overview' width='50%'/>

The controller node has the following responsibilities.

1. Accept shares from stratum server.
1. Communicate the current pool difficulty and coinbase to stratum
   server.
1. Run share accounting to decide which miners are paid how much.
1. Communicate with other parties in the pool - other miners - to
   co-ordinate payouts.

## Stratum Server

We are building a stratum server as a fork of CKPool. CKPool has been
in production for the longest time and the implementation scales to
thousands of mining devices of diverse release periods.

Our fork of CKPool provides an API that the controller node can invoke
to 1) update the pool's current difficulty and 2) update the coinbase
to use in work sent to ASICs miners.

The fork also provides a ZMQ publishing socket to publish shares that
meet the difficulty requirement set by the controller node.

The image below shows the two interfaces we add to CKPool.

<img src='/images/ckpool.excalidraw.png' alt='CKPool Fork Responsibilities' width='50%'/>

## Controller Node

Next we have the controller node that has the responsibilities of 

1. Communicate with the stratum server to receive shares and update
   the stratum server with coinbase and network difficulty.
2. Communicate with other nodes on the p2p network.
3. Run share accounting to figure out reward distribution.
4. Building coinbase for miner payouts that reflect the share
   accounting
5. Validate received shares from other peers.

The image below shows the controller node responsibilities and the IPC
endpoints.

<img src='/images/controller-node.excalidraw.png' alt='Controller Node Responsibilities' width='50%'/>
