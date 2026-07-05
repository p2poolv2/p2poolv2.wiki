The sharechain is a series of weak bitcoin blocks. How these weak
blocks are represented in the share chain is described here. But first
we list what we want the share chain blocks to represent:

1. Proof of work carried by miners in a way they can't be
   misrepresented or stolen.
2. Miners are not be able to submit the same proof of work
   twice.
3. Miners are note able to steal someone else's work and claim it as
   their own.

For each sharechain block to meet the above requirements, we make a
commitment to the work miners produce. This commitment is embedded in
the bitcoin block's coinbase. So that later when a sharechain block is
to be validated, we can check that the sharechain block remains true
to the values committed to in the bitcoin coinbase.

The figure below explains how these commitments are made and what are
the values committed to.

A share commits to the following values.
    
1. The hash of the prev share block
2. The uncle blockhashes of the share
3. Bitcoin address identifying the miner mining the share
4. Share chain difficult as compact target
5. Timestamp for the share, as set by the miner
6. Total bitcoin coinbase value

The sharechain values are included in the sharechain header, they are
concatenated and hashed. The hash is included in the coinbase so that
later on all peers can validate the sharechain block is a unique proof
of work for a bitcoin block that includes the coinbase.

<img src='images/uploads/sharechain-commitments.excalidraw.png' alt='Sharechain Commitments' width='75%'/>

Each share block includes the following:

1. A share block header,
2. Sharechain transactions 
3. Merkle path of the bitcoin transactions

Share block header in turn includes all the commitment values listed
above as well as:

1. merkle root of bitcoin block with the coinbase tx included
2. bitcoin block header for the template this share has work for
3. bitcoin block height
4. coinbase aux flags
5. coinbase nsecs
6. witness commitment
7. extranonce

The trick is that given the stratum share and the shareblock, peers
have enough information to validate the sharechain block is valid and
unique proof of work.

The validation system runs a number of validations:

1. The share block meets the ASERT difficulty to be included in the
   share chain.
2. The previous block hash is in the chain.
3. PPLNS computation run locally meets the payout distribution in the
   bitcoin coinbase. This is validated by using the information in the
   share block header along with the local pplns computation. Cross
   checking the payout distribution confirms to a peer the sending
   node has run the PPLNS calculations correctly.
