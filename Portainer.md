# TODO

Here's a sample Docker run command from Unraid.  Need to map this to Portainer and provide a good write-up here.

```
docker run -d --name='machinaris' --net='host' -e TZ="America/Denver" -e HOST_OS="Unraid" -e 'TCP_PORT_8555'='8555' -e 'TCP_PORT_8444'='8444' -e 'TCP_PORT_8926'='8926' -e 'keys'='/root/.chia/mnemonic.txt' -v '/mnt/user/appdata/machinaris':'/root/.chia':'rw' -v '/mnt/user/data/crypto/chia/plots':'/plots':'rw' -v '/mnt/temp':'/plotting':'rw' -v '/mnt/user/data/misc/dev/machinaris/':'/machinaris-dev':'rw' -t 'ghcr.io/guydavis/machinaris'
```