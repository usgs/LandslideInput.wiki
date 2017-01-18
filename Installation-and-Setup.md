This is a brief guide to downloading LandslideInput, getting it setup on your machine, doing a basic configuration, and running the parser.

#Downloading
If you aren’t planning to work on development of LandslideInput, the best way to use the software is to download the most recent zip file from the top level of the git repository and follow these instructions for setup. This file is named YYYYMMDD_LSI.zip with the release date in the leading portion. If your organization has modified the code then you should acquire a similar distribution from your developer.

#Setup
Unzip the compressed directory and place it in any location desired on your machine. Copy the file ‘landslide.prop’ into your user directory. Double check that the landslide.prop file is properly formatted. If it is missing new line blank spaces, you will need to make a new prop file (see Landslide Property File).

You will also need a recent version of the Java Runtime Environment. You can check if have Java on your machine by entering 'java -version' into the command line. 

Load the blank SQL Schema included in the zip file.

#Test Software
To run LandslideInput you will first need to navigate to the LSI directory. Then list the contents of the directory to ensure that LandslideInput.jar is present('ls' for Mac/Unix and 'dir' for Windows). This .jar file contains the GUI and parser code while all dependencies are kept in the /lib directory. 

Open the GUI by entering this statement in the command line:
'java -cp LandslideInput.jar gov.usgs.landslides.gui.LandslideConfig'

If an error message is reported in the command line or the window does not appear, see the troubleshooting section of this wiki for help.

If the orange window opens, you can close it and continue on. 

Do not test the parser at this point. It does not work unless there is a valid digitizer configuration. 

##Shortcut
Additionally a shortcut can be made to start the configuration GUI. 

For Windows:
Create a shortcut by making a batch file that contains the a permutation of the following two lines:

'cd {DRIVE:\the\full\path\to\LandslideInput\}'
'java -cp LandslideInput.jar gov.usgs.landslides.gui.LandslideConfig'

For Unix/Macs:
something else

#Configuration
Open the configuration GUI through the terminal or by using the LSI shortcut if you made one. The landing area is a login panel. You will need to login here using valid credentials for the MySQL server where the configuration entries are being stored. After typing in your correct username and password, hitting the tab key will take you to the configuration panels.

All configuration will be done within the landslide tab. It is recommended to configure calculations, instruments, then campbell. This order helps because Instruments rely on calculations and campbells rely on instruments. 