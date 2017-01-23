**Opening the GUI from the command line returns an exception or doesn't work**
* Check that you have a valid installation of the Java Runtime Environement. 
* Check that you are in the directory containing the LandslideInput.jar file.
* Check that you did not make a typo when entering the command.
* Check that the '/lib/' directory is also present and contains the reference .jar files.
* Try renaming your landslide.prop file and letting it run without one. 

**The GUI app appears on task/launch bar but is not visible.**
* Check the prop file for starting coordinates. These lines can simply be removed.

**My panel entry is missing.**
* You could have missed hitting the 'add/update' button when finished.
* By mistake, you could have put it under a different top level dropdown like 'station', or 'instrument' when you were making a new serial or effective entry. Check these. 
* You may be connected to the wrong database. Check that your prop file reads the IP address of the server where the 'landslide' MySQL database is held.

**The parser returns an exception**
* The most likely problem is an error with campbell or instrument configuration fields.
* An Edge may not be properly setup, specifically a RawInputServer.
* You may have an instrument configuration which references a calculation which has not been hardwired.