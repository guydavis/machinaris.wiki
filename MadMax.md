The [Madmax plotter](https://github.com/madMAx43v3r/chia-plotter) is a pipelined multi-threaded implementation that is very fast at sequential plot creation.  The goal with Madmax is to use as much of your CPU and disk resources as possible to create a single plot quickly, then move on to the next.  This is the opposite of the [stock Chia plotter](https://github.com/guydavis/machinaris/wiki/Chia#plotting), which really requires many parallel plotting jobs to be efficient.

Machinaris uses an [enhanced Plotman plotting manager](https://github.com/guydavis/plotman/tree/guydavis_madmax) to interface with both plotting backends: `chia` and `madmax`.  NOTE: Machinaris provides a full WebUI with plotting management, monitoring and remote control.  If you only need MadMax at the commandline in a Docker container, checkout the [great image by delucca](https://github.com/madMAx43v3r/chia-plotter#running-in-a-docker-container) instead..

## Plotman Config
As such, here is a good starting point for Plotman config when using `madmax`.  Start with a single Madmax plot allowed at one time, dial up threads and buckets to match your hardware:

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