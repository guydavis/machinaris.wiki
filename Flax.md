*The project is still in beta, start a [Discussion](https://github.com/guydavis/machinaris/discussions) or join our [Discord](https://discord.gg/mX4AtMTt87) for support and to help out.*

# Flax Network

The [Flax Network](https://flaxnetwork.org/) is a forked clone of the original [Chia™ Network](https://www.chia.net/) blockchain.  As a clone, it is possible to farm the same plots to both blockchain networks, as long as the same private key (mnemonic seed) is provided to both the Chia™ and Flax farmer.  

## Optional to Enable

As the Machinaris Docker image contains both installations, it is straight-forward to enable Flax farming by adding an environment variable named `blockchains` to the Docker launch.  For example:

```
-e blockchains=chia,flax
```

## Summary Page

When Flax farming is enabled, the Summary will include a display of Flax Total Farmed, Flax Netspace Size, and Flax Estimated Time to Win.

![Summary](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/flax_summary.png)

Blockchain challenges from both networks are shown as well.

## Farming Page

Plots are farmed to both blockchains, with 'Expected Time to Win' displayed for both Chia and Flax.  

![Farming](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/flax_farming.png)

It's also possible to view the debug.log from both farmers.

## Alerts Page

When enabled, Machinaris tracks farming alerts from both [Chiadog](https://github.com/martomi/chiadog)  and [Flaxdog](https://github.com/langhorst/flaxdog).

![Alerts](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/flax_alerts.png)
