*The project is still in beta, start a [Discussion](https://github.com/guydavis/machinaris/discussions) or join our [Discord](https://discord.gg/mX4AtMTt87) for support and to help out.*

Machinaris runs well inside Docker on MacOS (Intel) systems, though unfortunately not yet MacOS (Apple) systems. The following guide covers a standalone install on a single machine. 

![Standalone](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/machinaris_standalone.png)

Machinaris also supports monitoring and controlling [multiple worker installs](https://github.com/guydavis/machinaris/wiki/Workers) on your local area network.

First, install and configure [Docker Desktop](https://hub.docker.com/editions/community/docker-ce-desktop-mac) for MacOS.

## Launching Machinaris

In Terminal, enter the following command:

```
docker run --name machinaris -t -p 8444:8444 -p 8926:8926 -e TZ=MY_TIMEZONE -v /Users/MY_USERNAME/.machinaris:/root/.chia:rw -v /Volumes/MY_PLOTTING_DRIVE:/plotting:rw -v /Volumes/MY_PLOTS_DRIVE:/plots:rw -d ghcr.io/guydavis/machinaris:test
```

Replacements above to make are:
* MY_TIMEZONE: Change to your local timezone such as `America\Edmonton`.  Use `TZ database name` from [this list](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones#List).
* MY_USERNAME: Your username in MacOS.  Gives path like ->  /Users/jimbo/.machinaris
* MY_PLOTTING_DRIVE: Probably the volume, and optionally path, to your fast temporary plotting space.
* MY_PLOTS_DRIVE: Probably the volume, and optionally path, to your finished plots storage.

When you run this command, you will be launching a fullnode of Chia along with Plotman CLI and Machinaris WebUI on top.  Check the Docker log output and browse to http://localhost:8926.

![MacOS](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/machinaris_macos.png)

NOTE: 
* If you have an existing private key mnemonic, you can [import it](https://github.com/guydavis/machinaris/wiki/Keys#import-key-mnemonic).  Otherwise, Machinaris will prompt you to [generate a new one](https://github.com/guydavis/machinaris/wiki/Keys#or-generate-new-key) on first launch.
* If you don't want to run a full-node, but [just want to plot](https://github.com/guydavis/machinaris/wiki/Generic#plotter-only) for example, then add `-e mode=plotter` to above run command. Other modes include `farmer` and `harvester`.
* Docker requires ports exposed via `-p 8926:8926` such as in above example.  If you can't reach the WebUI, please double check this is present in your `docker run` command.

# Post-Install Configuration

Once you have Machinaris installed on your Macintosh, you should follow these [generic post-install setup](https://github.com/guydavis/machinaris/wiki/Docker#post-install-configuration) steps.