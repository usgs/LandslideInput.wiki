The instrument panel lets users manage the inventory of instruments available to digitizer configurations. Like the campbell configuration, they are epochized to handle cases such as an instrument needing to be recalibrated as it ages or is moved from one location to another. Each entry is also serialized to handle differing constants between similar models. 

Every instrument configuration that can be selected or made using this panel corresponds to an entry in the 'instrument' table of the MySQL database. Each entry in the table is unique in instrument, serial, and effective time. Duplicate entries in the SQL table could result in problems using this panel, but the panel itself prevents the creation of duplicates.

#Instrument Panel Fields

##Instrument
The instrument field is a drop down list of all Instrument entries currently in the MySQL database. Expanding the drop down list and selecting an entry will populate all fields using the the first serial alphabetically and the most recent effective time of that intrument-serial. 

To create a new instrument entry, simply type in its name into the instrument field and hit the tab key. If the same name is already in use, the top entry will be selected and the fields will populate. If the name is new, the fields will be left blank and the error track at the top of the panel will highlight and inform the user that a new entry is being made. 

#Serial
The serial field is also a drop down list. It will populate with all serial numbers found in the MySQL database for the selected instrument. We use the convention that an "*" indicates that an instrument is unserialized.

Creating a new serial number works in the same way as an instrument. Just type in the new serial number and hit the tab key. The remaining fields will clear if it is as new serial and the error track will prompt the user to create a new entry.

#Effective
The effective timestamp represents the date and time in which the instrument configuration becomes valid. If multiple effective times are present for an instrument-serial, it represents an epoch with an ending time at the start of the next effective. If the instrument-serial-effective has the most recent effective time, it is considered valid forever, or until a new effective time is created.

The effective field is also a drop down list. It will populate with all of the effective times of the instrument-serial selected. The list is in descending order with the most recent effective time at the top and the oldest at the bottom.

Creating a new effective epoch works the same as instrument and serial. However, a particular format must be used. All effectives require a full date separated by "-" and it is good practice to enter a time too. The time parsing can handle precisions down to the tenth of a second (entered like 00:00:00.0).

The user should enter effective in this format to at least hour and minute precision:

`YYYY-MM-DD 00:00`

#Channel Code
The channel code is a three letter string that uses [SEED convention](https://github.com/usgs/LandslideInput/wiki/SEED-Channel-Naming). It represents information about sampling rate and sensor type. Currently, it is grayed out in the software and not editable. Later updates should allow the user to construct channel codes through a popup window that asks questions about the instrument. 

#Calculation
The calculation drop down shows entries from the [calculations panel](https://github.com/usgs/LandslideInput/wiki/Calculations-Panel). This selection determines how the following constants (c0-c3) will be used to calibrate and convert raw measurements into engineering units. 

#Scale
The scale is used to convert the calibrated or converted engineering units into an integer. The user must run a test calculation outside of LandslideInput using the same equation and constants entered into the instrument configuration. The result is then used to determine the power of 10 that will capture the desired precision. 

Entering in a power of 10 is not enforced, making it the user's responsibility.

#C0-C3 Coefficients

#Derived Option

#Derived Parameters

##Derived Calculation
mention the ^ convention

##Derived Channel Code

##Derived Scale

##Derived Coefficients

#Change To Fields
