The [Flax Network](https://flaxnetwork.org/) is a forked clone of the original [Chia™ Network](https://www.chia.net/) blockchain.  As a clone, it is possible to farm the same plots to both blockchain networks, as long as the same private key (mnemonic seed) is provided to both the Chia™ and Flax farmer.  

As the Machinaris Docker image contains both deploys, it is straight-forward to enable Flax farming by adding an environment variable named `blockchains` to the Docker launch.  For example:

```
-e blockchains=chia,flax
```