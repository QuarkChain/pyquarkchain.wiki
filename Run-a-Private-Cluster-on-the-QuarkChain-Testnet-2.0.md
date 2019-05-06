The use of Testnet 2.0 is subject to our terms and conditions available at: https://quarkchain.io/testnet-2-0-terms-and-conditions/

**NOTE THIS GUIDE COULD BE OUT OF DATE.**

Please refer to the latest release accordingly. As of writing, [testnet 2.6](https://github.com/QuarkChain/pyquarkchain/releases/tag/v2.6.0) is the latest release.

# Quick Start - Use Docker Image to Start a Cluster and Mining

Here we provide detailed instructions for running a cluster and starting the mining process using a pre-built docker image. If you are interested in building everything from scratch, please refer to this [Dockerfile](https://github.com/QuarkChain/pyquarkchain/blob/master/testnet/2/Dockerfile) for more details.

```bash
# NOTE the version should be in sync with the release version, e.g. ninjaahhh/pyquarkchain:testnet2.5.2
$ docker pull <xxx>/pyquarkchain:testnet<version> 

# recommend using some window management tool to start
# different programs, for example `screen` or `tmux`.
$ docker run -it -p 38291:38291 -p 38391:38391 -p 38491:38491 -p 38291:38291/udp ninjaahhh/pyquarkchain:testnet<version> 
# if you already have synced data available, can mount it during running docker (note the -v flag)
$ docker run -v /path/to/data:/code/pyquarkchain/quarkchain/cluster/qkc-data/testnet26 -it -p 38291:38291 -p 38391:38391 -p 38491:38491 -p 38291:38291/udp ninjaahhh/pyquarkchain:testnet<version> 

# (optional) if you want to download data quickly without validating the blocks,
# you can download a snapshot of the database by running the following command.
# Every 12 hours a snapshot of the database will be taken and uploaded by the QuarkChain team.
# Once you start your cluster using the downloaded database your cluster only need to sync
# the blocks mined in the past 12 hours or less.
curl https://s3-us-west-2.amazonaws.com/qkcmainnet/data/`curl https://s3-us-west-2.amazonaws.com/qkcmainnet/data/LATEST`.tar.gz --output data.tar.gz

# INSIDE the container
# IMPORTANT: update coinbase address for mining
# refer to [Configure the Network] section(https://github.com/QuarkChain/pyquarkchain/wiki/Run-a-Private-Cluster-on-the-QuarkChain-Testnet-2.0#configure-the-network) if unclear
# Use the following command or directly modify `testnet/2.6/cluster_config_template.json`
/code/pyquarkchain# python3 quarkchain/tools/miner_address.py
 
# start the cluster
/code/pyquarkchain# python3 quarkchain/cluster/cluster.py --cluster_config /code/pyquarkchain/testnet/2.6/cluster_config_template.json

# to start mining in another screen (outside of container)
# note this is only a sample mining program. feel free to change 
# `external_miner_manager.sh` and `external_miner.py`
# for example, to disable debug print, should change `Miner.mine_loop` constructor
# arg in `external_miner.py`
$ docker ps  # find container ID
$ docker exec -it <container ID> quarkchain/tools/external_miner_manager.sh -c /code/pyquarkchain/testnet/2.6/cluster_config_template.json -p 8 -h localhost

# Or, you can specify the full shard key which you want to mine, the command should be:
$ docker exec -it <container ID> python3 quarkchain/tools/external_miner.py --config /code/pyquarkchain/testnet/2.6/cluster_config_template.json --worker 1 --shard <full shard key>
```

* To monitor the current state of the network (e.g. chain height, account balance) refer to [[stats tool]].
* To count the number of blocks by miner address refer to [[Count blocks by miner address]].

# Configure the Network

First, you'll need to set up the configuration of your network, which all nodes need to be aware of and agree upon. We provide an example config JSON in the repo (`testnet/2.5/cluster_config_template.json`). **Note that many parameters in the config are part the consensus, please be very cautious when changing them.** For example, `COINBASE_AMOUNT` is one such parameter, changing it to another value effectively creates a fork in the network.

To set up mining, **you need to open the config and specify your own coinbase address in each shard (under `QUARKCHAIN.CHAINS[].COINBASE_ADDRESS`) or the root chain (under `QUARKCHAIN.ROOT.COINBASE_ADDRESS`)**. 

Note:
The coinbase address you copied should start from the 3rd character. Please remove the first two characters "0x" from the coinbase address.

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
                "COINBASE_ADDRESS":  "D50F23E410711C1391F5Ef88fC11245e564c76840000EF5e", 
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

|Chain |Shard |Hash Algo|Parameter (-s/--shards) for external_miner.py|
| ---      | ---     |---  | --- |
| 0     | 0 | Ethash|1|
| 1       | 0  |Ethash             | 65537 |
| 2       | 0   |Ethash     | 131073 |
| 3       | 0     |Ethash        | 196609 |
|4|0|Double Sha256|262146|
|4|1|Double Sha256|262147|
|5|0|Qkchash|327682|
|5|1|Qkchash|327683|

# Launch a Private Cluster 

With the mining state defines in the above JSON file, you can start running the cluster with P2P network on a single machine. The default cluster has 8 shards and 8 slaves.

```bash
python3 quarkchain/cluster/cluster.py --cluster_config /path/to/cluster_config_template.json
```

# Mainnet AWS AMI:

AMI name:
QuarkChain_Mainnet_Cluster_AMI

AMI ID:
ami-0750b30fd2b17b65c

Region:
Oregon

Step 1: Launch the AWS instance and open the port 38291 and 38391.

Step 2: If you use external mining machines, please open the JSON_RPC_HOST.

```bash
vim pyquarkchain/mainnet/singularity/cluster_config_template.json
```

Change "JSON_RPC_HOST": "127.0.0.1" to your external mining machine IP or "0.0.0.0"

Noted that "0.0.0.0" is open for any addresses. If a user wants to turn it on, the user should be responsible for the access control of the service, such as preventing it being used by the public via a firewall.

Step 3: Set the coinbase address.
```bash
export PYTHONPATH=/home/ubuntu/pyquarkchain
python3 pyquarkchain/quarkchain/tools/miner_address.py
```
You can use git diff to check the results.
```bash
git diff
```
Step 4: (Optional) If you want to download data quickly without validating the blocks,
 you can download a snapshot of the database by running the following command.
 Every 12 hours a snapshot of the database will be taken and uploaded by the QuarkChain team.
 Once you start your cluster using the downloaded database your cluster only need to sync
 the blocks mined in the past 12 hours or less.

```bash
curl https://s3-us-west-2.amazonaws.com/qkcmainnet/data/`curl https://s3-us-west-2.amazonaws.com/qkcmainnet/data/LATEST`.tar.gz --output data.tar.gz
```

Step5: Launch the mainnet cluster using the following command
```bash
cd pyquarkchain
python3 quarkchain/cluster/cluster.py --cluster_config $(pwd -P)/mainnet/singularity/cluster_config_template.json
```



