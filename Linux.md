*The project is still in beta, start a [Discussion](https://github.com/guydavis/machinaris/discussions) or join our [Discord](https://discord.gg/mX4AtMTt87) for support and to help out.*

# Install

Machinaris runs well inside Docker on Linux systems such as Ubuntu and others. The following guide covers a standalone install on a single machine. Once launched, you'll just browse to http://localhost:8926. 

![Standalone](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/machinaris_standalone.png)

Machinaris also supports monitoring and controlling [multiple workers](https://github.com/guydavis/machinaris/wiki/Workers) on your local-area-network.

### Pre-requisites

You'll need a recent [Docker](https://docs.docker.com/engine/install/ubuntu/) installed. You should be able [run Docker as a regular user](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user), no need to `sudo` every docker command.

## Install and Launching

Most users will want to run a full-node with all services started and full-functionality available. This launch commands will pull the most recent Docker image released.

Example launch:
```
docker run --name='machinaris' -d -t -h $(hostname -s) \
    -p 8926:8926 -p 8927:8927 -p 8444:8444 -p 8447:8447 -p 6888:6888 -p 6885:6885 \
    -e TZ="America/Edmonton" \
    -v '~/.machinaris':'/root/.chia':'rw' \
    -v '/path/to/plots':'/plots':'rw' \
    -v '/path/to/temp':'/plotting':'rw' \ 
    ghcr.io/guydavis/machinaris
```

Change the following host paths and variables highlighted in bold, before running the command above:
* **/path/to/plots**: Will hold the finished plot files after plotting and when farming.
* **/path/to/temp**: Should be your fast temporary plotting space.
* **America/Edmonton**: Change to your [local timezone](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones).

Browse to http://localhost:8926 to view the WebUI.  To stop Machinaris container, you can run `docker stop machinaris` or similar.

### Docker Compose

Here's an example config for use with [Docker Compose](https://docs.docker.com/compose/), if you prefer that to `docker run`:
```
  machinaris:
    container_name: machinaris
    image: ghcr.io/guydavis/machinaris
    restart: always
    tty: true
    hostname: HOSTNAME_OF_COMPUTER
    ports:
      - "8444:8444"
      - "8926:8926"
    volumes:
      - "/home/USER/.machinaris:/root/.chia:rw"
      - "/path/to/plotting:/plotting:rw"
      - "/path/to/plots:/plots:rw"
    environment:
      - TZ=$TZ
```

As above, change the following host paths and variables highlighted in bold, before running the command above:
* /home/**USER**/.machinaris: Will hold the application data, config, and logs for Chia, Plotman, and Machinaris.
* **/path/to/plots**: Will hold the finished plot files after plotting and when farming.
* **/path/to/temp**: Should be your fast temporary plotting space.
* **America/Edmonton**: Change to your [local timezone](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones).
* **HOSTNAME_OF_COMPUTER**: Change to the same hostname as the real computer running Docker.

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
# Upgrade

First, be sure you are done plotting as updating/restarting the container will kill any running plotting jobs.  When ready, do this:
```
docker stop machinaris
docker rm machinaris
docker rmi ghcr.io/guydavis/machinaris
docker run ...
```
This will stop the Machinaris container and remove the old Machinaris image.  It should NOT delete/touch any files in your .machinaris folder, including your mnemonic.txt file.  When you execute your docker run again, it will pull the latest release and start up for you.  Then browse to http://localhost:8926 or similar.