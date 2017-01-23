This is a brief guide to downloading LandslideInput (LSI), getting it setup on your machine, doing a basic configuration, and testing the parser.

#Requirements
For configuration users:
* A machine with network connectivity.
* The [Java Runtime Environment](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html). 
* * test
** You can check your current version (or if you have it) by entering `java -version` in the command line.
* Some basic familiarity with using the command line.
* A MySQL username and password for the server where configurations are stored.

For administrative/development users:
* A machine with network connectivity for configuration.
* A server running [USGS's Edge software](https://github.com/usgs/edgecwb/wiki).
* The [Java Runtime Environment](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html). 
* Advanced knowledge of using the command line and secure shell.
* An MySQL username and password with admin permissions for the server where configuration are stored. 
* Access to the 'vdl' account of the server running the Edge node. 


#Downloading
If you aren’t planning to work on development of LandslideInput, the best way to get the software is to acquire the most recent zipped distribution. This file is named like YYYYMMDD_LSI.zip.

#Setup
Unzip the compressed directory and place it in any location on your machine. Then, copy the file ‘landslide.prop’ into your [user directory](https://github.com/usgs/LandslideInput/wiki/FAQ). Double check that the landslide.prop file in your user directory is properly formatted. If it is missing new line characters or blank spaces, you will need to make a new prop file (see [The Property File](https://github.com/usgs/LandslideInput/wiki/The-Property-File)).

If you are installing a new LSI system, you will also need to create the relevant MySQL databases and load the necessary schema. 

#Test Software
To run LSI you will first need to [open the terminal](https://github.com/usgs/LandslideInput/wiki/FAQ) and navigate to your /LSI/ directory. Next, list the contents of the directory to ensure that 'LandslideInput.jar' is present ('ls' for Mac/Unix and 'dir' for Windows). This .jar file contains the GUI and parser code while all dependencies are kept in the /lib/ directory. 

Open the configuration GUI by entering this statement in the terminal:

`java -cp LandslideInput.jar gov.usgs.landslides.gui.LandslideConfig`

If an error message is reported or the window does not appear, check the [troubleshooting guide](https://github.com/usgs/LandslideInput/wiki/Troubleshooting) for help.

If the orange window opens, you can close it and continue with these instructions. 

###Shortcut
Additionally, a shortcut can be made to start the configuration GUI. 

For Windows:
Create a shortcut by [making a batch file](http://www.makeuseof.com/tag/write-simple-batch-bat-file/) that contains something like the following two lines:

`cd DRIVE:\the\full\path\to\YYYYMMDD_LSI\`

`java -cp LandslideInput.jar gov.usgs.landslides.gui.LandslideConfig`

For Unix/Macs:
Create a shell script with the same commands as the Windows instructions. Then copy this file while adding the extension '.command'. This makes the shell script run when the LSI.sh.command file is double clicked. The new .command file can be moved anywhere and renamed. 

#Configuration
Open the configuration GUI through the terminal or by using the LSI shortcut if you made one. The landing area is a login panel. To proceed, you will need valid credentials for the MySQL server where the configuration entries are being stored. After typing in your correct username and password, hitting the tab key will take you to the configuration panels.

After logging in, you will start in the Landslide, Campbell Config tab. This panel lets the user select any digitizer configurations present in the MySQL database. The other tabs operate similarly, letting the user select an entry and view the populated fields.

All parser configuration will be done within the landslide main tab. It is recommended to configure in the order of [calculations](https://github.com/usgs/LandslideInput/wiki/Calculations-Panel), [instruments](https://github.com/usgs/LandslideInput/wiki/Instrument-Panel), and then [campbell config](https://github.com/usgs/LandslideInput/wiki/Campbell-Config)(see links for more info). This makes things easier because instruments rely on calculations and campbells rely on instruments.

#Parser Testing
The parser operates by looking at each entry in campbell config and reading the associated LoggerNet file to find new data. The parser will not work as intended if there are errors in the configuration, so it is important to spend time ensuring that all calculation, instrument, and digitizer configurations have been entered properly. 

To run the parser simply navigate to the .../YYYYMMDD_LSI/ directory and run the following:

`java -jar LandslideInput.jar`

If the configuration is valid, the program will dump parsed data into the directory defined within the landslide.prop file. Otherwise some kind of error message will display (see [troubleshooting](https://github.com/usgs/LandslideInput/wiki/Troubleshooting)). 

Arguments for the parser?
-test
-rebuild
-sname

