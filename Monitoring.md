Advanced dashboard monitoring of the blockchain status (farming and harvesting only) can be accomplished with either [Farmr](#farmr) or [Grafana](#grafana).  Both are optional add-ons which enhance and complement the basic monitoring and alerting provided for farming, harvesting, and plotting by Machinaris itself.

# Farmr

(Farmr)(https://farmr.net) is a web dashboard that allows you to monitor your farm (Chia & forks) and sends notifications when blocks are found and new plots are completed through a discord bot. It can link multiple farmers/harvesters to your account.  

## Configuration

Each Machinaris container (farmer/harvester) contains the `farmr` binary which sends monitoring reports from your network to the Farmr.net endpoints on the public Internet.  This occurs only when you register each Machinaris container with the Farmr.net dashboard using the unique Farmr device ID.  

This ID can be viewed in the Machinaris WebUI on the Workers page.  Select the Worker by row, and click into it for details.  

![Worker](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/farmr_worker_details.png)

Then copy this Farmr ID value, including the fork currency symbol on the end, into the 'Add Device' (plus button in top-right) of the Farmr.net dashboard.  Look for a message of 'Linked ID with success' in the bottom-left to indicate the Machinaris container will now submit monitoring reports. 

![Worker](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/farmr_add_device.png)

**NOTE:** Due to the way the `farmr` binary continually terminates itself until the Device ID is linked to an account on Farmr.net, you need to **restart the Machinaris container** to get `farmr` submitting reports consistently, to appear in the dashboard.  Please be patient before submitting defects related to Farmr.net.

![Worker](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/farmr_xfx_dashboard.png)

# Grafana

*Note: This was a user-contributed solution provided in May 2021.  It has not be validated with more recent versions of Machinaris.*

The Grafana dashboard platform can be used to build beautiful reporting of your Chia farming and plotting.  Here are some great pre-built dashboards to try:

## ChiaMon
![](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/chiamon_machinaris_01.png)
### Unraid
**Prerequirements**
* in a normal Unraid Setup the appdata is located in `/mnt/user/appdata`  
* Setup Machinaris from the 'Community Applications' Page
* check that `git` is installed (verify with `git --version`)
* `docker-compose` installed ([Get `docker-compose` on Unraid](https://github.com/guydavis/machinaris/wiki/Unraid#get-docker-compose-in-unraid))

in your unraid terminal (not in the machinaris container) cd into appdata  
`cd /mnt/user/appdata`  
then clone the repository from chiamon  
`git clone https://github.com/retzkek/chiamon`  
then go into the chiamon directory  
`cd chiamon`  
then edit the docker-compose.yml to fit your settings  
`vi docker-compose.yml` / `nano docker-compose-yml`  
  
**example:**  
  
```version: '2'
services:
  mtail:
    build: mtail
    command:
      - "-progs"
      - "/etc/mtail"
      - "-logs"
      - "/var/log/chia/debug.log"
      - "-logtostderr"
    volumes:
      - /mnt/user/appdata/machinaris/mainnet/log/:/var/log/chia/
    network_mode: host
  node_exporter:
    image: quay.io/prometheus/node-exporter:latest
    command:
      - '--path.rootfs=/host'
    pid: host
    volumes:
      - '/:/host:ro'
    network_mode: host
  chia_exporter:
    build: chia_exporter
    command:
      - "-cert"
      - "/etc/chia.crt"
      - "-key"
      - "/etc/chia.key"
    volumes:
      - /mnt/user/appdata/machinaris/mainnet/config/ssl/full_node/private_full_node.crt:/etc/chia.crt
      - /mnt/user/appdata/machinaris/mainnet/config/ssl/full_node/private_full_node.key:/etc/chia.key
    network_mode: host
  prometheus:
    build: prometheus
    volumes:
      - prom_data:/prometheus
    network_mode: host
  loki:
    image: grafana/loki:2.0.0
    command: -config.file=/etc/loki/local-config.yaml
    network_mode: host
  promtail:
    build: promtail
    volumes:
      - /mnt/user/appdata/machinaris/mainnet/log:/var/log/chia
      - /mnt/user/appdata/machinaris/plotman/logs:/var/log/plotter
    command: -config.file=/etc/promtail/config.yml
    network_mode: host
  grafana:
    build: grafana
    network_mode: host
volumes:
  prom_data:
```
--> just edit line 20 from the node_exporter section to `- '/:/host:ro'`  
here with the original docker-compose.yaml (`- '/:/host:ro,rslave'`) it will throw a error  

then compile the containers with  
`docker-compose up -d`  
  
if everything is working you can go to `http://IP_OF_YOUR_SERVER:3000` to visit Grafana