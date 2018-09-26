Here is the QuarkChain transaction defined in python.

```python
fields = [
    ('nonce', big_endian_int),
    ('gasprice', big_endian_int),
    ('startgas', big_endian_int),
    ('to', utils.address),
    ('value', big_endian_int),
    ('data', binary),
    ('fromFullShardId', BigEndianInt(4)),  # new
    ('toFullShardId', BigEndianInt(4)),    # new
    ('networkId', big_endian_int),         # new
    ('version', big_endian_int),           # new
    ('v', big_endian_int),
    ('r', big_endian_int),
    ('s', big_endian_int),
]
```



4 fields are added onto the existing Ethereum transaction data structure.

| Field             | Type              | Description                                                  |
| ----------------- | ----------------- | ------------------------------------------------------------ |
| `fromFullShardId` | 4 bytes fixed int | Identifies the source shard of the transaction               |
| `toFullShardId`   | 4 bytes fixed int | Identifies the destination shard of the transaction          |
| `networkId`       | int               | identifies the network e.g. testnet, mainnet (similar to ethereum's chain id which is hacked into the 'v' field) |
| `version`         | int               | identifies the signature style; 0: eth-style signature; 1: typed signature (EIP-712) as implemented by MetaMask before [#4803](https://github.com/MetaMask/metamask-extension/pull/4803/) |

Note that when constructing a transaction, `fromFullShardId` should be `FULL_SHARD_ID` (the last 4 bytes) of the sender's address, `to` should be the `RECIPIENT` (first 20 bytes) of the receiver’s address, and `toFullShardId` should be the `FULL_SHARD_ID` of the receiver's address. `networkId` should be the network ID the transaction is intended for, e.g., 3 for testnet.