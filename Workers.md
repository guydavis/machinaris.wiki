*The project is still in beta, start a [Discussion](https://github.com/guydavis/machinaris/discussions) or join our [Discord](https://discord.gg/mX4AtMTt87) for support and to help out.*

While the default installation of Machinaris is [standalone](https://github.com/guydavis/machinaris/wiki/Docker), management of multiple Machinaris workers on your local-area network (LAN) is also supported.  Machinaris offers a single WebUI to control all the workers (plotters, harvesters, farmers) on your LAN.  Here's an example network layout:

![Workers](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/machinaris_workers.png)

NOTE: This is NOT intended for management of multiple instances at different geographic sites over a wide area network (WAN).  Please investigate usage of VPN tunneling and/or [secured web-proxy](https://github.com/guydavis/machinaris/wiki/Nginx) in that case.  DO NOT simply port-forward ports 8447, 6885 (Flax), 8926 or 8927 at your router.  **Ports 8447, 6885, 8926 and 8927 should NOT be available to the public Internet!**

# Launching

First, you'll need a Machinaris controller running (fullnode or farmer).  Then you can launch workers in a mode from 'harvester', 'farmer', 'plotter', 'harvester+plotter', and 'farmer+plotter'.  All of the `docker run` commands below, can be substituted for a properly configured [docker-compose.yml](https://github.com/guydavis/machinaris/blob/integration/docker-compose.yml).

## Controller

As with standalone, one full-node instance of Machinaris should be running as controller for your network.  

Example launch on Windows:
```
docker run --name machinaris -d -t -h (hostname) --dns (Get-DnsClientServerAddress -AddressFamily IPv4 | Select-Object -ExpandProperty ServerAddresses) -p 8444:8444 -p 8447:8447 -p 6888:6888 -p 6885:6885 -p 8926:8926 -p 8927:8927 -e TZ="America/Edmonton" -v C:\Users\MY_USERNAME\.machinaris:/root/.chia:rw -v X:\MY_PLOTTING_DRIVE:/plotting:rw -v Y:\MY_PLOTS_DRIVE:/plots:rw ghcr.io/guydavis/machinaris
```

Example launch on Linux:
```
docker run --name=machinaris -d -t -h $(hostname -s) -p 8444:8444 -p 8447:8447 -p 6888:6888 -p 6885:6885 -p 8926:8926 -p 8927:8927 -e TZ="America/Edmonton" -v ~/.machinaris:/root/.chia:rw -v /path/to/plots:/plots:rw -v /path/to/temp:/plotting:rw ghcr.io/guydavis/machinaris
```

Example launch on MacOS:
```
docker run --name machinaris -d -t -h $(hostname -s) -p 8444:8444 -p 8447:8447 -p 6888:6888 -p 6885:6885 -p 8926:8926 -p 8927:8927 -e TZ=America/Edmonton -v ~/.machinaris:/root/.chia:rw -v /Volumes/MyVolume1/plotting:/plotting:rw -v /Volumes/MyVolume2/plots:/plots:rw ghcr.io/guydavis/machinaris
```

To run as only a farmer, not a full-node, add `-e mode=farmer` above.

## Plotter

There may be multiple plotters running on the LAN.  Just add the hostname of the controller system above by adding: `-e controller_host=CONTROLLER_HOST` 

Example launch on Windows:
```
docker run --name machinaris -e mode=plotter -d -t -h (hostname) -e controller_host=CONTROLLER_HOST --dns (Get-DnsClientServerAddress -AddressFamily IPv4 | Select-Object -ExpandProperty ServerAddresses) -p 8926:8926 -p 8927:8927 -e TZ="America/Edmonton" -e farmer_pk=YOUR_FARMER_PK -e pool_pk=YOUR_POOL_PK -v C:\Users\MY_USERNAME\.machinaris:/root/.chia:rw -v X:\MY_PLOTTING_DRIVE:/plotting:rw -v Y:\MY_PLOTS_DRIVE:/plots:rw ghcr.io/guydavis/machinaris
```

Example launch on Linux:
```
docker run --name='machinaris' -e mode=plotter -d -t -h $(hostname -s) -e controller_host=CONTROLLER_HOST -p 8926:8926 -p 8927:8927 -e TZ="America/Edmonton" -v ~/.machinaris:/root/.chia:rw -v /path/to/plots:/plots:rw -v /path/to/temp:/plotting:rw ghcr.io/guydavis/machinaris
```

Example launch on MacOS:
```
docker run --name machinaris -e mode=plotter -d -t -h $(hostname -s) -e controller_host=CONTROLLER_HOST -p 8926:8926 -p 8927:8927 -e TZ=America/Edmonton -v /Users/USER/.machinaris:/root/.chia:rw -v /Volumes/MyVolume1/plotting:/plotting:rw -v /Volumes/MyVolume2/plots:/plots:rw  ghcr.io/guydavis/machinaris
```

## Harvester

There may be multiple harvesters running on the LAN.  Just add the `-e controller_host=HOSTNAME` of the controller system above.  Before running the container, create the `.machinaris` directory and place a export of [your farmer's CA](https://www.incredigeek.com/home/how-to-setup-a-chia-harvester-on-ubuntu/) in `.machinaris/farmer_ca` which should then contain:
* chia_ca.crt
* chia_ca.key
* private_ca.crt
* private_ca.key

Example launch on Windows:
```
docker run --name machinaris -e mode=harvester -d -t -h (hostname) -e controller_host=CONTROLLER_HOST --dns (Get-DnsClientServerAddress -AddressFamily IPv4 | Select-Object -ExpandProperty ServerAddresses) -p 8926:8926 -p 8927:8927 -e TZ="America/Edmonton" -e farmer_pk=YOUR_FARMER_PK -e pool_pk=YOUR_POOL_PK -v C:\Users\MY_USERNAME\.machinaris:/root/.chia:rw -v Y:\MY_PLOTS_DRIVE:/plots:rw ghcr.io/guydavis/machinaris
```

Example launch on Linux:
```
docker run -d --name='machinaris' -e mode=harvester -d -t -h $(hostname -s) -e controller_host=CONTROLLER_HOST -p 8926:8926 -p 8927:8927 -e TZ="America/Edmonton" -e farmer_address=FARMER_HOST -v ~/.machinaris:/root/.chia:rw -v /path/to/plots:/plots:rw ghcr.io/guydavis/machinaris
```

Example launch on MacOS:
```
docker run --name machinaris -e mode=harvester -d -t -h $(hostname -s) -e controller_host=CONTROLLER_HOST -p 8926:8926 -p 8927:8927 -e TZ=America/Edmonton -e farmer_address=FARMER_HOST -v ~/.machinaris:/root/.chia:rw -v /Volumes/MyVolume2/plots:/plots:rw  ghcr.io/guydavis/machinaris
```

Note, if also harvesting [Flax](https://github.com/guydavis/machinaris/wiki/Flax), be sure to copy the `ca` folder (example on Unraid is /mnt/user/appdata/machinaris/flax/mainnet/config/ssl/ca) over to to `~/.machinaris/flax/farmer_ca`.  This will import the Flax certificates as well.

## Harvester+Plotter

It's also possible to combine both harvesting and plotting duties in a single Machinaris container launch.  Some examples:

Example launch on Windows:
```
docker run --name machinaris -e mode=harvester+plotter -d -t -h (hostname) -e controller_host=CONTROLLER_HOST --dns (Get-DnsClientServerAddress -AddressFamily IPv4 | Select-Object -ExpandProperty ServerAddresses) -p 8926:8926 -p 8927:8927 -e TZ="America/Edmonton" -e farmer_address=FARMER_HOST -e farmer_pk=YOUR_FARMER_PK -e pool_pk=YOUR_POOL_PK -v C:\Users\MY_USERNAME\.machinaris:/root/.chia:rw -v X:\MY_PLOTTING_DRIVE:/plotting:rw -v Y:\MY_PLOTS_DRIVE:/plots:rw ghcr.io/guydavis/machinaris

```

Example launch on Linux:
```
docker run -d --name='machinaris' -e mode=harvester+plotter -d -t -h $(hostname -s) -e controller_host=CONTROLLER_HOST -p 8926:8926 -p 8927:8927 -e TZ="America/Edmonton" -e farmer_address=FARMER_HOST -e farmer_pk=YOUR_FARMER_PK -e pool_pk=YOUR_POOL_PK -v '/home/USER/.machinaris':'/root/.chia':'rw' -v '/path/to/temp':'/plotting':'rw' -v '/path/to/plots':'/plots':'rw' ghcr.io/guydavis/machinaris
```

Example launch on MacOS:
```
docker run --name machinaris -e mode=harvester+plotter -d -t -h $(hostname -s) -e controller_host=CONTROLLER_HOST -p 8926:8926 -p 8927:8927 -e TZ=America/Edmonton -e farmer_address=FARMER_HOST -e farmer_pk=YOUR_FARMER_PK -e pool_pk=YOUR_POOL_PK -v /Users/USER/.machinaris:/root/.chia:rw -v /Volumes/MyVolume1/plotting:/plotting:rw -v /Volumes/MyVolume2/plots:/plots:rw  ghcr.io/guydavis/machinaris
```

Don't forget to copy your fullnode's `ca` certificates over as outlined above in the [harvester](#harvester) section.

# Monitoring

When running, browsing to Machinaris on your Controller instance will show status for all connected workers:

![Status](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/machinaris_workers_view.png)

The communication between controller and worker is bi-directional via REST API on port 8927.  Please ensure you have opened the required ports (8926 & 8927) in the firewalls on each computer running Machinaris.  In example above, the worker (gimli) is sending its status to the controller (aragorn), but due to firewall on the worker, the controller shows it as `Unreachable`.

## Control

With multiple Machinaris plotters on your LAN, you can configure and control them from the Plotting page on your Controller instance:

![Plotting](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/machinaris_workers_plotting.png)

## FAQ

# My network has no local DNS, can I use IPs to connect workers?

While Workers design was primarily for a home LAN with a shared local DNS resolving all local machine hostnames, it is possible to override this behavior when launching Machainaris.  If you pass `-e worker_address=IP_ADDRESS` where IP_ADDRESS is a routable address within your LAN (or VLAN if using VPN), then a common DNS shouldn't be needed as Machinaris systems will reach that worker by the IP, not an un-routable hostname.

For example, on Linux, to launch a harvester+plotter at 192.168.1.120 connecting to the controller at 192.168.1.103:
```
docker run -d --name=machinaris -e mode=harvester+plotter -d -t -h $(hostname -s) -e controller_host=192.168.1.103 -e worker_address=192.168.1.120 -p 8926:8926 -p 8927:8927 -e TZ="America/Edmonton" -e farmer_address=FARMER_HOST -e farmer_pk=YOUR_FARMER_PK -e pool_pk=YOUR_POOL_PK -v ~/.machinaris:/root/.chia:rw -v /path/to/temp:/plotting:rw -v /path/to/plots:/plots:rw ghcr.io/guydavis/machinaris
```
API requests sent between the controller and worker should then all use these IP addresses, bypassing the need for a DNS lookup.  Don't forget to [copy your `farmer_ca` SSL certs into place](https://github.com/guydavis/machinaris/wiki/Docker#harvester-only) before launching though!

# What communication happens between controller and workers?

All controllers and workers are running a REST-API server on port tcp/8927.  In general, workers submit their own status (farm/plotting/plots/etc) to their controller's API endpoint.  As well, the controller can send commands to a worker at their API endpoint, to start/stop plotting, view logs, etc.  Currently, there is no authentication of these endpoints as it is intended for ease-of-use on a home LAN.  As such, you mustn't expose these ports outside your LAN or VLAN, particularly not to the public Internet.