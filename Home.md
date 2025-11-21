# Project Closure

Hi all, as an update on the future of Machinaris, I want to set everyone's expectations for CNI group's plans for Chia's new plot format.  Machinaris is essentially a bundling of various tools and forks that sprouted up around Chia when it first appeared years ago.  With the loss of interest in Chia, all those related tools have been dropped by their authors.

As well, my own interest in the Chia ecosystem has waned considerably, so I simply don't want to invest a lot of upcoming time in trying to patch all the various old tools (plotman, chiadog, madmax, gigahorse, bladebit, etc...) that will inevitably break/change when CNI's new plot format finally drops.

I think this will likely mean the end of this project.   For those that want to continue running Machinaris against the current format plots, using Chia 2.5.X, that should be possible until CNI releases an urgent security fix or some other backwards-incompatible change.  Thanks everyone for the support over the years, it's been fun. 

***

Welcome to the Machinaris wiki!  Building upon the [official Chia™ binaries](https://github.com/orgs/Chia-Network), [Machinaris](https://github.com/guydavis/machinaris) bundles the [Plotman](https://github.com/ericaltendorf/plotman) plotting manager and [Chiadog](https://github.com/martomi/chiadog) log monitor along with a simple WebUI:

![](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/machinaris_home.png)

Powerful plotters like [Madmax](https://github.com/guydavis/machinaris/wiki/MadMax) and [Bladebit](https://github.com/guydavis/machinaris/wiki/Bladebit) are also included, along with various [forks](https://github.com/guydavis/machinaris/wiki/Forks) for double-farming.  Drive [health monitoring](https://github.com/guydavis/machinaris/wiki/Drives) too!

# Getting Started

Installation instructions are available for many platforms:

* [[Windows]]
* [[MacOS]] - both Intel and Apple Silicon supported.
* [[Linux]] - including Ubuntu and others
* [[RaspberryPiOS]]
* [[Unraid]], [[Synology]], and [[QNap]]
* and other [[Docker]] via `docker compose`

*Start a [Discussion](https://github.com/guydavis/machinaris/discussions) or join our [Discord](https://discord.gg/mX4AtMTt87) for support and to help out.*

# Basic Configuration

1. [[Keys]] - How create or import your Chia™ keys into Machinaris on container startup.
1. [[Pooling]] - How to create a "PlotNFT" and join a Chia pool, obtaining the keys necessary for plotting.
1. [Plotting](https://github.com/guydavis/machinaris/wiki/Plotman) - Configuring plotting using either the [Chia](https://github.com/guydavis/machinaris/wiki/Chia#plotting), [Madmax](https://github.com/guydavis/machinaris/wiki/MadMax) or [Bladebit](https://github.com/guydavis/machinaris/wiki/Bladebit) plotter.
1. [Farming](https://github.com/guydavis/machinaris/wiki/Chia#farming) - Farming your plots, validating with both Challenges and Partial Proofs.
1. [Monitoring](https://github.com/guydavis/machinaris/wiki/ChiaDog) - Tracking your farm's daily progress. Receiving alerts and notifications of events.

*Questions? Read the [[FAQ]] and [[Troubleshooting]] pages. Then start a [Discussion](https://github.com/guydavis/machinaris/discussions) or join our [Discord](https://discord.gg/mX4AtMTt87) for support.*

# Advanced Configuration

* [[Workers]]: Managing the farming and plotting on multiple Machinaris systems, all from a single WebUI.
* [[Forks]]: Multi-farming the same plots on other blockchains too.
* [[Proxying|Nginx]]: Exposing Machinaris WebUI behind a [Nginx web server](https://www.nginx.com/), such as [SWAG](https://blog.linuxserver.io/2020/08/21/introducing-swag/).
* [[Monitoring]]: Advanced dashboards for additional insight into your farm, including Farmr and Grafana.
* [[Scaling]]: Deployment on hundreds workers (forks), harvesting many tens of thousands of plots, totaling many petabytes of storage.
* [[Hardware]]: Tips on hardware configuration for Machinaris specifically and Chia in general.
