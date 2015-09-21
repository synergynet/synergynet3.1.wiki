1. Ensure [java](http://www.java.com/en/) is properly installed on your system (follow [these instructions](https://github.com/synergynet/synergynet2.5/wiki/Setting-up-Java-for-Windows) if you have problems on Windows). 
2. Download the SynergyNet 3.1 archive from [here](https://github.com/synergynet/synergynet3.1/releases/tag/v1.0).
3. Extract all the contents to the same location.
4. Navigate to the folder in the extracted directory which matches your operating system. This folder will contain scripts which will supply the appropriate commands to the SynergyNet jar files. 
5. Before running SynergyNet for the first time you must run the 'Config' script and correctly establish settings for your system.

Before running any SynergyNet 3 applications which use networking you must first ensure [OpenFire](http://www.igniterealtime.org/projects/openfire/) is installed and configured appropriately (see the [Example OpenFire Setup page](https://github.com/synergynet/synergynet3.1/wiki/Example-OpenFire-Setup-for-SynergyNet-3.1)).  The machine name or IP of device hosting OpenFire will need to entered as the Cluster host on the web tab of the config app along with the details for the OpenFire account to be used on the device.  The cluster interface should only be used for when a device is connected to multiple networks and should contain a string defining the range of IPs on the network to be used (e.g. 192.168.0.*).

To utilise SynergyNet3's web interface you must use the Web directory contained in the [SynergyNet 3.1 archive](https://github.com/synergynet/synergynet3.1/releases/tag/v1.0) and deploy it as a web service using [these instructions](http://www.gwtproject.org/doc/latest/DevGuideDeploying.html).  Running the web-interface may be easier using a [development build](https://github.com/synergynet/synergynet3.1/wiki/Developing-with-SynergyNet-3.1).


## Video Support

To allow SynergyNet 3 to play videos you will need to have [VLC](http://www.videolan.org/vlc/index.html) installed.