*The project is still in beta, start a [Discussion](https://github.com/guydavis/machinaris/discussions) or join our [Discord](https://discord.gg/mX4AtMTt87) for support and to help out.*

# Install

Machinaris runs well inside Docker on Linux systems such as Ubuntu and others. The following guide covers a standalone install on a single machine. 

![Standalone](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/machinaris_standalone.png)

Machinaris also supports monitoring and controlling [multiple worker installs](https://github.com/guydavis/machinaris/wiki/Workers) on your local-area-network.

First, install and configure Docker for Linux. As you're going to pull a public image, you should not need to [`docker login`](https://docs.docker.com/engine/reference/commandline/login/).

Then follow the [Docker Run guide](https://github.com/guydavis/machinaris/wiki/Docker).  Docker Compose is also supported.

# Upgrade

First, be sure you are done plotting as updating/restarting the container will kill any running plotting jobs.  When ready, do this:
```
docker stop machinaris
docker rm machinaris
docker rmi ghcr.io/guydavis/machinaris:test
docker run ...
```
This will stop the Machinaris container and remove the old Machinaris image.  It should NOT delete/touch any files in your .machinaris folder, including your mnemonic.txt file.  When you execute your docker run again, it will pull the latest release and start up for you.  Then browse to http://localhost:8926 or similar.