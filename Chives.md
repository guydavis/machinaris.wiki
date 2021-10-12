*Start a [Discussion](https://github.com/guydavis/machinaris/discussions) or join our [Discord](https://discord.gg/mX4AtMTt87) for support and to help out.*

**NOTE**: As of 2021-10-12, support for Chives within Machinaris is early-beta quality.  Work is progressing though, so check back reguarly.

The [Chives Network](https://gitee.com/ext9/ext9-blockchain) is a forked clone of the original [Chia™ Network](https://www.chia.net/) blockchain.  As a clone, it is possible to farm the same plots to both blockchain networks, as long as the same private key (mnemonic seed) is provided to both the Chia™ and Chives farmer.  Chives operates on a different network port though, so be sure to port-forward tcp/9699 at your router.

## Summary Page

When Chives farming is enabled, the Summary will include a display of Chives Total Farmed, Chives Netspace Size, and Chives Estimated Time to Win.

![Summary](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/hddcoin_summary.png)

Blockchain challenges from both networks are shown as well.

## Plotting Page

Chives uses it's own plots, distinct from Chia and other blockchains.  One must generate k29/k30/k31 plots for Chives using its own keys. Currently, Plotman won't pass thru the required `-x 9699` and `-k 29|30|31` arguments, so one must execute `chia_plot` directly.  Example here:

```
docker exec -it machinaris-chives bash
chia_plot -k 31 -x 9699 -n 1 -r 4 -u 256 -t /YOUR_TEMP_PATH/ -d /YOUR_DEST_PATH/ -f YOUR_CIHVES_FARMER_KEY -p YOUR_CHIVES_POOL_KEY
```

## Farming Page

Plots are farmed to only the Chives blockchain fork. From the Farming page listing these common plots, it's also possible to view the debug.log from each farmer/harvester for each blockchain.

TODO: Chives doesn't support same RPC interface as Chia so Machinaris must be updated to properly display Chives plots.

## Alerts Page

When enabled, Machinaris tracks farming alerts from [Chiadog](https://github.com/martomi/chiadog).

![Alerts](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/flaxdog.png)

## Install and Setup

* Windows/Linux/etc users should use the [Machinaris Launch wizard](http://www.machinaris.app) to create a docker-compose.yml that launches one container to farm Chia and one container to farm Chives.  Then run `docker-compose up` to launch both containers.  
* Unraid users should install the "Machinaris Chives" application add-on available by searching the Community Applications tab.

Be sure to copy over your mnemonic pass-phrase found at ~/.machinaris/mnemonic.txt into the new folder at ~/.machinaris-chives/mnemonic.txt and restart the Chives container to pick it up.  