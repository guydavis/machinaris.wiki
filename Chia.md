Machinaris bundles the latest official Chia™ binaries in the Docker image, installed on Ubuntu HirsuteHippo, following their [install guide](https://github.com/Chia-Network/chia-blockchain/wiki/INSTALL#ubuntudebian).  So, once Machinaris is running you can farm and plot straight away! 

## Farming

Visit the Settings | Farming page to view and edit the Chia configuration file via the Machinaris WebUI as shown here:

There are many settings in this file.  Here are some of the more important ones:
* log_filename: log/debug.log => Where log output, must be this file for log monitoring. Full in-container path is: `/root/.chia/mainnet/log/debug.log`
* log_stdout: False => Ensures Chia log output goes to the debug.log file, rather than stdout in Docker container.  This is required for log monitoring!
* log_level: INFO => INFO or lower is required for log monitoring.  Setting this to WARN or higher will break both alerts and challenge display.

## Plotting

By default, Machinaris will use the official Chia™ binaries for plotting.  The official plotter works best when run in parallel, via the [[Plotman]] plotting manager.  Here are the relevant sections from the Settings | Plotting page (plotman.yaml):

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
        tmpdir_stagger_phase_limit: 2

        # Don't run more than this many jobs at a time on a single temp dir.
        tmpdir_max_jobs: 2

        # Don't run more than this many jobs at a time in total.
        global_max_jobs: 4 

        # Don't run any jobs (across all temp dirs) more often than this, in minutes.
        global_stagger_m: 30

        # How often the daemon wakes to consider starting a new plot job, in seconds.
        polling_time_s: 20


# Plotting parameters.  These are pass-through parameters to chia plots create.
plotting:
        type: chia            # The stock Chia plotter
        k: 32
        e: False              # Use -e plotting option
        n_threads: 4          # Threads per job
        n_buckets: 128        # Number of buckets to split data into
        job_buffer: 3389      # Per job memory
```