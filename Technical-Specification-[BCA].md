Technical specification of the Bitcoin Atom [BCA] project

Main Bitcoin protocol updates / upgrades listed below

# Network

- Network protocol version
  - Change from 70015 to 70020
  - Updated block header format for a Proof-of-Stake (PoW / PoS hybrid consensus) and a hard fork

- Network magic
  - mainnet: [4f c1 1d e8]
  - testnet: [a6 8e 3f d6]

- Default P2P port
  - mainnet: 7333
  - testnet: 17333

- Default RPC port
  - mainnet: 7332
  - testnet: 17332

- Compact block is disabled temporarily
  - Since v0.15.99
  - Node will not send out or respond to CMPCTBLOCK commands.


# Block header

```c++
int32_t nVersion;
uint256 hashPrevBlock;
uint256 hashMerkleRoot;
uint32_t nTime;
uint32_t nBits;
uint32_t nNonce;
uint32_t nFlags;
```

- Compared with Bitcoin
  - Add field nFlags

- Hash calculation
  - For all pre-fork blocks and post-fork PoW blocks, serialize the block header as the original 80 bytes Bitcoin block and output its double SHA256 hash
  - For post-fork PoS blocks, serialize the block header as the original 80 bytes Bitcoin block plus nFlags field with only first bit set and output its double SHA256 hash


# Consensus

- Hybrid PoW / PoS model
  - PoW SHA256 algorithm
  - PoS weighted coin age
  - PoS autogen enabled by default

- Difficulty adjustment
  - PoW: retarget every 2016 blocks / 2 weeks
  - PoS: network weight / total weight

- Mainnet PoS parameters
  - PoS target timespan: 2 weeks
  - PoS target spacing: 10 minutes
  - Stake min age: 2 days
  - Stake max age: 90 days
  - Stake modifier interval: 6 hours

- Testnet PoS parameters
  - PoS target timespan: 2 weeks
  - PoS target spacing: 10 minutes
  - Stake min age: 2 hours
  - Stake max age: 90 days
  - Stake modifier interval: 20 minutes


# Hard fork

- Last pre-fork block (BTC): 505887
- First post-fork block (BCA): 505888


# Replay protection

- Full two-way strong SIGHASH_FORKID replay protection
  - ForkID = 93


# Transactions

All post-fork transactions follow BIP143 style SIGHASH

Legacy signing logic is kept for pre-fork tx validation


# Unique address format

- mainnet
  - Version 23 for P2PKH (base58 prefix “A”)
  - Version 10 for P2SH (base58 prefix “5”)
- testnet / regtest prefixes not changed (original Bitcoin values)
- Legacy & new addresses are convertible via method -convertaddress={legacy Bitcoin address}


# RPC

Original Bitcoin API calls list preserved

New methods to be committed:

- JSON RPC
  - listminting
  - initiateswap
  - auditswap
  - participateswap
  - redeemswap
  - extractsecret
  - refundswap