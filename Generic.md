*The project is still in beta, join the [Discord](https://discord.gg/mX4AtMTt87) for support and to help out.*

# Basic Docker Run

As Machinaris is a pure-Docker solution for running the Chia™ either as full-node, farmer-only, harvester-only, or plotter-only, the following general guidelines for Docker's `run` command are generally applicable.  However, we have platform-specific guides for [[Windows]], [[Linux]], [[Macintosh]], [[Unraid]], [[Portainer]], and others.

## Full-Node

## Plotter-only

## Farmer-only

## Harvester-only

# Post-Install Configuration

Once you have launched Machinaris, be sure to do the following, regardless of which platform you are using:

## Port-Forward TCP/8444

For your full-node, you must port-forward your router back to your Docker container on port tcp/8444.  This is required to stay synced and thus participating in farming challenges.