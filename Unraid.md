*The project is still in beta, join the [Discord](https://discord.gg/mX4AtMTt87) for support and to help out.* Also, check out the [Unraid Support](https://forums.unraid.net/topic/108896-support-machinaris-chia-cryptocurrency-farming-plotman-plotting-unraid-webui) forum.

# Unraid Installation

[Unraid](https://unraid.net/) is a great solution to serve up both storage and applications throughout your house 24/7.  This combination makes it a particularly good choice to run the CHIA™ cryptocurrency network, both for farming and plotting.

The application is listed in the Unraid Community Applications (aka 'Apps' tab) on Unraid.  Just search for Machinaris (or Chia™):

![AppsTab](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/unraid-apps-tab.png)

On the install screen, you must change the following paths to suit your system:
* /mnt/user/data/path/to/plots: Will hold the finished plot files after plotting and when farming. Can be on your array or unassigned disks.
* /mnt/path/to/temp: Should be your fast temporary plotting space, likely [SSDs](https://github.com/Chia-Network/chia-blockchain/wiki/SSD-Endurance). Can be unassigned disks or an extra Raid-0 cache pool. Don't use your Unraid array!

![Settings](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/unraid-docker-settings.png)

If you have an existing private key mnemonic, place in a text file here `/mnt/user/appdata/machinaris/mnenomic.txt` as a single line with spaces between the words.   If you don't have an existing private key, don't worry! You'll be able to generate a new key on first run.

NOTE: By default, Machinaris is configured to run as a full-node with all services.  However, you may optionally specify a [`mode` environment variable](https://github.com/guydavis/machinaris/wiki/Generic#full-node) to launch as only a farmer, harvester, or just plotter.

# Post-Install Configuration

Once you have Machinaris installed on your Unraid server, you should follow these [generic post-install setup](https://github.com/guydavis/machinaris/wiki/Generic#post-install-configuration) steps.

## Tips and Tricks

Please learn from my mistakes, regarding disks, shares, and hardware:

DO's:
* Use SSDs for your temporary plotting space.
* Use Unraid HDD array or unassigned HDD devices to store your completed plots. 

DON'T's:
* Don't use the Unraid HDD array for temporary plotting space.  This is super slow!

## Frequently Asked Questions

### Can I migrate from the official Chia Docker image?

You can definitely perform a fresh-install of Machinaris as above, but *if you're already running* the [official Docker](https://forums.unraid.net/topic/108203-support-partition-pixel-chia/), there is a quick way to copy the configuration over to Machinaris:
`mkdir -p /mnt/user/appdata/machinaris && cp -r /mnt/user/appdata/chia/* /mnt/user/appdata/machinaris/` This has the benefit of copying both your existing `mnemonic.txt` and also all the GBs of blockchain you have probably already downloaded.
