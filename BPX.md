*2023-05-24*: BPX blockchain dropped their Chia fork support and moved in a different direction.  As such, this BPX blockchain on Machinaris has been deprecated and is no longer supported.

The [BPX Network](https://bpxcoin.cc/) is a forked clone of the original [Chia™ Network](https://www.chia.net/) blockchain.  As a clone, it is possible to farm the same plots to both blockchain networks, as long as the same private key (mnemonic seed) is provided to both the Chia™ and BPX farmer.  BPX operates on a different network port though, so be sure to port-forward tcp/27911 at your router.

## Overview Page

When BPX farming is enabled,  will include a display of BPX Total Farmed, BPX Netspace Size, and BPX Estimated Time to Win and other statistics.

![Overview](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/BPX_summary.png)

Blockchain challenges from the network are shown as well.

## Farming Page

Plots are farmed to both the original Chia blockchain and the BPX blockchain fork. From the Farming page listing these common plots, it's also possible to view the debug.log from each farmer/harvester for each blockchain.

## Alerts Page

When enabled, Machinaris tracks farming alerts from [Chiadog](https://github.com/martomi/chiadog).

![Alerts](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/BPX_alerts.png)

## Connections Page

When enabled, Machinaris maps your BPX network peers from around the globe.

![Alerts](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/BPX_connections.png)