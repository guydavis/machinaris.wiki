# Plotman Config

Visit the Plotting | Settings page to view and edit the Plotman configuration file via the Machinaris WebUI as shown here:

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