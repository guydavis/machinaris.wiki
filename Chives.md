*Start a [Discussion](https://github.com/guydavis/machinaris/discussions) or join our [Discord](https://discord.gg/mX4AtMTt87) for support and to help out.*

The [Chives Network](https://gitee.com/ext9/ext9-blockchain) is a forked clone of the original [Chia™ Network](https://www.chia.net/) blockchain.  As a clone, it is possible to farm the same plots to both blockchain networks, as long as the same private key (mnemonic seed) is provided to both the Chia™ and Chives farmer.  Chives operates on a different network port though, so be sure to port-forward tcp/9699 at your router.

## Summary Page

When Chives farming is enabled, the Summary will include a display of Chives Total Farmed, Chives Netspace Size, and Chives Estimated Time to Win.

![Summary](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/chives_summary.png)

Blockchain challenges from both networks are shown as well.

## Plotting Page

Chives uses it's own plots, distinct from Chia and other blockchains.  One must generate k29/k30/k31 plots for Chives using its own keys.  This means you *MUST* copy the "Farmer public key" and "Pool public key" from the Keys page (Chives tab) into the Settings | Plotting page for the particular worker and fork (chives) you with to plot with. Then hit Save button:

![Chives](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/chives_plotting_settings.png)

Plotting should be done with `madmax` with `k` set to 29, 30, or 31.  Also set `network_port: 9699`.

## Farming Page

Plots are farmed to only the Chives blockchain fork. From the Farming page listing these common plots, it's also possible to view the debug.log from each farmer/harvester for each blockchain.  Just click on the fork by name from the worker dropdown menu.

To see only Chives plots, simply enter 'chives' in the Search box on the top-right of the Farming page:

![Chives](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/chives_farming_plots.png)

*Known Issue*: Due to the age of Chives codebase, harvester reporting to the fullnode is weak.  Therefore, if you want a real "Estimated Time to Win" on the Chives view of the Summary page, you must place at least one Chives plot on the fullnode itself. If all your Chives plots are on harvesters, with an empty fullnode, then ETW will be inaccurately listed as 'Now'. 

## Alerts Page

When enabled, Machinaris tracks farming alerts from [Chiadog](https://github.com/martomi/chiadog).

![Alerts](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/flaxdog.png)

## Install and Setup

* Windows/Linux/etc users should use the [Machinaris Launch wizard](http://www.machinaris.app) to create a docker-compose.yml that launches one container to farm Chia and one container to farm Chives.  Then run `docker-compose up` to launch both containers.  
* Unraid users should install the "Machinaris Chives" application add-on available by searching the Community Applications tab.

Be sure to copy over your mnemonic pass-phrase found at ~/.machinaris/mnemonic.txt into the new folder at ~/.machinaris-chives/mnemonic.txt and restart the Chives container to pick it up.  

NOTE: Because Chives uses its own plot files, with its own keys, I strongly recommend keeping your Chives plots in a separate folder from your regular Chia plots.  By default, the Machinaris install wizard and Machinaris New Worker page, both append a folder named `chives` to your main plots folders on the Host OS.

## Import Existing Blockchain

If you have an existing Chives install with a fully-synced blockchain, you can simply copy that into a fresh install of Machinaris-Chives to avoid the need for a full sync.  After first launch with docker compose up -d, you could then:
```
docker-compose stop machinaris-chives
rm -rf ~/.machinaris-chives/chives/mainnet
cp -r /path/to/old/chives/mainnet  ~/.machinaris-chives/chives/
cp /path/to/chives/mnemonic.txt ~/.machinaris-chives/
docker-compose pull
docker-compose up -d --force-recreate machinaris-chives
docker logs -f machinaris-chives
```

Also tail ~/.machinaris-chives/chives/mainnet/log/debug.log to ensure a clean start of Chives farmer.
Then browse to http://localhost:8926/ and wait about 10 minutes for things to populate.