*Start a [Discussion](https://github.com/guydavis/machinaris/discussions) or join our [Discord](https://discord.gg/mX4AtMTt87) for support and to help out.*

The [Chinilla Network](https://chinilla.com/) is a forked clone of the original [Chia™ Network](https://www.chia.net/) blockchain.  As a clone, it is possible to farm the same plots to both blockchain networks, as long as the same private key (mnemonic seed) is provided to both the Chia™ and Chinilla farmer.  Chinilla operates on a different network port though, so be sure to port-forward tcp/43444 at your router.

## Overview Page

When Chinilla farming is enabled,  will include a display of Chinilla Total Farmed, Chinilla Netspace Size, and Chinilla Estimated Time to Win and other statistics.

![Overview](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/Chinilla_summary.png)

Blockchain challenges from the network are shown as well.

## Farming Page

Plots are farmed to both the original Chia blockchain and the Chinilla blockchain fork. From the Farming page listing these common plots, it's also possible to view the debug.log from each farmer/harvester for each blockchain.

## Alerts Page

When enabled, Machinaris tracks farming alerts from [Chiadog](https://github.com/martomi/chiadog).

![Alerts](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/Chinilla_alerts.png)

## Connections Page

When enabled, Machinaris maps your Chinilla network peers from around the globe.

![Alerts](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/Chinilla_connections.png)