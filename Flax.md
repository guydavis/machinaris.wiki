*The project is still in beta, start a [Discussion](https://github.com/guydavis/machinaris/discussions) or join our [Discord](https://discord.gg/mX4AtMTt87) for support and to help out.*

**NOTE**: Flax support is currently available in the test version of Machinaris: `ghcr.io/guydavis/machinaris:test`.

# Flax Network

The [Flax Network](https://flaxnetwork.org/) is a forked clone of the original [Chia™ Network](https://www.chia.net/) blockchain.  As a clone, it is possible to farm the same plots to both blockchain networks, as long as the same private key (mnemonic seed) is provided to both the Chia™ and Flax farmer.  Flax operates on a different network port though, so if farming Flax, be sure to port-forward tcp/6888 at your router.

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

![Alerts](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/flaxdog.png)


# FAQ

## Optional to Disable

If you don't wish to farm Flax, you override the environment variable named `blockchains` on the Docker launch.  For example:

```
-e blockchains=chia
```
Farming `chia` is required, but you can drop `flax` from the comma-separated list.

## Plot Dirs for Flax

By default, Flax will farm the same [plots_dir environment variable](https://github.com/guydavis/machinaris/wiki/FAQ#can-i-use-two-or-more-final-destination-directories-to-hold-my-plots) specified plots directory as Chia.  However, you can override this if you want Flax to only see certain pltos directories.  If so, launch Machinaris with a `flax_plots_dir` environment variable.