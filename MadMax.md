The [Madmax plotter](https://github.com/madMAx43v3r/chia-plotter) is a pipelined multi-threaded implementation that is very fast at sequential plot creation.  The goal with Madmax is to use as much of your CPU and disk resources as possible to create a single plot quickly, then move on to the next.  This is the opposite of the [stock Chia plotter](https://github.com/guydavis/machinaris/wiki/Chia#plotting), which really requires many parallel plotting jobs to be efficient.

Machinaris uses an [enhanced Plotman plotting manager](https://github.com/guydavis/plotman/tree/guydavis_madmax) to interface with both plotting backends: `chia` and `madmax`.  NOTE: Machinaris provides a full WebUI with plotting management, monitoring and remote control.  If you only need MadMax at the commandline in a Docker container, checkout the [great image by delucca](https://github.com/madMAx43v3r/chia-plotter#running-in-a-docker-container) instead.

## Plotman Config
Here is a good starting point for Plotman config when using `madmax`.  Start with a single Madmax plot allowed at one time, dial up threads and buckets to match your hardware:

```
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

        # Optional: Allows overriding some characteristics of certain tmp
        # directories. This contains a map of tmp directory names to
        # attributes. If a tmp directory and attribute is not listed here,
        # it uses the default attribute setting from the main configuration.
        #
        # Currently support override parameters:
        #     - tmpdir_max_jobs
        #tmp_overrides:
                # In this example, /mnt/tmp/00 is larger than the other tmp
                # dirs and it can hold more plots than the default.
                #/mnt/tmp/00:
                #        tmpdir_max_jobs: 5

        # Optional: tmp2 directory.  If specified, will be passed to
        # madmax chia_plot as -2.  Only one tmp2 directory is supported.
        # tmp2: /mnt/tmp2

        # One or more directories; the scheduler will use all of them.
        # These again are presumed to be on independent physical devices,
        # so writes (plot jobs) and reads (archivals) can be scheduled
        # to minimize IO contention.
        # REMEMBER ALL PATHS ARE IN-CONTAINER, THEY MAP TO HOST PATHS
        dst:
                - /plots

# Plotting scheduling parameters
scheduling:
        # Run a job on a particular temp dir only if the number of existing jobs
        # before tmpdir_stagger_phase_major tmpdir_stagger_phase_minor
        # is less than tmpdir_stagger_phase_limit.
        # Phase major corresponds to the plot phase, phase minor corresponds to
        # the table or table pair in sequence, phase limit corresponds to
        # the number of plots allowed before [phase major, phase minor]
        tmpdir_stagger_phase_major: 4
        tmpdir_stagger_phase_minor: 0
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