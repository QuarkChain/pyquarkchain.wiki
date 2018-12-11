The use of Testnet 2.0 is subject to our terms and conditions available at: https://quarkchain.io/testnet-2-0-terms-and-conditions/

# Quick Start - Use Docker Image to Start a Cluster and Mining

Here we provide detailed instructions for running a cluster and starting the mining process using a pre-built docker image. If you are interested in building everything from scratch, please refer to this [Dockerfile](https://github.com/QuarkChain/pyquarkchain/blob/master/testnet/2/Dockerfile) for more details.

```bash
# NOTE the version should be in sync with the release version, e.g. ninjaahhh/pyquarkchain:testnet2.2.0
$ docker pull ninjaahhh/pyquarkchain:testnet<version> 

# recommend using some window management tool to start
# different programs, for example `screen` or `tmux`.
$ docker run -it -p 38291:38291 -p 38391:38391 -p 38491:38491 -p 38291:38291/udp ninjaahhh/pyquarkchain:testnet<version> 
# if you already have synced data available, can mount it during running docker (note the -v flag)
$ docker run -v /path/to/data:/code/pyquarkchain/quarkchain/cluster/data -it -p 38291:38291 -p 38391:38391 -p 38491:38491 -p 38291:38291/udp ninjaahhh/pyquarkchain:testnet<version> 

# INSIDE the container
# IMPORTANT: update coinbase address for mining
# refer to [Configure the Network] section(https://github.com/QuarkChain/pyquarkchain/wiki/Run-a-Private-Cluster-on-the-QuarkChain-Testnet-2.0#configure-the-network) if unclear
# Use the following command or directly modify `testnet/2/cluster_config_template.json`
/code/pyquarkchain# pypy3 quarkchain/tools/miner_address.py

# (optional) if you want to download data quickly without validating the blocks,
# you can download a snapshot of the database by running the following command.
# Every 12 hours a snapshot of the database will be taken and uploaded by the QuarkChain team.
# Once you start your cluster using the downloaded database your cluster only need to sync
# the blocks mined in the past 12 hours or less.
curl https://s3-us-west-2.amazonaws.com/testnet2/data/22/`curl https://s3-us-west-2.amazonaws.com/testnet2/data/22/LATEST`.tar.gz --output data.tar.gz | tar xvfz data.tar.gz
# Move the database to the right place as specified in the config ("DB_PATH_ROOT")
mv data /code/pyquarkchain/quarkchain/cluster/
 
# start the cluster
/code/pyquarkchain# pypy3 quarkchain/cluster/cluster.py --cluster_config /code/pyquarkchain/testnet/2/cluster_config_template.json

# to start mining in another screen (outside of container)
# note this is only a sample mining program. feel free to change 
# `external_miner_manager.sh` and `external_miner.py`
# for example, to disable debug print, should change `Miner.mine_loop` constructor
# arg in `external_miner.py`
$ docker ps  # find container ID
$ docker exec -it <container ID> quarkchain/tools/external_miner_manager.sh -c /code/pyquarkchain/testnet/2/cluster_config_template.json -p 8 -h localhost

# Or, you can specify the shard ID which you want to mine, the command should be:
$ docker exec -it <container ID> pypy3 quarkchain/tools/external_miner.py --config /code/pyquarkchain/testnet/2/cluster_config_template.json --worker 1 --shard <shard ID>
```

* To monitor the current state of the network (e.g. chain height, account balance) refer to [[stats tool]].
* To count the number of blocks by miner address refer to [[Count blocks by miner address]].

# Configure the Network

First, you'll need to set up the configuration of your network, which all nodes need to be aware of and agree upon. We provide an example config JSON in the repo (`testnet/2/cluster_config_template.json`). **Note that many parameters in the config are part the consensus, please be very cautious when changing them.** For example, `COINBASE_AMOUNT` is one such parameter, changing it to another value effectively creates a fork in the network.

To set up mining, **you need to open the config and specify your own coinbase address in each shard (under `QUARKCHAIN.SHARD_LIST[].COINBASE_ADDRESS`) or the root chain (under `QUARKCHAIN.ROOT.COINBASE_ADDRESS`)**. 

Note:

(1) The coinbase address you copied should start from the 3rd character. Please remove the first two characters "0x" from the coinbase address.

(2) The coinbase address in each shard should match the shard ID - an easy way to configure would be setting "0" as the last character of the coinbase address for the first shard, "1" for the second and so on. You can flexibly choose to mine on root chain with higher hash rate requirements or on shards according to your machines. We'd recommend changing the coinbase address for all shards.

Following is a snippet of the config for a single shard.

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
pypy3 quarkchain/cluster/cluster.py --cluster_config /path/to/cluster_config_template.json
```