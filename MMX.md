[MMX](https://github.com/madMAx43v3r/mmx-node) is another Proof of Space and Time (PoST) crypto, similar to Chia. MMX is **NOT** simply a fork of Chia however, being a fresh codebase on a new blockchain.  They **DO NOT** share the same plot files.

MMX support in Machinaris is very early and requires you run `:develop` images on all your Machinaris containers.  Expect things to break, not just in MMX, but in Machinaris WebUI and other containers as well as you upgrade frequently.  If this does not sound fun to you, then stick with the last official release (aka `:latest` images).

That said, I welcome feedback from those brave enough to test.  MMX looks like a promising blockchain and Machinaris will be there to provide useful WebUI for MMX as it transitions from test mode to mainnet release.

# Installation

To start trying out MMX:
1. On Unraid, install this [test template](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/machinaris-mmx.xml.off).  Save it to `/boot/config/plugins/dockerMan/templates-user/my-machinaris-mmx.xml` on your Unraid filesystem.  Then go to Unraid Docker UI, click 'Add Container' and choose: Machinaris-MMX from the list.  Complete form and deploy.  NOTE: You also need to update all your other Machinaris containers to `:develop` image tag as well.  PLEASE WAIT **AT LEAST 15 MINUTES** FOR A COMPLETE STARTUP OF THE MACHINARIS-MMX CONTAINER!
2. On Linux, Windows, etc, add a new section to your `docker-compose.yml` for `machinaris-mmx` following the example of others.  Here are the two relevant ports:

## Ports: 
* Machinaris API Port: 8940
* MMX Network Peer Port: 12332  (for `test2` network, will likely change for new test nets)

# Configuration

Once the Machinaris-MMX container has been running for a while, visit the Machinaris WebUI and look for the `mmx` fork to appear on the Wallets, Keys, Connections, Workers, and Summary pages.

To configure plotting, note the Keys page values for MMX, then switch to Settings | Plotting page, choose your fullnode worker and `mmx` as the fork.  The farmer and 


