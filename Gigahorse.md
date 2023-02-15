*Start a [Discussion](https://github.com/guydavis/machinaris/discussions) or join our [Discord](https://discord.gg/mX4AtMTt87) for support and to help out.*

The [Gigahorse closed-source binaries](https://github.com/madMAx43v3r/chia-gigahorse) from Madmax allow for plots compressed with his proprietary plotter to be farmed.  Available as a pseudo-blockchain within Machinaris, you can create these special plots (not cross-compatible with standard Chia) and farm them with a Nvidia GPU, passed into the Machinaris Docker container.

![](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/machinaris-gigahorse.png)

# Plotting

The Gigahorse plotter supports different modes:
* [diskplot](https://github.com/madMAx43v3r/chia-gigahorse/tree/master/cpu-plotter#usage) - just requires 220 GB of SSD and minimal RAM.
* [gpuplot](https://github.com/madMAx43v3r/chia-gigahorse/blob/master/cuda-plotter/README.md#usage) - requires Nvidia GPU with 8 GB+ VRAM and either 256 GB, 128 GB, or 64 GB RAM, depending on what SSDs you provide as temporary storage.

## Config

Here's a good sample config to begin plotting with:
```
# Learn more about Plotman at https://github.com/ericaltendorf/plotman
# https://github.com/ericaltendorf/plotman/wiki/Configuration#versions
version: [2]

logging:
        # DO NOT CHANGE THESE IN-CONTAINER PATHS USED BY MACHINARIS!
        plots: /root/.chia/plotman/logs
        transfers: /root/.chia/plotman/logs/archiving
        application: /root/.chia/plotman/logs/plotman.log

user_interface:
        use_stty_size: False

commands:
        interactive:
                autostart_plotting: False
                autostart_archiving: False
  
# Where to plot and log.
directories:

        # One or more directories to use as tmp dirs for plotting.  The
        # scheduler will use all of them and distribute jobs among them.
        # It assumes that IO is independent for each one (i.e., that each
        # one is on a different physical device).
        #
        # If multiple directories share a common prefix, reports will
        # abbreviate and show just the uniquely identifying suffix.
        # REMEMBER ALL PATHS ARE IN-CONTAINER, THEY MAP TO HOST PATHS
        tmp:
                - /plotting

        # Optional: tmp2 directory.  If specified, will be passed to the  madmax plotter as the '-2' param. 
        # If gpu-plotting, this will enable 128 GB partial RAM mode onto this SSD path
        # tmp2: /plotting2

        # Optional: tmp3 directory.  If specified, will be passed to the  madmax plotter as the '-3' param. 
        # If gpu-plotting, this will enable 64 GB partial RAM mode onto this SSD path
        # tmp3: /plotting3

        # One or more directories; the scheduler will use all of them.
        # These again are presumed to be on independent physical devices,
        # so writes (plot jobs) and reads (archivals) can be scheduled
        # to minimize IO contention.
        # REMEMBER ALL PATHS ARE IN-CONTAINER, THEY MAP TO HOST PATHS
        dst:
                - /plots1

# See: https://github.com/guydavis/machinaris/wiki/Plotman#archiving
#archiving:
        #target: rsyncd
        #env:
                #site_root: /mnt/disks
                #user: root
                #host: aragorn
                #rsync_port: 12000
                #site: disks

# Plotting scheduling parameters
scheduling:
        # Run a job on a particular temp dir only if the number of existing jobs
        # before tmpdir_stagger_phase_major tmpdir_stagger_phase_minor
        # is less than tmpdir_stagger_phase_limit.
        # Phase major corresponds to the plot phase, phase minor corresponds to
        # the table or table pair in sequence, phase limit corresponds to
        # the number of plots allowed before [phase major, phase minor]
        # Five is the final move stage of madmax
        tmpdir_stagger_phase_major: 5
        tmpdir_stagger_phase_minor: 0
        # Optional: default is 1
        tmpdir_stagger_phase_limit: 1

        # Don't run more than this many jobs at a time on a single temp dir.
        # Increase for staggered plotting by chia, leave at 2 for madmax sequential plotting
        tmpdir_max_jobs: 2

        # Don't run more than this many jobs at a time in total.
        # Increase for staggered plotting by chia, leave at 2 for madmax sequential plotting
        global_max_jobs: 2 

        # Don't run any jobs (across all temp dirs) more often than this, in minutes.
        global_stagger_m: 30

        # How often the daemon wakes to consider starting a new plot job, in seconds.
        polling_time_s: 20

        # Optional: Allows overriding some characteristics of certain tmp
        # directories. This contains a map of tmp directory names to
        # attributes. If a tmp directory and attribute is not listed here,
        # it uses the default attribute setting from the main configuration.
        #
        # Currently support override parameters:
        #     - tmpdir_max_jobs
        #tmp_overrides:
                # In this example, /plotting3 is larger than the other tmp
                # dirs and it can hold more plots than the default.
                #/plotting3:
                #        tmpdir_max_jobs: 5

# Configure the plotter.  See: https://github.com/guydavis/machinaris/wiki/Chives#plotting-page
plotting:
        # See Keys page, for 'Farmer public key' value
        farmer_pk: REPLACE_WITH_THE_REAL_VALUE
        # See Keys page, for 'Pool public key' value
        pool_pk: REPLACE_WITH_THE_REAL_VALUE

        type: madmax

        madmax:
                # Gigahorse plotter: https://github.com/guydavis/machinaris/wiki/MadMax
                k: 30                 # The minimum K size for mainnet will probably be k30
                mode: diskplot        # Either enable diskplot or gpuplot. 
                n_threads: 4          # Default is 4, SLOWLY crank up if you have many cores
                n_buckets: 256        # Default is 256
                n_buckets3: 256       # Default is 256
                n_rmulti2: 1          # Default is 1
                network_port: 11337   # Use 11337
                compression: 1        # Compression level (default = 1, min = 1, max = 9)
```

# Frequently Asked Questions

## Why do I need a Chia fullnode too?

While, Madmax designed his Gigahorse software to overlay/replace your existing Chia installation, I choose to keep the Docker images for the official Chia Network Inc. software and Madmax Gigahorse software separate.  This is with an eye to the future where incompatibilities may arise, support/development may stop etc.  

By keeping the two images separate, and requiring the running of a separate fullnode for Gigahorse, as with the other [[Forks]] one can always just stop running the Gigahorse container in the future with no impact on the main Chia container, keeping in mind the proprietary nature of Madmax's compressed plots.

## Can I use my CPU?

Yes, as shown in Madmax's comparison, one need not use a GPU until higher levels of plot compression:

![](https://user-images.githubusercontent.com/951738/217386439-751908c7-f1b3-4c4e-9c7a-073d9c9fa721.png)

## Can I use my GPU?

Yes, definitely on Linux and Unraid, probably not on Windows due to Docker deficiencies.  However this is being [investigated](https://github.com/guydavis/machinaris/issues/533), tested, and documented.  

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
        - ROC_ENABLE_PRE_VEGA=1
```
and add the following `devices` section at the same level as `environment`:

```
    devices:
        - "/dev/kfd:/dev/kfd"
        - "/dev/dri/:/dev/dri/"
```

### Intel iGPU

Extend the existing `environment` section  
```
    environment:
        - OPENCL_GPU=intel
```
and add the following `devices` section at the same level as `environment`:

```
    devices:
        - "/dev/dri/:/dev/dri/"
```

On the host machine, add the user that runs the container to the "video" and "render" groups.
```
sudo adduser $USER video
sudo adduser $USER render
```

To see if it worked, after the container starts, connect to it and type "clinfo"
```
docker exec -it machinaris-mmx bash
clinfo
```

You should see something like:
```
root@localhost:/chia-blockchain# clinfo 
Number of platforms                               1
  Platform Name                                   Intel(R) OpenCL HD Graphics
  Platform Vendor                                 Intel(R) Corporation
  Platform Version                                OpenCL 3.0 
  Platform Profile                                FULL_PROFILE
```