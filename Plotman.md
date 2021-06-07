# Plotman Config

## Temporary Storage

### Tmp2

## Destination Storage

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