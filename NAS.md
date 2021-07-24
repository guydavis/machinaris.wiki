Installing Machinaris on NAS systems that support Docker is a good approach to use resources you likely have running 24/7.  Machinaris can be run as a full-node or just as a farmer, harvester, or plotter.

## TrueNAS Scale

Machinaris currently works with [TrueNas Scale](https://www.truenas.com/truenas-scale/) using the [Docker Shell](https://github.com/guydavis/machinaris/wiki/Docker).  Seems best way is to [edit the launch config](https://github.com/guydavis/machinaris/issues/94#issuecomment-886045267) which loses the required `tty` setting.

Machinaris has not been tested on TrueNas Core / Enterprise / or FreeNas

## Qnap

Users have reported being able to create a Docker container following the QNap wizard-process, mapping the environment variables and volume mounts described in the general [Docker guide](https://github.com/guydavis/machinaris/wiki/Docker), to QNap container settings.  Thanks for the testing feedback to user Brancliff.

## Synology

Please see the [generic Docker guide](https://github.com/guydavis/machinaris/wiki/Docker) for the environment variables and volume mounts needed to run Machinaris on Synology.  Please let the team know the tips you have when successful!