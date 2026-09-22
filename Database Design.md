# Design of Share Storage, Validation and Connecting Shares

Nodes produce shares locally and also receive them from other peers.

The shares produced by a node are automatically considered valid and
are immediately connected to the chain tip - extending the chain.

Received shares are first validated for Proof of Work and then for
coinbase payout validity. Share are then validated for their own internal transactions consistency

The validation work can delay the share from being connected to the
chain. However, the previous share and uncle references are retained
as identified by the share. These references are committed to in the
share's coinbase. This commitment scheme will be explained in another
wiki page. For now it is important to know that each share includes
references to it's parent and uncle shares and these are identified by
the node producing the share.

## Share Storage

Once a share is received in full, i.e. once it's body has been
received, it is stored in the rocksdb database.

We store the share header and all the transactions received for the
share in rocksdb in separate column families. At this point we do not
connect the share to the chain, as this could result in a chain reorg
and we don't want an invalid share to cause any reorgs.

We also store the share's height, chain work as immutable share block
metadata.

The share is not yet valid and therefore we do not mark it as
validated or add it to the chain by reorging the chain.

Share storage is designed to not require any key conflicts so that
mutiple shares and their transactions can be stored to the database
concurrently. Once shares are stored concurrently they can also be
validated concurrently. This high concurrency is what makes our share
chain implementation efficient.

## Share Validation

Shares produced by a node are assumed valid by the node. Received
nodes are validated for p2poolv2 and bitcoin validation rules. Once
this validation is completed the share is marked validated by
appending the share's blockhash to validated index. Note, we do not
store the validation status with the share block metadata but instead
in an append only index of share validations. This is to avoid write
amplification caused by read-modify-write with rocksdb.

Once a share is valid, we enqueue it in the task of being marked valid
and connected to the chain.

## Share Connection

Connecting the share is the only part in this process which is not
concurrent. The reason is that the chain's tips have to be updated in
serial and there is no point building a concurrents solution that will
anyway result in contention of updating the tips datastructure. It is
also important that tip update depends on the previous values of the
tip read during a transaction. So it is not just an issue of
concurrent update to an index, but also in sequential read of the
existing tip height and total work etc.

We run a single tokio task that picks up the next share that can be
connected to chain and make the required connection.

# Database Design

We store the various data described above in different rocksdb column
families so that we can configure them independent of each other with
details like merge operators etc. We use atomic write batches provided
by rocksdb to write across multiple column families and we use
"transactiondb" provided by rocksdb to make sure we don't read stale
data or lose data during writes. We use the pessimistic transaction
support for avoiding conflicts and retry on transactions on failures.

## Snowflake IDs

We use snowflake ids for internal keys of blocks and
transactions. These smaller ids reduce the space required from 32
bytes to 8 bytes per index entry.

We will continue to use our simplified snowflake id that drops the
machine and node id. This is because each node is always run in a
single process on a single machine. Our snowflake id uses a ms
timestamp and a 4M sequence per ms - this enables us to generate 4
million unique ids each ms.

## Column Families

The list of column families used is in the [store module](https://github.com/p2poolv2/p2poolv2/blob/6abbbbdd7c3e4b6f3a6f53edf5b65aaccb7bbf2f/p2poolv2_lib/src/store/mod.rs) and is not repeated here to avoid docs going out of sync with code.

