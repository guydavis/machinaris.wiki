# Portainer Setup

Machinaris runs well on Portainer. Here's a sample Docker run command to get you started.  You'll want to map this to Portainer launch configuration.

```
docker run --name='machinaris' -d -t -h $(hostname -s) -p 8444:8444 -p 8926:8926 -e TZ="America/Edmonton" -v '/home/USER/.machinaris':'/root/.chia':'rw' -v '/path/to/plots':'/plots':'rw' -v '/path/to/temp':'/plotting':'rw' ghcr.io/guydavis/machinaris
```

Change the following host paths and variables highlighted in bold, before running the command above:
* /home/**USER**/.machinaris: Will hold the application data, config, and logs for Chia, Plotman, and Machinaris.
* **/path/to/plots**: Will hold the finished plot files after plotting and when farming.
* **/path/to/temp**: Should be your fast temporary plotting space.
* **America/Edmonton**: Change to your [local timezone](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones).
