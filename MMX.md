[MMX](https://github.com/madMAx43v3r/mmx-node) is a Proof of Space and Time (PoST) crypto. MMX is **NOT** simply a [fork](https://github.com/guydavis/machinaris/wiki/Forks) of Chia, instead being a fresh codebase on a new blockchain.  They **DO NOT** share the same plot files.

MMX support in Machinaris is at an early stage and requires you run `:develop` images on all your Machinaris containers.  Expect to upgrade frequently as the upstream blockchain project is very active. I welcome feedback from those keen to test.  MMX looks like a very promising blockchain and Machinaris will be there to provide a useful WebUI, with monitoring and control of farming and plotting, as MMX progresses.

![](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/mmx_summary.png)

# Installation

To start trying out MMX:
1. On Linux, Windows, MacOS, etc: Just create a new `docker-compose.yml` from [Machinaris launch wizard](https://www.machinaris.app), selecting "MMX" as an enabled blockchain.
2. On Unraid, install this [test template](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/machinaris-mmx.xml.off).  Save it to `/boot/config/plugins/dockerMan/templates-user/my-machinaris-mmx.xml` on your Unraid filesystem.  Then go to Unraid Docker UI, click 'Add Container' and choose: Machinaris-MMX from the list.  Complete form and deploy.  NOTE: You also need to update all your other Machinaris containers to `:develop` image tag as well. Please **at least 15 minutes** for a complete launch of the Machinaris-MMX container!

## Ports: 
* Machinaris API Port: 8940  (LAN communication, do **NOT** port-forward on your router)
* MMX Network Peer Port: 12334  (`testnet4` network communication, **DO** port-forward on your router)

# Configuration

Once the Machinaris-MMX container has been running for a while, visit the Machinaris WebUI and look for the `mmx` fork to appear on the Wallets, Keys, Connections, Workers, and Summary pages.

To configure plotting, note the Keys page values for MMX, then switch to Settings | Plotting page, choose your fullnode worker and `mmx` as the fork.  The farmer and pool public keys should be automatically replaced in the plotman.yaml configuration shown.  Verify they are correct and **then Save the settings**.

![](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/mmx_plotting_settings.png)

As with Chives, I strongly recommend keeping your MMX plots in a separate folder on your HOST OS.  For example, if I have a drive mounted at `/mnt/disks/plots7`:
* I place Chia plots directly within `/mnt/disks/plots7/`
* I place Chives plots within `/mnt/disks/plots7/chives/`
* I place MMX plots within `/mnt/disks/plots7/mmx/`

This is done with volume-mounts, different for each of Chia, Chives, and MMX.  Each container simply read/writes plots from `/plots7` mounted in-container.

Then switch to the Plotting page, then select your Worker menu, drop-down to 'mmx' and begin plotting your first MMX plot:

![](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/mmx_plotting_job.png)

# Reset During Testing

As MMX itself, and Machinaris' support for this blockchain, are in testing, expect things to break and you to have to start from scratch.  If needed:
1. Stop the Machinaris-MMX container.
2. Delete the entire appdata at ~/.machinaris/machinaris-mmx or /mnt/user/appdata/machinaris-mmx.
3. Start the Machinaris-MMX container.

Alternatively, if you want to just resync the blockchain, you could try stopping, deleting just `~/.machinaris-mmx/mmx/testnet4/block_chain.dat` and starting the container again.

If you have already plotted, then you will want to use your original seed after step 3 above.
```
docker exec -it machinaris-mmx bash
rm -f /root/.mmx/wallet.dat
mmx wallet create YOUR_SEED -f /root/.chia/mmx/wallet.dat
```
then restart the Machinaris-MMX container.

# Submitting Issue Reports

Please post questions and issues in the #development channel of the Machinaris [Discord](https://discord.gg/mX4AtMTt87).  Thanks for testing this early-stage blockchain!

# Frequently Asked Questions

## Can I use my GPU?

Yes, probably on Linux and Unraid, probably not on Windows.  However this is being [investigated](https://github.com/guydavis/machinaris/issues/533), tested, and documented.  Please drop into the Machinaris [Discord](https://discord.gg/mX4AtMTt87) to share tips and tricks.

### Nvidia

You'll need the [Nvidia Driver Runtime](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/user-guide.html#adding-the-nvidia-runtime).  On Unraid, just install the Nvidia Driver plugin.

Then please add the following to your [docker-compose.yml](https://docs.docker.com/compose/gpu-support/).
Extend the existing `environment` section  
```
    environment:
        - OPENCL_GPU=nvidia
        - NVIDIA_VISIBLE_DEVICES=0
        - NVIDIA_DRIVER_CAPABILITIES=compute,utility
```

Then add a new runtime line, (at same level as `environment`):
```
    runtime: nvidia
```

OR for Unraid, using the Docker admin tab, edit the Machinaris-MMX config, create 3 new Variables (shown) and add `--runtime=nvidia` to the "Extra Parameters" field.

Ideally you can target the device by position or GUID, which you can later override in Unraid Docker Configuration or compose ENVs, 
```
-e NVIDIA_VISIBLE_DEVICES=0 or -e NVIDIA_VISIBLE_DEVICES=GPU-a8b96998-xxxx-xxxx
```
Further explained [here](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/user-guide.html#gpu-enumeration).

### AMD 

For AMD GPUs, as per this [tutorial](https://linuxhandbook.com/setup-opencl-linux-docker/) (AMD section part-way down), please add the following to your [docker-compose.yml](https://docs.docker.com/compose/gpu-support/). Extend the existing `environment` section  
```
    environment:
        - OPENCL_GPU=amd
```
and add the following `devices` section at the same level as `environment`:

```
    devices:
        - "/dev/kfd:/dev/kfd"
        - "/dev/dri/:/dev/dri/"
```

### Intel iGPU

For intel GPU support do the following:
1. Install the intel drivers
1. sudo apt install clinfo
1. sudo apt install intel-opencl-icd

Add "device mapping" and a flag so the the machinaris installation scripts know they should install the intel driver (you have to do this, like you did for AMD)
```
        environment:
            (...)
            - worker_api_port=8940 
            - plots_dir=/plots-farm-001:/plots-farm-002:/plots-farm-003
            - blockchains=mmx 
            - bladebit_skip_build=true
            - madmax_skip_build=true
            - farmr_skip_launch=true
-->         - OPENCL_GPU=intel
        devices:
==>         - /dev/dri:/dev/dri # For intel GPU access
        ports:
            - 8940:8940
            - 12334:12334
            - 11330:11330
```

On the host machine do no forget to add the user that runs the container to the "video" and "render" groups.
sudo adduser $USER video
sudo adduser $USER render

To see if it worked, after the container starts, connect to it and type "clinfo"
docker exec -it machinaris-mmx bash
clinfo

You should see something like
root@localhost:/chia-blockchain# clinfo 
Number of platforms                               1
  Platform Name                                   Intel(R) OpenCL HD Graphics
  Platform Vendor                                 Intel(R) Corporation
  Platform Version                                OpenCL 3.0 
  Platform Profile                                FULL_PROFILE
 (edited)

I've an intel J4125. 

## Are MMX Workers Supported?

Yes, a Machinaris [[Worker|Workers]] can be configured by visiting the Workers page of the Machinaris WebUI.  Click the 'New Worker' button to create a `docker-compose.yml` to run on your worker system.  This worker can perform either MMX harvester, MMX plotting, or both!

![](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/mmx_new_worker.png)

## Where can I learn about MMX?

Check out their [Github](https://github.com/madMAx43v3r/mmx-node) repository and their [Discord server](https://discord.gg/AbnWFjRh).



