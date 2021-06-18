##### Table of Contents  
* [Plotman Config](#plotman-config)  
* => [Temporary Storage](#temporary-storage) 
* => [Destination Storage](#destination-storage)  
* => [Scheduling](#scheduling)
* => [Plotting](#plotting) 
* => [Archiving](#archiving) 
* [Plotting View](#plotting-view)  

# Plotman Config

Visit the Settings | Plotting page to view and edit the Plotman configuration file via the Machinaris WebUI as shown here:

![Config](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/machinaris_settings.png)

## Temporary Storage

This tells Plotman the directory to use for fast temporary plotting storage. Assuming that you took the default in-container path of `/plotting`, then the Plotman settings already point there.  

```
...
directories:
    ...
    tmp:
       - /plotting
 ...
```

For more than one temporary plotting folder, see [these config directions](https://github.com/guydavis/machinaris/wiki/FAQ#can-i-use-two-or-more-temporary-plotting-directories).  As well, it is possible to configure a path to a second-stage (optional) `tmp2` plotting space, however most don't need this.

**Warning**: By default, if starting up Plotman on the Plotting page, and no plotting jobs are present within Machinaris, then any `*.tmp` files in your temporary folder paths WILL BE DELETED.  Therefore, do not point other tools/plotters at the same temporary storage path.  Machinaris and Plotman expect exclusive use of your temporary storage path.  If you must share your temporary storage, create two separate folders on it, allowing Machinaris exlusive use of one folder.

## Destination Storage

This tells Plotman the directory to use for completed plot storage. Assuming that you took the default in-container path of `/plots`, then the Plotman settings already point there.  

```
...
directories:
    ...
    dst:
       - /plots
 ...
```

For more than one completed plots folder, see [these config directions](https://github.com/guydavis/machinaris/wiki/FAQ#can-i-use-two-or-more-final-destination-directories-to-hold-my-plots).

## Scheduling

Scheduling settings tell Plotman when to start additional concurrent plotting jobs.  Here are the defaults that are well-suited for a 1 TB temp drive space each:

* tmpdir_stagger_phase_major: 2  -> Major phase # to wait before starting next set of plots.  Example: phase 2:1
* tmpdir_stagger_phase_minor: 1  -> Minor phase # to wait before starting next set of plots.  Example: phase 2:1
* tmpdir_stagger_phase_limit: 2  -> Max # of plots per temp dir in the stagger phase (above) allowed.
* tmpdir_max_jobs: 4  -> Don't run more than this many jobs at a time on a single temp dir.
* global_max_jobs: 4  -> Don't run more than this many jobs at a time in total.

For example, if you had 2 temp drives of 1 TB each, you would increase `global_max_jobs` to 8 and leave `tmpdir_max_jobs` at 4.

## Plotting

Machinaris supports two plotting backends:
1. The official [chia plotter](https://github.com/Chia-Network/chia-blockchain).
2. The pipelined multi-threaded [madmax plotter](https://github.com/madMAx43v3r/chia-plotter).

Under the `plotting` section in the Settings | Plotting page, the `type` attribute can be either the default `chia` or optionally `madmax`.

For the `chia` plotter, you are aiming for parallel plotting as [outlined above](https://github.com/guydavis/machinaris/wiki/Plotman#scheduling).  For the `madmax` plotter, you are aiming for sequential plotting using as many cores as possible.  As such, here is a good starting point for Plotman config when using `madmax`:

```
# Plotting scheduling parameters
scheduling:
        # Run a job on a particular temp dir only if the number of existing jobs
        # before tmpdir_stagger_phase_major tmpdir_stagger_phase_minor
        # is less than tmpdir_stagger_phase_limit.
        # Phase major corresponds to the plot phase, phase minor corresponds to
        # the table or table pair in sequence, phase limit corresponds to
        # the number of plots allowed before [phase major, phase minor]
        tmpdir_stagger_phase_major: 2
        tmpdir_stagger_phase_minor: 1
        # Optional: default is 1
        tmpdir_stagger_phase_limit: 1

        # Don't run more than this many jobs at a time on a single temp dir.
        tmpdir_max_jobs: 1

        # Don't run more than this many jobs at a time in total.
        global_max_jobs: 1

        # Don't run any jobs (across all temp dirs) more often than this, in minutes.
        global_stagger_m: 30

        # How often the daemon wakes to consider starting a new plot job, in seconds.
        polling_time_s: 20


# Plotting parameters.  These are pass-through parameters to chia plots create.
# See documentation at
# https://github.com/Chia-Network/chia-blockchain/wiki/CLI-Commands-Reference#create
plotting:
        farmer_pk: YOUR_FARMER_PUBLIC_KEY_HERE
        pool_pk: YOUR_POOL_PUBLIC_KEY_HERE

        type: madmax          # Either stock 'chia' plotter or 'madmax' plotter 
        n_threads: 4          # Default is 4, crank up if you have many cores
        n_buckets: 256        # Default is 256
```

WARNING: *Do not* try to run `madmax` with as many concurrent plots (`tmpdir_max_jobs` and `global_max_jobs`) as the official `chia` plotter.  Your computer will explode!

## Archiving 

Plotman supports optional archiving of completed plots to a plot storage machine running rsync. 

First, configure your final plot storage server to run an rsync daemon.

Example rsyncd.conf for a system with different disks mounted at /mnt/disks as /mnt/disks/plots1, /mnt/disks/plots2, etc.
```
uid             = root
gid             = root
use chroot      = no
max connections = 4
pid file        = /var/run/rsyncd.pid
timeout         = 600
port            = 12000

[disks]
    path = /mnt/disks
    comment = disks
    read only = FALSE
```

2. When launching Machinaris, [import the SSH private key](https://github.com/guydavis/machinaris/wiki/Keys) for your plot storage server above. 

For example, you could run Machinaris pointing to your id_rsa private key as follows:

```
/Users/USER/.ssh/id_rsa:/id_rsa:ro
```

3. Then configure Plotman for archiving on the Plotting | Settings page:

```
...
directories:
    ...
    archive:
       rsyncd_module: disks
       rsyncd_path: /mnt/disks
       rsyncd_bwlimit: 80000  # Bandwidth limit in KB/s
       rsyncd_host: aragorn
       rsyncd_user: root
 ...
```

4. Finally, on launching the Machinaris container, enter the in-container shell and start the plotman archiving loop.  Note, this manual step is only required until Issue #88 is fixed.

```
docker exec -it machinaris bash
plotman archive
```

Running Plotman interactively, shows the first archive target found with adequate space is used:
![Plotman Interactive](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/plotman_interactive.png)

Here's an example showing the transfer of a plot automatically:
![Plotman Archive](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/plotman_archive.png)

## More Details

Additional details on Plotman configuration are available at that [project's wiki](https://github.com/ericaltendorf/plotman/wiki/Configuration).

# Plotting View

![Plotting](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/machinaris_plotting.png)

The Plotting page shows the `plotman status` output including the following columns:

* plot_id: The 8-character unique prefix identifying the plot being created.
* k: The [k-size](https://www.chia.net/2021/02/22/plotting-basics.html) determines the end size of the completed plot. Default is 32.
* tmp: The in-container path to the temporary plotting space being used.
* dst: The in-container path to the final destination of the completed plot.
* wall: The time (HH:MM) on the wall spent so far by the plotting process, as recorded by the container OS.
* phase: The major:minor [plotting phase](https://www.chia.net/2021/02/22/plotting-basics.html) of the job. Ranges from 1:1 to 4:0.  Spends most time in phases #1 and #3.
* size: Current size of the temporary plotting files for a single plotting job.  Varies by phase, but can hit 267 GB or so for a k=32 plot.
* pid: Process identifier which uniquely identifies the plotting job process in the container OS.
* stat: [Status of job](https://github.com/ericaltendorf/plotman/blob/main/src/plotman/job.py#L361): RUN (running), STP (stopped), DSK (disk wait), SLP (sleeping), or the status of OS process. 
* mem: Memory currently used by the plotting job process.
* user: [Time spent](https://stackoverflow.com/a/556411/3072265) by process executing its own code.
* sys: [Time spent](https://stackoverflow.com/a/556411/3072265) by the process executing OS kernel code.
* io: Time spent by the process waiting on disk input/output.