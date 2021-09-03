*Start a [Discussion](https://github.com/guydavis/machinaris/discussions) or join our [Discord](https://discord.gg/mX4AtMTt87) Server for Machinaris support and to help out other users.*

# Synology

First, you'll need to enable the Docker package on your Synology NAS.  Then using the Docker admin UI offered by Synology, search for the 'machinaris' image and download it:

![Image](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/synology/20210901_164600.png)

Next, to farm your plots, add a volume mount for each folder (or a common parent), example shown:

![Image](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/synology/20210901_165345.png)

Leave network type as Bridge:

![Image](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/synology/20210901_165404.png)