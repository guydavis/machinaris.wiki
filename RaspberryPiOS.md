*Start a [Discussion](https://github.com/guydavis/machinaris/discussions) or join our [Discord](https://discord.gg/mX4AtMTt87) for support and to help out.*

# Install

Machinaris runs well inside Docker on Raspberry PiOS 64-bit systems, including [DietPi](https://dietpi.com/), when used as a [Harvester](https://github.com/guydavis/machinaris/wiki/Workers), connected to another system running as the Machinaris fullnode/controller.  

![Standalone](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/machinaris_workers.png)

Using the "New Worker" Launch Wizard, available on the Workers page of your Machinaris WebUI, it's easy to launch Machinaris in Harvester mode on your Pi device, to farm your plots.

# Troubleshooting

## Worker Memory

One Machinaris user noticed that some of his RaspPi systems reported memory on the Workers page, while others did not.  He tracked it down to an issue in the older Pi4 bootloader.  After updating to very latest version, Docker now allowed Machinaris to gather the memory usage of the container and report it on the Workers page.