This is a brief guide to downloading LandslideInput (LSI), getting it setup on your machine, doing a basic configuration, and testing the parser.

#Downloading
If you aren’t planning to work on development of LandslideInput, the best way to get the software is to acquire the most recent zipped distribution. This file is named like YYYYMMDD_LSI.zip.

#Setup
Unzip the compressed directory and place it in any location on your machine. Then, copy the file ‘landslide.prop’ into your [user directory](https://github.com/usgs/LandslideInput/wiki/FAQ). Double check that the landslide.prop file in your user directory is properly formatted. If it is missing new line characters or blank spaces, you will need to make a new prop file (see [The Property File](https://github.com/usgs/LandslideInput/wiki/The-Property-File)).

You will also need a recent version of the Java Runtime Environment (1.8 or later is recommended). You can check if have Java on your machine by entering 'java -version' into the command line. If not, it is [freely distributed](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html) by Oracle.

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

`cd {DRIVE:\the\full\path\to\YYYYMMDD_LSI\}`

`java -cp LandslideInput.jar gov.usgs.landslides.gui.LandslideConfig`

For Unix/Macs:
Create a shell script with the same commands as the Windows instructions. Then copy this file while adding the extension '.command'. This makes the shell script run when the LSI.sh.command file is double clicked. The new .command file can be moved anywhere and renamed. 

#Configuration
Open the configuration GUI through the terminal or by using the LSI shortcut if you made one. The landing area is a login panel. You will need to login here using valid credentials for the MySQL server where the configuration entries are being stored. After typing in your correct username and password, hitting the tab key will take you to the configuration panels.

All configuration will be done within the landslide tab. It is recommended to configure calculations, instruments, then campbell. This order helps because Instruments rely on calculations and campbells rely on instruments. 