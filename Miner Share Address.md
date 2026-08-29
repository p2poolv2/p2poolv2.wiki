## Miner Share Address

A miner has to provide an address where the share's coinbase ownership
is decided.

1. A miner share block has a coinbase that pays to this
   `miner_share_address`.
2. A miner share block also includes the `miner_bitcoin_address` that
   is used to pay out the miner through the bitcoin coinbase.
   
Trading miner share tells all the peers which miner bitcoin address
are to paid how much. If the chain has 10% by work of share blocks
where miner share address is `X` then 10% of the payout will go to the
bitcoin address specified in those shares.

It is possible that the miner is collecting shares for miner share
address `X` but the miner bitcoin addresses in those share are `P`,
`Q` and `R`, in whatever proportion.

The PPLNS accounting will decide 10% of the payout goes to miner `X`,
but that means payout goes to these three different addresses in the
above example, in proportion to their weight.

This does mean a miner could use multiple bitcoin address and thus
consume the bitcoin coinbase, but remember, we decide on the top `N`
miners to be included in the coinbase. By splitting their hashrate to
multiple address, they lose the chance to be in the top `N` shares.

## Configuration

The question is how do we specify the miner share address, i.e. the
p2poolv2 share chain address used by miners.

There are a few possibilities

1. In the username field of the stratum configuration.
2. In the password field of the stratum configuration.
3. In the P2Poolv2 config.toml file.

### Stratum Fields

The pros of using it in the stratum fields is that we can have a
P2Poolv2 node run by a community.

The biggest con is that some firmware front end might have a limit
on the password field, and it is not really easy to know for sure if
such limit exists and what is the limit.

- ESPMiner has a limit of 255 characters on both username and password.
- Mujina has a limit of 255 characters on both username and password.
- cgminer seems to not have a limit set, but is limited by the
  internal parsing buffer of 8192 bytes.
  

### Node Config field

This has the advantage that we are not limited by stratum
implementations or the various frontends used to configure miners.

The disadvantage is that miner's can't just a community/public pool
node to start mining.

### Decision

1. Use the password field with `p2p=<address>` format to parse the p2p
   mining address. Have it as the first field, so if miner firmware
   truncates the password field, we get a valid address and we drop
   the difficult specification using `d|th=` fields. If the truncation
   cuts short the miner p2poolv2 address, the stratum server will
   disconnect with a clear error.
2. Let the config.toml optionally specify a miner share address too. A
   public node should leave this empty for users to provide their own
   address. However, this fallback is useful for miners who want to
   run their own p2poolv2 node and not have to fiddle with the
   password fields in their miner stratum frontends.


## Address Prefix and Support

A share chain address identifies the owner of a share coinbase
output. It is deliberately not a bitcoin address: shares are traded
for bitcoin UTXOs, so the identity that owns a share and the identity
that receives a bitcoin payout must be impossible to confuse for one
another.

The encoding is bech32m (BIP350) over a witness version followed by a 32
byte taproot output key, under a P2Poolv2 specific human readable part:

| Network  | HRP       |
|----------|-----------|
| Mainnet  | `p2pool`  |
| Testnet4 | `tp2pool` |
| Signet   | `sp2pool` |
| Regtest  | `rp2pool` |

Only witness version 1 (P2TR) is accepted. Everything earlier, P2WPKH
and P2WSH included, is rejected outright.

Wider support can be soft forked in later: the version travels in the
encoding, so accepting a new one is a format extension rather than a
redesign. It is a consensus change because `miner_address` is
committed in `ShareHeader`.

Because only witness version 1 is accepted, the data part is exactly
what BIP350 prescribes for a segwit v1 address. **The HRP is the only
thing separating a share address from a bitcoin taproot address**, and
that is enough: the checksum covers the HRP, so neither string can be
reinterpreted as the other.
