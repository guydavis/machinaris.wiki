# Portainer Setup

Machinaris runs well on Portainer. Here's a sample Docker run command to get you started.  You'll want to map this to Portainer launch configuration.

```
docker run -d --name='machinaris' --net='host' -e TZ="America/Denver" -e 'TCP_PORT_8555'='8555' -e 'TCP_PORT_8444'='8444' -e 'TCP_PORT_8926'='8926' -v '/home/user/.machinaris':'/root/.chia':'rw' -v '/path/to/plots':'/plots':'rw' -v '/path/to/temp':'/plotting':'rw' -t 'ghcr.io/guydavis/machinaris'
```

Change the following host paths in above:
* /home/user/.machinaris: Will hold the application data, config, and logs for Chia, Plotman, and Machinaris.
* /path/to/plots: Will hold the finished plot files after plotting and when farming.
* /path/to/temp: Should be your fast temporary plotting space.

More details on [other launch modes](https://github.com/guydavis/machinaris/wiki/Generic#plotter-only) are available too.