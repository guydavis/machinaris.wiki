Machinaris' primary goal is to be an all-one-solution that allows easy farming and plotting through control and monitoring of your entire farm.  
* For many, their entire farm may be a single [[Docker]] container running just the Chia blockchain on a bit of spare drive space.  
* Others may add workers farming the same plots to additional [[forks]] such as [[Flax]] and [[HDDCoin]].  
* They may increase their plotting speed by controlling other [[workers]] on their LAN.

Eventually, they may scale up their operation to be a deployment on hundreds workers (forks), harvesting many tens of thousands of plots, totaling many petabytes of storage.  Not all of us will grow our farms this much, but Machinaris is fully able to scale alongside your farm if you do.

![](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/scaling_workers.png)

The following are some settings to tune as your farm gets very large, to ensure it's smooth running.  Settings are grouped by mode of worker (full-node, harvester, plotter).

# Full-Nodes:

By default, status is gathered roughly every 2 minutes.  This works well for smaller farms, but very large farms need a slower pace.  Edit the config file at: 
* `~/.machinaris[-FORK]/machinaris/config/api.cfg` to hold `STATUS_EVERY_X_MINUTES = 10`

By default, challenges are shown for the last 15 minutes.  For a large number of harvesters, this can slow the Summary page chart down.  To narrow the time range: 
* `~/.machinaris/machinaris/config/web.cfg` to hold `MAX_CHART_CHALLENGES_MINS = 5`

Restart the full-node container after changing these settings.

# Harvesters

By default, status is gathered and sent to the controller roughly every 2 minutes.  This works well for smaller farms, but very large farms need a slower pace to avoid overloading the controller.  Edit the config file at: 
* `~/.machinaris[-FORK]/machinaris/config/api.cfg` to hold `STATUS_EVERY_X_MINUTES = 10`

The default Chia setting to check for new plots appearing on disks is once every two minutes.  For harvester (and full-node) systems with many drives and many plots, this can mean challenges do not get responded to in a timely fashion.  Machinaris, thru the Forktools utility, increases this refresh rate to once every 30 minutes.  However, on systems which are "fully-plotted", not regularly gaining new plot files, this can be increased even further to once every 5 hours or more.

To change this setting, visit the Settings | Farming page of the Machinaris WebUI, find the `plots_refresh_parameter: interval_seconds:` and increase beyond 1800 seconds.  Note: for some older blockchains such as Chives and Staicoin, this value is held in `plot_loading_frequency_seconds`.  Restart the container after saving this settings change.

# Plotters

A common choice is to make a worker both a harvester and a plotter, in case you might one day wish to plot with it.  However, if you have a large number (10+) of workers who are 100% harvesters and never plot on them, but you chose `mode=harvester,plotter` then each of these workers must continually report into the controller that no plotting jobs are happening.  This is unnecessary database load on the controller.  In this case, I strongly recommend setting the worker mode to just `harvester`.  Only set mode to `harvester,plotter` if you are actually plotting with the worker.