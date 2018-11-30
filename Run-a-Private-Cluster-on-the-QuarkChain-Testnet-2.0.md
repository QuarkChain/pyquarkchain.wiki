# Configure the Network

First, you'll need to set up the configuration of your network, which all nodes need to be aware of and agree upon. We provide an example config JSON in the repo (`testnet/2/cluster_config_template.json`). **Note that many parameters in the config are part the consensus, please be very cautious when changing them.** For example, `COINBASE_AMOUNT` is one such parameter, changing it to another value effectively creates a fork in the network.

To set up mining, **you need to open the config and specify your own coinbase address in each shard (under `QUARKCHAIN.SHARD_LIST[].COINBASE_ADDRESS`) or the root chain (under `QUARKCHAIN.ROOT.COINBASE_ADDRESS`)**. Also note the coinbase address in each shard should match the shard ID - an easy way to configure would be setting "00000000" as the last 8 characters of the coinbase address for the first shard, "00000001" for the second and so on. You can flexibly choose to mine on root chain with higher hash rate requirements or on shards according to your machines. We'd recommend changing the coinbase address for all shards.

Following is a snippet of the config for a shard.

```bash
...
{
                "CONSENSUS_TYPE": "POW_ETHASH",
                "CONSENSUS_CONFIG": {
                    "TARGET_BLOCK_TIME": 10,
                    "REMOTE_MINE": true
                },
                "GENESIS": {
                    "ROOT_HEIGHT": 0,
                    "VERSION": 0,
                    "HEIGHT": 0,
                    "HASH_PREV_MINOR_BLOCK": "0000000000000000000000000000000000000000000000000000000000000000",
                    "HASH_MERKLE_ROOT": "0000000000000000000000000000000000000000000000000000000000000000",
                    "EXTRA_DATA": "497420776173207468652062657374206f662074696d65732c206974207761732074686520776f727374206f662074696d65732c202e2e2e202d20436861726c6573204469636b656e73",
                    "TIMESTAMP": 1519147489,
                    "DIFFICULTY": 3000,
                    "GAS_LIMIT": 12000000,
                    "NONCE": 0,
                    "ALLOC": {}
                },
                "COINBASE_ADDRESS":  "000000000000000000000000000000000000000000000001", 
                 
                "COINBASE_AMOUNT": 5,
                "GAS_LIMIT_EMA_DENOMINATOR": 1024,
                "GAS_LIMIT_ADJUSTMENT_FACTOR": 1024,
                "GAS_LIMIT_MINIMUM": 5000,
                "GAS_LIMIT_MAXIMUM": 9223372036854775807,
                "GAS_LIMIT_USAGE_ADJUSTMENT_NUMERATOR": 3,
                "GAS_LIMIT_USAGE_ADJUSTMENT_DENOMINATOR": 2
            },
...
```

Note the coinbase address is your Quarkchain wallet address (20-byte recipient + 4-byte shard key). If you do not have one, please create one from our online testnet wallet https://testnet.quarkchain.io/wallet. 

## Testnet 2.0 mining configuration
|Chains |Hash Algorithm |Target Block Time|
| ---      | ---       | --- |
| Root Chain     | [[Ethash with Guardian]] | 60 seconds |
| 4 shards       | Ethash               | 10 seconds |
| 2 shards       | Double Sha256        | 10 seconds |
| 2 shards       | Qkchash              | 10 seconds |

where shard id 0 ~ 3 are Ethash, shard id 4 ~ 5 are Double Sha256, and shard id 6 ~7 are Qkchash. 

# Launch a Private Cluster 

With the mining state defines in the above JSON file, you can start running the cluster with P2P network on a single machine. The default cluster has 8 shards and 8 slaves.

```bash
pypy3 quarkchain/cluster/cluster.py --p2p --upnp <(if used)> --cluster_config </path/to/cluster_config_template.json>
```

Launching multiple clusters with P2P network on different machines follows the similar setup. Start a single cluster and provide `--devp2p_ip` and `--devp2p_bootstrap_host` to connect the clusters. You need to figure out the IPs yourself before starting the clusters, just make sure that the machines are reachable from other clusters using the IP you specified. (Make sure ports are open in the firewall as well). Please refer to [cluster section](https://github.com/QuarkChain/pyquarkchain#run-cluster) for more details.

