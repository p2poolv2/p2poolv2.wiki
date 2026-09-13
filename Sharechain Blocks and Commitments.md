The sharechain is a series of weak bitcoin blocks. How these weak
blocks are represented in the share chain is described here. But first
we list what we want the share chain blocks to represent:

1. Proof of work carried by miners in a way they can't be
   misrepresented or stolen.
2. Miners are not be able to submit the same proof of work
   twice.
3. Miners are note able to steal someone else's work and claim it as
   their own.
4. Each individual share created by miner is unique

For each sharechain block to meet the above requirements, we make a
commitment to the work miners produce. This commitment is embedded in
the bitcoin block's coinbase. So that later when a sharechain block is
to be validated, we can check that the sharechain block remains true
to the values committed to in the bitcoin coinbase.

We also make the share chain coinbase unique for each share by
committing to the weak bitcoin block in the share chain coinbase'
scriptsig.

The figure below explains how these commitments are made and what are
the values committed to.

A share commits to the following values.
    
1. The hash of the prev share block
2. The uncle blockhashes of the share
3. Bitcoin address to be paid for this work
4. Miner's address on share chain
5. Share chain difficult as compact target
6. Timestamp for the share, as set by the miner
7. Total bitcoin coinbase value
8. Fees/Donation details

The sharechain values are included in the sharechain header, they are
concatenated and hashed. The hash is included in the bitcoin block
coinbase so that later on all peers can validate the sharechain block
is a unique proof of work for a bitcoin block that includes the
coinbase.

<img src='images/uploads/sharechain-commitments.excalidraw.png' alt='Sharechain Commitments' width='75%'/>

Each share block includes the following:

1. A share block header,
2. Sharechain transactions 
3. Merkle root of the non-coinbase transactions in the share block.

Share block header in turn includes all the commitment values listed
above as well as:

1. merkle root of bitcoin block without the coinbase tx
2. bitcoin block header for the template this share has work for
3. bitcoin block height
4. coinbase aux flags
5. coinbase nsecs
6. witness commitment
7. extranonce

The trick is that given the stratum share and the shareblock, peers
have enough information to validate the sharechain block is valid and
unique proof of work.

## Coinbase Uniqueness

We need to have each sharechain coinbase be unique and tieing it back
to the weak block blockhash gives us a unique sharecoin coinbase as
well as. The commitment of the bitcoin block hash back into the share
coinbase provides this uniqueness to the coinbase. Now even if
multiple shares are found for the same job, the share chain coinbase
will be unique.
