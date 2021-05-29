*The project is still in beta, join the [Discord](https://discord.gg/mX4AtMTt87) for support and to help out.*

Releases of Machinaris can be found on:
* [GitHub](https://github.com/guydavis/machinaris/releases)
* [Dockerhub](https://hub.docker.com/r/guydavis/machinaris)

The most recent [ChangeLog](https://github.com/guydavi/machinaris/blob/main/CHANGELOG.md) is found on Github.

## Branches

The following image tags will be available:
* `ghcr.io/guydavis/machinaris`  (aka: `docker pull ghcr.io/guydavis/machinaris:latest`) <-- This is the one you want.  Stable release!
* `ghcr.io/guydavis/machinaris:test` --> Generally holds upcoming changes, stable enough for testing out the new stuff.
* `ghcr.io/guydavis/machinaris:develop` --> Changes regularly as development happens, not stable.  Will break!

## Chiapos

As of May 2021, the [Chiapos multithreading improvements](https://github.com/xrobau/chiapos) are available in a separate Machinaris image, for potentially improving plotting speed, particularly on faster/newer CPUs.  While it doesn't speed plotting up on all systems, you may want to give it a try **at your own risk**.  This image is exactly the Machinaris mainine plus the [patch](https://gist.github.com/SippieCup/8420c831ffcd74f4c4c3c756d1bda912).  To use it, pull image:
* ghcr.io/guydavis/machinaris:v0.3.0-chiapos



