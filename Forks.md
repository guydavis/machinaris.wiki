While the Chia blockchain is the largest by netspace-size, there are many [blockchain forks](https://xchforks.com/) which can be farmed using Machinaris.  Most support farming the [same plot files](#farm-chia-plots) as the main Chia blockchain, in which case the same mnemonic key is required by each fork's fullnode container to farm those plots.  A smaller group of forks use their [own plot files](#farm-fork-plots) and are independent of the Chia blockchain entirely.

# Farm Chia Plots

These forks all can farm the same plots (k32, k33, k34, etc) that you are farming on the main Chia blockchain.  As such, by default they are configured to same plot directories as the main Machinaris container (with Chia).  

Even Chia portable plots (aka NFT) can be farmed on these blockchains.  Keep in mind that the 7/8 pool reward in that case does eventually get to you, but takes a week.  Machinaris automatically performs a reward recovery using the `fd-cli` script for each blockchain twice daily.  However, you are welcome to execute it yourself as well, through the [All the Blocks - NFT Recovery](https://alltheblocks.net/nft-recovery) site.

* [[Cactus]] - port-forward: tcp/11444
* [[Flax]] - port-forward: tcp/6888  
* [[Flora]] - port-forward: tcp/18644
* [[HDDCoin]] - port-forward: tcp/28444
* [[NChain]] - port-forward: tcp/58445
* [[Silicoin]] - port-forward: tcp/22222
* [[Staicoin]] - port-forward: tcp/1999
* [[Stor]] - port-forward: tcp/8668  

# Farm Fork Plots

These blockchains are different from the Chia blockchain, in that they use their own plots.  These fullnodes cannot farm regular Chia plots on their blockchains.  By default, Machinaris recommends placing these plots in a child-folder of your main Chia plot locations on each drive/volume.  This helps to keep them separate.  One interesting use-case is to fill up the remaining disk space on a drive with small Chives plots, when a single Chia plot more will not fit.

Also, the default Settings | Plotting page for these forks use different configuration settings which emphasize the use of the `madmax` plotter at smaller `k` sizes such as `k29`, `k30`, and `k31`.

* [[Chives]] - port-forward: tcp/9699

# FAQ

## How do I test port-forwards?

You can use the Machinaris WebUI - Connections page, select the fork's tab, then click 'Check Port Forward' button.

## How do I add connections?

To speed up your initial sync of a fork, you can use the Machinaris WebUI - Connections page, select the fork's tab, then enter an IP:PORT and click 'Add Connection' button.  You can find nodes on a network to connect to on the fork's Discord server or on the fork's page at [XchForks.com](https://xchforks.com/)