A QuarkChain address is 24 bytes instead of 20 bytes as specified in Ethereum. The first 20 bytes which is called `RECIPIENT` are generated the same way as an Ethereum address. The next 4 bytes encode a `FULL_SHARD_ID` which shall be randomly generated when a new address is created. The canonical way to generate `FULL_SHARD_ID` is to concatenate the bytes at index 0, 5, 10, 15 from the `RECIPIENT`.

For example, the following is a QuarkChain address.

```
0x68fB978BF0e4c69bA338D4Fa5A4e5EAA88438AA868E4D4aA
```

where `RECIPIENT=68fB978BF0e4c69bA338D4Fa5A4e5EAA88438AA8 ` and `FULL_SHARD_ID=68E4D4aA`.

QuarkChain network consists of a certain number of shards (`SHARD_SIZE`) which is always a power of 2. To find the shard an address belongs to, we use the following function

```
SHARD_ID = FULL_SHARD_ID & (SHARD_SIZE - 1)
```

With the same function you can build addresses of the same recipient for different shards. This will allow a single recipient to receive QKC in any shard.

Another concept in QuarkChain is called `BRANCH`, which is defined as

```
BRANCH = SHARD_ID + SHARD_SIZE
```

where the most significant bit indicates the number of shards in the network. By supplying a branch value, we can identify a unique shard regardless of sharding state (pre/post reshard).

Note that addresses used in an EVM smart contract are still 20 bytes (the recipient in QuarkChain) as the execution scope of a smart contract cannot go beyond the shard it belongs to.