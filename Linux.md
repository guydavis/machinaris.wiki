*Start a [Discussion](https://github.com/guydavis/machinaris/discussions) or join our [Discord](https://discord.gg/mX4AtMTt87) for support and to help out.*

# Install

Machinaris runs well inside Docker on Linux systems such as Ubuntu and others. The following guide covers a standalone install on a single machine. Once launched, you'll just browse to http://localhost:8926. 

![Standalone](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/machinaris_standalone.png)

Machinaris also supports monitoring and controlling [multiple workers](https://github.com/guydavis/machinaris/wiki/Workers) on your local-area-network.

### Pre-requisites

* You'll need a recent [Docker](https://docs.docker.com/engine/install/ubuntu/) and `docker-compose` installed. I don't recommend using Snap on Ubuntu to install Docker.
* Recommend a minimum of 16 GB for a Machinaris controller (full-node).  May need 32 GB+ if you add many [[forks]]. Machinaris harvesters will use less memory than full-nodes, even 4-8GB can work on some hardware.
* Ensure you have at least 40 GB of free space to hold the Chia blockchain... more required for [[forks]].  
* Use a SSD to hold the Machinaris appdata (including blockchains) as a HDD will be too slow.  HDDs are great to hold plots though!

## Install and Launching

Most users will want to run a full-node with all services started and full-functionality available.  Use the [Launch Wizard](https://www.machinaris.app/) to create `docker-compose.yml` file for your system. 

Place the docker-compose.yml you generated from https://www.machinaris.app/ into a folder on your computer, could be in your Home diretory, I recommend naming the folder machinaris.  Then open a shell in that folder: 
```
docker-compose config
docker-compose pull
docker-compose up -d
docker logs -f machinaris
```

That config command will check the docker-compose.yml and output an error if problems.  Watch the logs command to ensure a clean startup happens, then browse to http://localhost:8926/.  From there you can run the [Setup](https://github.com/guydavis/machinaris/wiki#getting-started) through the Machinaris WebUI. 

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

## Delay Docker Launch on Boot

If your Docker service is starting Machinaris before all your drives are mounted, then you can either [add a delay on boot](https://askubuntu.com/a/1042010) OR you can try this approach suggested by user `efnats` in the Machinaris Discord, namely to add a dependency in the Docker service on the Mount service in the systemd units.

# Upgrade

First, be sure you are done plotting as updating/restarting the container will kill any running plotting jobs.  When ready, do this:
```
docker-compose pull
docker-compose up -d --force-recreate
```
This will stop the Machinaris container and remove the old Machinaris image.  It should NOT delete/touch any files in your .machinaris folder, including your mnemonic.txt file.  When you execute your docker run again, it will pull the latest release and start up for you.  Then browse to http://localhost:8926 or similar.

## How do I update from v0.5.x to v0.6.0+ with Fork support?

Prior to version 0.6.0, Machinaris was a single Docker image which allowed one to farm on the Chia and Flax blockchains.  This was fine, but there are [many more forks of Chia](https://xchforks.com/) out there, including NChain, HDDCoin, and Chives.  In version 0.6.0 Machinaris was enhanced to be more extensible for farming additional forks.  This was done by creating a single Docker image per fork: one for Chia, one for Flax, one for NChain, and so on.

Now the main Machinaris docker image (hosting the Chia blockchain) still acts as the sole controller for your entire farm, providing a single WebUI to both monitor and manage.  The new Docker images for the forks can be run on the same Host machine, but they act as fullnodes for their blockchains, and as workers connecting to the single Machinaris controller: 

![FullNodes](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/fork_fullnodes.png)

First off, visit the [Machinaris launch wizard](https://www.machinaris.app/) where you can generate the `docker-compose.yml` file needed to update Machinaris install.  When ready, execute `docker-compose up -d` from within the `machinaris` folder you placed your generated `docker-compose.yml` within.  NOTE: The old single container launch using a `docker run` command is no longer supported.

* After first-launch of the fork container, copy your mnemonic pass-phrase (found in your main Machinaris 
  install at /mnt/user/appdata/machinaris/mnemonic.txt) over to /mnt/user/appdata/machinaris-FORK/mnemonic.txt in place 
  and restart the container.
* Finally, don't forget to port-forward the fork's farmer_port at your router.

For Flax, as a shortcut, copy your entire Machinaris v0.5.x folder over then remove the Chia mainnet from it:
```
cp -r ~/.machinaris ~/.machinaris-flax
rm -rf ~/.machinaris-flax/mainnet
```

You should start seeing the various forks rotate thru on the Summary page of your Machinaris WebUI.

NOTE: If you see duplication on the Workers page, simply select all rows and click Prune Selected.  All recent status will deleted, but within about 10 minutes, active workers will report back in.  However, the stale workers will stay pruned.  You can also delete the machinaris.db if needed: 

```
docker-compose stop
docker-compose rm -f
rm -f ~/.machinaris*/machinaris/dbs/machinaris.db 
docker-compose pull
docker-compose up -d --force-recreate
```