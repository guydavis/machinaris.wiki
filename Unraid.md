The project is still in beta, join the [Discord](https://discord.gg/mX4AtMTt87) for support and to help out.

# Unraid Installation

[Unraid](https://unraid.net/) is a great solution to serve up both storage and applications throughout your house 24/7.  This combination makes it a particularly good choice to run the CHIA™ cryptocurrency network.

The application is listed in the Unraid Community Applications (aka 'Apps' tab) on Unraid.  Just search for Machinaris (or Chia™):

![](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/wiki/images/unraid-apps-tab.png)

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

### I already have the official Chia

You can definitely perform a fresh-install of Machinaris as above, but *if you're already running* the [official Docker](https://forums.unraid.net/topic/108203-support-partition-pixel-chia/), there is a quick way to copy the configuration over to Machinaris:
`cp -r /mnt/user/appdata/chia /mnt/user/appdata/machinaris` This has the benefit of copying both your existing `mnemonic.txt` and also all the GBs of blockchain you have probably already downloaded.
