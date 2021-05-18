*The project is still in beta, join the [Discord](https://discord.gg/mX4AtMTt87) for support and to help out.*

# Basic Docker Run

As Machinaris is a pure-Docker solution for running the Chia™ either as full-node, farmer-only, harvester-only, or plotter-only, the following general guidelines for Docker's `run` command are generally applicable.  However, we have platform-specific guides for [[Windows]], [[Linux]], [[Macintosh]], [[Unraid]], [[Portainer]], and others.

## Full-Node

Most users will want to run a full-node with all components started.  If you are running a distributed setup, see the other modes below.  Details on differences can be found in this [architecture](https://github.com/Chia-Network/chia-blockchain/wiki/Network-Architecture) overview.

```
docker run -d --name='machinaris' --net='host' -e TZ="America/Denver" -e HOST_OS="Unraid" -e 'TCP_PORT_8555'='8555' -e 'TCP_PORT_8444'='8444' -e 'TCP_PORT_8926'='8926' -e 'keys'='/root/.chia/mnemonic.txt' -v '/mnt/user/appdata/machinaris':'/root/.chia':'rw' -v '/mnt/user/data/crypto/chia/plots':'/plots':'rw' -v '/mnt/temp':'/plotting':'rw' -t 'ghcr.io/guydavis/machinaris'
```

Change the following host paths in above:
* /mnt/user/appdata/machinaris: Will hold the application data, config, and logs for Chia, Plotman, and Machinaris.
* /mnt/user/data/crypto/chia/plots: Will hold the finished plot files after plotting and when farming.
* /mnt/temp: Should be your fast temporary plotting space.

## Plotter-only

Same as above, but include:  `-e mode=plotter`

## Farmer-only

Same as above, but include:  `-e mode=farmer`

## Harvester-only

Same as above, but include:  `-e mode=harvester`

# Post-Install Configuration

Once you have launched Machinaris, be sure to do the following, regardless of which platform you are using:

## Port-Forward TCP/8444

For your full-node, you must port-forward your router back to your Docker container on port tcp/8444.  This is required to stay synced and thus participating in farming challenges.