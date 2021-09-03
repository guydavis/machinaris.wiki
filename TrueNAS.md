*Start a [Discussion](https://github.com/guydavis/machinaris/discussions) or join our [Discord](https://discord.gg/mX4AtMTt87) Server for Machinaris support and to help out other users. Also, check out the [TrueNAS Discord Server](https://discord.gg/Q3St5fPETd) for additional help using TrueNAS SCALE.*


## TrueNAS Scale

[TrueNAS SCALE](https://www.truenas.com/truenas-scale/) is the next iteration of the world's most popular open-source storage software. It's rock solid ZFS filesystem and integrated NAS services make it a good platform for Chia Farming. It is Debian based and includes the official Machinaris container via the official App Catalog. To get started with Machinaris on TrueNAS SCALE, you can begin by using the steps below.

## TrueNAS SCALE Installation

### Storage Configuration

Before deploying the Machinaris application, you will need to provision at least two storage locations. Navigate to the "Storage" section of the UI, and create a dataset for your Machinaris Configuration data, as well as a location where you plan to store your Chia Plots. In this example we created `tank/machinaris/config` and `tank/chia/plots` respectively.

![Storage Configuration](https://raw.githubusercontent.com/guydavis/machinaris-truenas/master/docs/images/scale-storage1.png)

Note, if you wish to plot using your TrueNAS system, add a third volume (ideally fast SSD or RAMDISK) which maps to `/plotting` in the container.

### Deploying Machinaris

After creation of your Configuration and Plots datasets, it is easy to start the deployment process of the Machinaris application. Navigate over to the "Apps" section and locate the Machinaris application in the default catalog.


![Apps Page](https://raw.githubusercontent.com/guydavis/machinaris-truenas/master/docs/images/scale-install1.png)

Click the `Install` button to pop-out the application deployment wizard. Enter the name for your application, I.E.
"machinaris" and click the `Next` button.

![Install Wizard 1](https://raw.githubusercontent.com/guydavis/machinaris-truenas/master/docs/images/scale-install2.png)

On the next page, keep the default Web UI port of 9003 and click `Next` to continue.

![Install Wizard 2](https://raw.githubusercontent.com/guydavis/machinaris-truenas/master/docs/images/scale-install3.png)

Next you can configure your local timezone, select from the drop-down list to locate your preferred time. Click `Next` to continue.

![Install Wizard 3](https://raw.githubusercontent.com/guydavis/machinaris-truenas/master/docs/images/scale-install4.png)


In the Storage section, you will want to click the button to enable a Custom Host Path for the Machinaris configuration and plots volumes. These are what will ensure that your data persists across deployments, in case you need to upgrade or delete and re-install Machinaris at a later point. Use the file-browser to select the datasets that were created in the storage section. In this example we are using `/mnt/tank/machinaris/config` and `/mnt/tank/chia/plots`. After both are selected, click `Next` to continue.

![Install Wizard 4](https://raw.githubusercontent.com/guydavis/machinaris-truenas/master/docs/images/scale-install5.png)

If you want to set any custom environment variables that persist inside your container, you can do so here. The Machinaris [Launch Wizard](https://www.machinaris.app/) can be used to help you decide if you need any additional environment variables set here. Otherwise you can leave this empty and click `Next` to continue.

![Install Wizard 5](https://raw.githubusercontent.com/guydavis/machinaris-truenas/master/docs/images/scale-install6.png)

Lastly, you will be presented with a summary page. Confirm that your options look create, and click `Submit` to start the deployment.

![Install Wizard 6](https://raw.githubusercontent.com/guydavis/machinaris-truenas/master/docs/images/scale-install7.png)


You will be taken back to the applications page, where you should now see the `machinaris` application in the deploying state. This can take several minutes to fully deploy, and when finished will change from "Deploying" to "Active". The 'three-dot' menu on the application can be used to launch a Shell, View Logs or perform other management tasks.

![Deploying 1](https://raw.githubusercontent.com/guydavis/machinaris-truenas/master/docs/images/machinaris-deploying1.png)

With the application now fully deployed, you can click the `Portal` button to bring up the Machinaris WebUI and begin setting up your Chia services. Good luck and Happy Farming/Plotting!

![Deploying 2](https://raw.githubusercontent.com/guydavis/machinaris-truenas/master/docs/images/machinaris-deploying2.png)




