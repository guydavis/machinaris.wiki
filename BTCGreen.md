*Start a [Discussion](https://github.com/guydavis/machinaris/discussions) or join our [Discord](https://discord.gg/mX4AtMTt87) for support and to help out.*

The [BTCGreen Network](https://github.com/BTCGreen-Network/btcgreen-blockchain) is a fork of the original [Chia™ Network](https://www.chia.net/) blockchain.  As a clone, it is possible to farm the same plots to both blockchain networks, as long as the same private key (mnemonic seed) is provided to both the Chia™ and BTCGreen farmer.  BTCGreen operates on a different network port though, so be sure to port-forward tcp/8644 at your router.

## Summary Page

When BTCGreen farming is enabled, the Summary will include a display of BTCGreen Total Farmed, BTCGreen Netspace Size, and BTCGreen Estimated Time to Win.

![Summary](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/btcgreen_summary.png)

Blockchain challenges from both networks are shown as well.

## Farming Page

Plots are farmed to both the original Chia blockchain and the BTCGreen blockchain fork. From the Farming page listing these common plots, it's also possible to view the debug.log from each farmer/harvester for each blockchain.

## Alerts Page

When enabled, Machinaris tracks farming alerts from [Chiadog](https://github.com/martomi/chiadog).

![Alerts](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/flaxdog.png)

## Install and Setup

* Windows/Linux/etc users should use the [Machinaris Launch wizard](http://www.machinaris.app) to create a docker-compose.yml that launches one container to farm Chia and one container to farm BTCGreen.  Then run `docker-compose up` to launch both containers.  
* Unraid users should install the "Machinaris BTCGreen" application add-on available by searching the Community Applications tab.
