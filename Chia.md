Machinaris bundles the latest official Chia™ binaries in the Docker image, installed on Ubuntu HirsuteHippo, following their [install guide](https://github.com/Chia-Network/chia-blockchain/wiki/INSTALL#ubuntudebian).  So, once Machinaris is running you can farm and plot straight away! 

## Farming

### Validation

To ensure you are farming successfully, see the Challenges being updated on the Summary page, multiple times a minute.  As well, if pooling, you should see Partial Proofs being sent to your pool as proof of space.

### Check

On the Farming page, each plot will be eventually Checked ('c' column) and Analyzed ('a' column) after initial creation. The Checked column can be filtered by entering values 'GOOD' (check-mark circle icon) or 'BAD' (exclamation point triangle icon) into the search box.  NOTE: The absence of an icon in the Checked column for a plot does NOT automatically mean the plot is BAD. It simply means the plot has not yet been checked. 

### Analyze

If the plot was made with Machinaris, then Plotman will have an Analyze result showing the time spent during plotting for it.  The absence of a stop-watch icon indicates the plot has either not been analyzed yet (too new) or, more likely, that the plot was created outside Machinaris by some other plotting software.  Such external plots are fine, they will be farmed, you just won't see the Plotman Analyze result showing plotting speed for them.

### Config
Visit the Settings | Farming page to view and edit the Chia configuration file via the Machinaris WebUI as shown here:

There are many settings in this file.  Here are some of the more important ones:
* log_filename: log/debug.log => Where log output, must be this file for log monitoring. Full in-container path is: `/root/.chia/mainnet/log/debug.log`
* log_stdout: False => Ensures Chia log output goes to the debug.log file, rather than stdout in Docker container.  This is required for log monitoring!
* log_level: INFO => INFO or lower is required for log monitoring.  Setting this to WARN or higher will break both alerts and challenge display.

## Plotting

Machinaris can use the official Chia™ binaries for plotting.  The official plotter works best when run in parallel, via the [[Plotman]] plotting manager.  This is not the default as it is slow and pointless compared to [[Madmax]] or [[Bladebit]].

### Config

```
# Learn more about Plotman at https://github.com/ericaltendorf/plotman
# https://github.com/ericaltendorf/plotman/wiki/Configuration#versions
version: [2]

logging:
        # DO NOT CHANGE THIS IN-CONTAINER PATH USED BY MACHINARIS!
        plots: /root/.chia/plotman/logs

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

        # Optional: tmp2 directory.  If specified, will be passed to
        # the chia and madmax plotters as the '-2' param.
        # tmp2: /plotting2

        # One or more directories; the scheduler will use all of them.
        # These again are presumed to be on independent physical devices,
        # so writes (plot jobs) and reads (archivals) can be scheduled
        # to minimize IO contention.
        # REMEMBER ALL PATHS ARE IN-CONTAINER, THEY MAP TO HOST PATHS
        dst:
                - /plots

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
        tmpdir_stagger_phase_major: 2
        tmpdir_stagger_phase_minor: 1
        # Optional: default is 1
        tmpdir_stagger_phase_limit: 1

        # Don't run more than this many jobs at a time on a single temp dir.
        # Increase for staggered plotting by chia, leave at 1 for madmax sequential plotting
        tmpdir_max_jobs: 1

        # Don't run more than this many jobs at a time in total.
        # Increase for staggered plotting by chia, leave at 1 for madmax sequential plotting
        global_max_jobs: 1 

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

# Configure the plotter.  See: https://github.com/guydavis/machinaris/wiki/Plotman#plotting
plotting:
        # See Keys page, for 'Farmer public key' value
        farmer_pk: REPLACE_WITH_THE_REAL_VALUE
        # ONLY FOR OLD SOLO PLOTS, COMMENT OUT IF PORTABLE PLOTTING!!!
        pool_pk: REPLACE_WITH_THE_REAL_VALUE
        # See 'Settings | Pools' page, for 'P2 singleton address' value, UNCOMMENT IF PORTABLE PLOTTING!!!
        #pool_contract_address: REPLACE_WITH_THE_REAL_VALUE

        # If you enable 'chia', plot in *parallel* with higher tmpdir_max_jobs and global_max_jobs
        # If you enable 'madmax', plot in *sequence* with very low tmpdir_max_jobs and global_max_jobs
        type: chia

        # The chia plotter: https://github.com/Chia-Network/chia-blockchain
        chia:
                k: 32                # k-size of plot, leave at 32 most of the time
                e: False             # Disable bitfield back sorting (default is True) 
                n_threads: 2         # Threads per job
                n_buckets: 128       # Number of buckets to split data into
                job_buffer: 3389     # Per job memory

        # The madmax plotter: https://github.com/madMAx43v3r/chia-plotter
        madmax:
                n_threads: 4          # Default is 4, crank up if you have many cores
                n_buckets: 256        # Default is 256

        bladebit:
                # BladeBit plotter: https://github.com/harold-b/bladebit
                threads: 2            # Threads per job
                no_numa: false        # Whether to disable NUMA memory support or not
```

### Harvesting

To launch Machinaris on another computer with plots, which will connect to your Machinaris fullnode, please see the [[Workers]] page.

## Analyze

Using Plotman, Machinaris is able to offer an analysis of the time spent in each plotting phase for completed plots.  This includes plots created on other Machinaris systems, such as a [worker](https://github.com/guydavis/machinaris/wiki/Workers) connected to the Machinaris controller.

To view the stats, just click on the small stopwatch icon to the far right of the Plots table on Farming page.

![Analyze](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/plot_analyze.png)

Notes: Machinaris checks for the plot job log (by plot_id) on all connected and responding workers (including the fullnode if plotting).  If the plot_id appear in no completed plot job files (~/.machinaris/plotman/logs/), then you will see an error such as this:

![Not Found](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/plot_analyze_not_found.png)