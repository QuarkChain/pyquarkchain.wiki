# Introduction

## What is mining？


Mining is the process of generating the new blocks, in which the records of current transactions are added to the record of past transactions. Miners use software that accesses their mining process to participate in the maintenance of the Blockchain. In return, they can obtain a certain amount of QKC per block, which is called coinbase reward. Like most blockchain technologies, QuarkChain employees the most widely used Proof of Work (PoW) consensus to ensure the security. 

An encrypted proof of work is a costly and time-consuming process which is difficult to solve due to compute-intensity or memory intensity but easy for others to verify. For a block to be valid it must satisfy certain requirements and hash to a value less than the current target. This means each block indicates that work has been done generating it. Changing a block requires regenerating all successors and redoing the work they contain, which protects the blockchain from tampering.


By running a cluster, everyone can become a miner and participate in the mining process. The mining rewards are proportional to the hash power. The expected mining rewards are proportional to the hashing power it has (the number of random trial per second).




## Introduction of QuarkChain Algorithms and Mining setup

According to QuarkChain’s two-layered blockchain structure and [Boson consensus](https://medium.com/quarkchain-official/quarkchain-explained-part-4-sharding-in-quarkchain-consensus-8032704319bd), different shards can apply different consensus and mining algorithms. For the Boson consensus,  given the assumption that the hash power of a blockchain over time, we could adjust the incentives to increase or decrease the hash power of each shard chain.



In order to fully verify QuarkChain testnet 2.0, we adopt three different types of mining algorithms, Ethash, Double Sha256, and QKchash, which is ASCI resistant and exclusively developed by CEO Qi Zhou. These three hash algorithms correspond to the mining algorithms dominantly conducted on the graphics card (GPU), application-specific integrated circuits (ASIC), and CPU, respectively.

### Ethash

[Ethash](https://github.com/ethereum/wiki/wiki/Ethash) is the PoW mining algorithm for Ethereum.  It is the latest version of earlier Dagger-Hashimoto. Ethash is memory intensive, which make it requires large amounts of memory space in the process of mining. The efficiency of mining is basically independent of the CPU, but directly related to memory size and bandwidth. Therefore, by design, building Ethash ASIC is relatively difficult. Currently, the Ethash mining is dominantly conducted on the GPU machines.




### Double Sha256

[Double Sha256](https://en.bitcoin.it/wiki/Block_hashing_algorithm) is the PoW mining algorithms for Bitcoins. It is computer intensive hash algorithm, which uses two hash iterations for the block header. If the hash result is less than the specific target, the mining is successful. ASIC machine has been developed by Bitmain to find more hashes with less electrical power usage.




### Qkchash

Originally, Bitcoin mining was conducted on the CPU of individual computers, with more cores and greater speed resulting in more profitability. After that, the mining process became dominated by GPU machines, then field-programmable gate arrays (FPGA) and finally ASIC, in an attempt to achieve more hash rates with less electrical power usage.
Due to this constant escalation, it has become hard for prospective new miners to join. This creates the concern of centralization because the manufacturers of the high-performance ASIC are concentrated to a few ones.

In order to solve this mining centralization, after several months of research and development, QuarkChain CEO Qi Zhou proposes an exclusive ASIC resistant mining algorithm -- Qkchash. The idea is motivated by the famous date structure orders-statistic tree. Based on this data structure, Qkchash requires to perform multiple search, insert, and delete operations in the DAG, which try to break the ASIC pipeline and makes the code execution path to be more random. Thus, the mining efficiency is closely related to the CPU, which ensures the security of Boston consensus and the mining decentralization. Please refer to the [Qi’s paper](https://medium.com/quarkchain-official/order-statistics-based-hash-algorithm-e40f108563c4) for more details.





### Testnet 2.0 mining configuration

Numbers of Shards: 8

Cluster: According to the real-time online mining node

The corresponding mining algorithm is as follows:

| Chain | Hash Algorithm | Target Block Time|
| ---      | ---       | --- |
| Root Chain     | [[Ethash with Guardian]] | 60 seconds |
| 4 shards       | Ethash               | 10 seconds |
| 2 shards       | Double Sha256        | 10 seconds |
| 2 shards       | Qkchash              | 10 seconds |

We provide cluster software and the demo implementation of CPU mining to the public. Miners are able to arbitrarily select one shard or multiple shards to mine according to the mining difficulty and rewards of different shards. GPU / ASIC mining is allowed if the public manages to get it working with the current testnet. With the upgrade of our testnet, we will further provide the corresponding GPU / ASIC software.

QuarkChain's two-layered blockchain structure, new P2P mode, and Boson consensus will be fully tested and verified in the QuarkChain testnet 2.0.
