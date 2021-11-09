*Start a [Discussion](https://github.com/guydavis/machinaris/discussions) or join our [Discord](https://discord.gg/mX4AtMTt87) for support and to help out.*

Machinaris runs well inside [Docker](https://www.docker.com/products/docker-desktop) on Windows systems.  The following guide covers a standalone install on a single machine. Once launched, you'll just browse to http://localhost:8926. 

![Standalone](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/machinaris_standalone.png)

Machinaris also supports monitoring and controlling [multiple workers](https://github.com/guydavis/machinaris/wiki/Workers) on your local-area-network.

### Pre-requisites

You'll need a recent [Docker](https://www.docker.com/products/docker-desktop) installed.

## Install and Launching

Most users will want to run a full-node with all services started and full-functionality available.  Use the [Launch Wizard](https://www.machinaris.app/) to create a Docker Run or Docker Compose command for your system. 

## Other Modes

A Machinaris plotter is a remotely-controlled worker.  Please see the [Workers page](https://github.com/guydavis/machinaris/wiki/Workers) for details on launching a [plotter](https://github.com/guydavis/machinaris/wiki/Workers#plotter), a [harvester](https://github.com/guydavis/machinaris/wiki/Workers#harvester), a [harvester+plotter](https://github.com/guydavis/machinaris/wiki/Workers#harvesterplotter) instead.

# Post-Install Configuration

Once you have launched Machinaris, be sure to do the following, regardless of which platform you are using. For fullnode (default) and farmer modes, you'll need to either import a key or generate a new one as described below.  Plotter and harvester modes DO NOT require key import or generation (see steps above).

## Import Key Mnemonic

Just browse to http://localhost:8926 where you can either import an existing key or generate a new one:

![GenerateKey](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/machinaris_setup.png)

## Port-Forward TCP/8444

For your full-node, you should port-forward your router back to your Docker container on port tcp/8444.  This is required to stay synced and thus participating in farming challenges.

Here's an example port-forward config from my Unifi-router:

![PortForward](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/unifi_port_forward.png)

# Known Issues

## Slower Disk Performance

Docker on Windows offers much slower disk i/o than a Linux system.  Not a big deal for a harvester, but can be a showstopper for plotting.  As a workaround, please download [Stotik's Windows version of the madmax plotter](https://stotiks.github.io/chia-plotter/) directly to a folder on your Windows machine. From the Machinaris WebUI, copy these settings to plot with using Windows Powershell:
* Machinaris WebUI -> Keys page, copy your `Farmer public key` value.  Use as `-f` to `chia_plot.exe`
* Machinaris WebUI -> Settings | Pools page, copy your `Pool contract address` value.  Use as `-c` parameter to `chia_plot.exe`

An native Machinaris plot manager for Windows is *coming soon* which will execute `chia_plot.exe` via the Machinaris WebUI | Plotting page.  This will be the final solution to speed up plotting on Windows using Machinaris.


## Network Share Access

Docker on Windows won't allow a container such as Machinaris to list the contents of a remote network share (even a mapped drive letter).  So if you are running Machinaris on Windows and using volumes on a remote NAS, then the plots won't be visible, so can't be farmed.  

Workaround is to [mount the CIFS share](https://forums.docker.com/t/best-solution-to-mount-a-windows-share-within-a-container/65424/10) inside the Machinaris container when started.  First, edit the docker-compose.yml to include these `cap_add` lines after the ports definitions:

```
        environment:
            ...
            - plots_dir: /mnt/mynas/myplots
        ...
        ports: 
            - 8926:8926 
            - 8927:8927 
            - 8444:8444 
            - 8447:8447
        cap_add:
            - SYS_ADMIN
            - DAC_READ_SEARCH
```

Change the plots_dir variable to match the mount steps, performed below on each container start:

```
docker exec -it machinaris bash
apt-get update && apt-get install -y cifs-utils vim
cd /mnt && mkdir /mnt/mynas
mount -t cifs -o username=myuser,password=mypass //192.168.1.129/data /mnt/mynas
chia plots add -d /mnt/mynas/myplots
```
Then, assuming plots are found at `/mnt/mynas/myplots`, just add that path to the `plots_dir` environment variable so it is used on each restart.  NOTE: If this approach works for you, then we can look at scripting an automatic mounting during container start to avoid typing above each time.  Please let me know!

NOT TESTED: Another potential workaround is to use a named volume as [this Synology NAS user did](https://www.reddit.com/r/sonarr/comments/nk8nij/windows_docker_wsl2_unable_to_mount_network_drive/gzc5xhd?utm_source=share&utm_medium=web2x&context=3).