*Start a [Discussion](https://github.com/guydavis/machinaris/discussions) or join our [Discord](https://discord.gg/mX4AtMTt87) for support and to help out.  Also, check out the [Unraid Support](https://forums.unraid.net/topic/108896-support-machinaris-chia-cryptocurrency-farming-plotman-plotting-unraid-webui) forum.* 

NOTE: Machinaris provides a full WebUI with fork farming, plotting management, monitoring and remote control.  If you only want the official Chia binaries (CLI-only) in a Docker container, checkout the [great template by PartitionPixel](https://forums.unraid.net/topic/108203-support-partition-pixel-chia/) instead.

# Unraid Installation

[Unraid](https://unraid.net/) is a great solution to serve up both storage and applications throughout your house 24/7.  This combination makes it a particularly good choice to run the CHIA™ cryptocurrency network, both for farming and plotting.

The application is listed in the Unraid Community Applications (aka 'Apps' tab) on Unraid.  Just search for Machinaris (or Chia™):

![AppsTab](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/unraid-apps-tab.png)

On the install screen, you must change the following paths to suit your system:
* /mnt/user/data/path/to/plots: Will hold the finished plot files after plotting and when farming. Can be on a parity-less array or on an unassigned disk.
* /mnt/path/to/temp: Should be your fast temporary plotting space, likely [SSDs](https://github.com/Chia-Network/chia-blockchain/wiki/SSD-Endurance). Can be unassigned disks or an extra Raid-0 cache pool. Don't use your Unraid array!

![Settings](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/unraid-docker-settings.png)

If you have an existing private key mnemonic, place in a text file here `/mnt/user/appdata/machinaris/mnemonic.txt` as a single line with spaces between the words.   If you don't have an existing private key, don't worry! You'll be able to generate a new key on first run.

Check out this great video from [Digital Spaceport](https://www.youtube.com/channel/UCiaQzXI5528Il6r2NNkrkJA) for installing Machinaris on Unraid:

[![Digital Spaceport](https://img.youtube.com/vi/nKM8f9vUdNs/0.jpg)](https://www.youtube.com/watch?v=nKM8f9vUdNs?t=563)

## RAM Disk

If plotting with [[Bladebit]] or [[Madmax]], a RAM disk is very useful.  For Bladebit, a 416 GB RAM disk is required.  For Madmax, a 110 GB RAM disk is recommended, but not required.

On Unraid to create a ram disk, first install the "User Scripts" plugin from Community Apps. Then go to Settings tab, "User Scripts" and create a new script, named 'ram_disk_plotting' or similar:

```
#!/bin/bash
mkdir -p /tmp/plotting2
chmod -R 777 /tmp/plotting2
mount -t tmpfs -o size=110g tmpfs /tmp/plotting2
echo 'Completed mount of RAM disk at /tmp/plotting2'
```
Run the script directly once and verify the path is created on your Unraid.  Set this script to run "At First Array Start Only", as you only need to have this RAM disk mounted immediately after boot of our Unraid server.

Then edit the Machinaris docker configuration in Unraid Docker tab, add new Path configuration like this:

![Settings](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/unraid_ram_disk.png)

This will map the `/tmp/plotting2` RAM disk to the `/plotting2` path inside the container.  Restart Machinaris (Chia or Chives) container(s).

Then in Machinaris WebUI, switch to Settings | Plotting page, find the config for your plotting system (either Chia or Chives), scroll down to the line:
```
        # tmp2: /plotting2
```
and uncomment (remove the hash character) to tell Madmax or Bladebit to use this `/plotting` RAM disk path for the temp2 location during plotting.  Save the settings, switch to Plotting page, and start plotting.

## Multiple Plot Directories

You can specify more than one directory/drive holding plots by [following this guide](https://github.com/guydavis/machinaris/wiki/FAQ#farming).

## Available Modes

NOTE: By default, Machinaris is configured to run as a full-node with all services.  I strongly recommend the majority of users to run using the default fullnode mode unless you have other Machinaris systems running on your LAN. If that is the case however, you may optionally specify a [`mode` environment variable](https://github.com/guydavis/machinaris/wiki/Generic#full-node) to launch as only a farmer, harvester, or just plotter.  To do this, toggle 'Advanced View' when editing the Machinaris docker config to reveal advanced settings:

![AppsTab](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/unraid_mode_variable.png)

To obtain the values needed for the manual configuration below, visit the Workers page of your Machinaris WebUI and click the 'New Worker' button.  Complete the form to generate a `docker-compose.yml`.  While the Unraid Community Apps approach can't use a docker-compose.yml directly, you can see the `environment` ==> Variable, the `volumes` ==> Path, and `ports` ==> Port mappings that will be needed.

### Harvester

If you wish to run as a Harvester worker by modifying the default Fullnode template from Unraid Community Apps, please ensure you add/edit the following in the Docker configuration:

* VARIABLE: mode: must be 'harvester' all lower-case
* VARIABLE: farmer_address: must be the IP of your fullnode farming system
* VARIABLE: farmer_port: must be the farming port on your fullnode system.  For example, Chia is 8447, each fork is different.
* VARIABLE: controller_host: must be the IP of your controller system (Chia fullnode), *probably* the same as farmer_address
* VARIABLE: worker_address: must be the IP of the new Harvester worker system
* VARIABLE: worker_api_port: must be the API port of the new Harvester worker system (8927 for Chia, each for is different).
* PORT: worker_port: must the actual PORT ingress allowed so Unraid binds the `worker_api_port` for listening.

### Plotter

* VARIABLE: mode: must be 'plotter' all lower-case
* VARIABLE: farmer_pk: should be your farming key from [[Keys]] page. 
* VARIABLE: pool_pk OR pool_contract_adddress: should be your plotting key.  See [[Keys]] or "Settings | Pools" page.
* VARIABLE: controller_host: must be the IP of your controller system (Chia fullnode), *probably* the same as farmer_address
* VARIABLE: worker_address: must be the IP of the new Harvester worker system
* VARIABLE: worker_api_port: must be the API port of the new Harvester worker system (8927 for Chia, each for is different).
* PORT: worker_port: must the actual PORT ingress allowed so Unraid binds the `worker_api_port` for listening.

### Harvester,Plotter

A worker can be both a harvester and plotter at the same time, combining all Variables and Ports above:

* VARIABLE: mode: should be 'harvester,plotter' all lower-case

# Post-Install Configuration

Once you have Machinaris installed on your Unraid server, you should follow these [generic post-install setup](https://github.com/guydavis/machinaris/wiki/Docker#post-install-configuration) steps.

## Tips and Tricks

Please learn from my mistakes, regarding disks, shares, and hardware:

DO's:
* Use SSD drives and/or RAM disks for your temporary plotting space.
* Use Unraid HDD array or unassigned HDD devices to store your completed plots.
* Manage your [cores and memory](https://forums.unraid.net/topic/108896-support-machinaris-chia-cryptocurrency-farming-plotman-plotting-unraid-webui/?do=findComment&comment=1061916).  Syncing blockchains (just installed Machinaris) will take much more CPU.  

DON'T's:
* Don't use the Unraid HDD array for temporary plotting space.  This is super slow!
* Don't store your plots on the main Array, with Parity.  Parity is wasted space for plots.  You can always re-plot, don't back them up.

## Frequently Asked Questions

### Can I migrate from the official Chia Docker image?

You can definitely perform a fresh-install of Machinaris as above, but *if you're already running* the [official Docker](https://forums.unraid.net/topic/108203-support-partition-pixel-chia/), there is a quick way to copy the configuration over to Machinaris:
`mkdir -p /mnt/user/appdata/machinaris && cp -r /mnt/user/appdata/chia/* /mnt/user/appdata/machinaris/` This has the benefit of copying both your existing `mnemonic.txt` and also all the GBs of blockchain you have probably already downloaded.

Be sure to set your `mainnet/config/config.yaml` to have `logging -> log_stdout: false` and `logging -> log_level: INFO` as both Chiadog and Machinaris need detailed logging to go to the `mainnet/log/debug.log` file from Chia.

### Get ``docker-compose`` in Unraid  
  
type in your Unraid-Terminal    
`curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`
`sudo chmod +x /usr/local/bin/docker-compose`  

**To get `docker-compose` persist (after reboot) in Unraid**
create a file here  
`/boot/config/bash_extra.cfg`  
with this content
```
#docker-compose as container
alias docker-compose='docker run --rm \
    -v /var/run/docker.sock:/var/run/docker.sock \
    -v "$PWD:$PWD" \
    -w="$PWD" \
    docker/compose:1.29.2'
```  
  
then add to your `/boot/config/go`
```
# Customise bash
cat /boot/config/bash_extra.cfg >> /root/.bash_profile
```  
  
this will make an alias when you are booting up and if you need `docker-compose` it will download it...

## How do I update from v0.5.x to v0.6.0+ with Fork support?

Prior to version 0.6.0, Machinaris was a single Docker image which allowed one to farm on the Chia and Flax blockchains.  This was fine, but there are [many more forks of Chia](https://xchforks.com/) out there, including NChain, HDDCoin, and Chives.  In version 0.6.0 Machinaris was enhanced to be more extensible for farming additional forks.  This was done by creating a single Docker image per fork: one for Chia, one for Flax, one for NChain, and so on.

Now the main Machinaris docker image (hosting the Chia blockchain) still acts as the sole controller for your entire farm, providing a single WebUI to both monitor and manage.  The new Docker images for the forks can be run on the same Host machine, but they act as fullnodes for their blockchains, and as workers connecting to the single Machinaris controller: 

![FullNodes](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/fork_fullnodes.png)

See the 'Apps' tab of your Unraid server, and search Community Applications for 'machinaris':

![Templates](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/unraid_templates.png)

So, if you are upgrading, please update your Machinaris main container first.  Please ensure you change the following:

*Networking Mode*: bridge

*Extra Parameters*: `-h $HOSTNAME`  

*Ports*:
All are mapped to same port # in container and on host.
* web: 8926
* api: 8927
* chia_protocol: 8444
* farmer_port: 8447
* REMOVE: any stale `flax_protocol` port definitions. Flax is handled in a separate container now.

*Variables*:
* worker_address: IP_ADDRESS_OF_UNRAID_HOST
* blockchains: chia (remove ",flax" if present)

![1](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/unraid-settings/1.png)
![2](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/unraid-settings/2.png)
![3](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/unraid-settings/3.png)
![4](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/unraid-settings/4.png)
![5](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/unraid-settings/5.png)

Then once you have updated your existing Machinaris, install the forks you wish to run via the Unraid Community Apps (as shown above). 

Simply follow the directions, ensuring you:
* Set the host path to first directory containing plots using '/plots' Path. Add more Paths for additional host directories. 
* Also be sure to set the LAN IP address of your Unraid server in the controller_host and worker_address variables. 
* After first-launch of the fork container, copy your mnemonic pass-phrase (found in your main Machinaris 
  install at /mnt/user/appdata/machinaris/mnemonic.txt) over to /mnt/user/appdata/machinaris-FORK/mnemonic.txt in place 
  and restart the container.
* Finally, don't forget to port-forward the fork's farmer_port at your router.

For Flax, as a shortcut, copy your entire Machinaris v0.5.x folder over then remove the Chia mainnet from it:
```
cp -r /mnt/user/appdata/machinaris /mnt/user/appdata/machinaris-flax
rm -rf /mnt/user/appdata/machinaris-flax/mainnet
```

When done, you should see separate containers in Unraid as shown:

![Templates](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/unraid_forks.png)

You should start seeing the various forks rotate thru on the Summary page of your Machinaris WebUI.

NOTE: If you see duplication on the Workers page, simply select all rows and click Prune Selected.  All recent status will deleted, but within about 10 minutes, active workers will report back in.  However, the stale workers will stay pruned.