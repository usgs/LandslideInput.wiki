The instrument panel lets users manage the inventory of instruments available to digitizer configurations. Like the campbell configuration, they are epochized to handle cases such as an instrument needing to be recalibrated as it ages or is moved from one location to another. Each entry is also serialized to handle differing constants between similar models. 

Every instrument configuration that can be selected or made using this panel corresponds to an entry in the 'instrument' table of the MySQL database. Each entry in the table is unique in instrument, serial, and effective time. Duplicate entries in the SQL table could result in problems using this panel, but the panel itself prevents the creation of duplicates.

![instrument panel](images/inst_screen.png)

#Instrument Panel Fields

##Instrument
The instrument field is a drop down list of all Instrument entries currently in the MySQL database. Expanding the drop down list and selecting an entry will populate all fields using the the first serial alphabetically and the most recent effective time of that intrument-serial. 

To create a new instrument entry, simply type in its name into the instrument field and hit the tab key. If the same name is already in use, the top entry will be selected and the fields will populate. If the name is new, the fields will be left blank and the error track at the top of the panel will highlight and inform the user that a new entry is being made. 

##Serial
The serial field is also a drop down list. It will populate with all serial numbers found in the MySQL database for the selected instrument. We use the convention that an "*" indicates that an instrument is unserialized.

Creating a new serial number works in the same way as an instrument. Just type in the new serial number and hit the tab key. The remaining fields will clear if it is as new serial and the error track will prompt the user to create a new entry.

##Effective
The effective timestamp represents the date and time in which the instrument configuration becomes valid. If multiple effective times are present for an instrument-serial, it represents an epoch with an ending time at the start of the next effective. If the instrument-serial-effective has the most recent effective time, it is considered valid forever, or until a new effective time is created.

The effective field is also a drop down list. It will populate with all of the effective times of the instrument-serial selected. The list is in descending order with the most recent effective time at the top and the oldest at the bottom.

Creating a new effective epoch works the same as instrument and serial. However, a particular format must be used. All effectives require a full date separated by "-" and it is good practice to enter a time too. The time parsing can handle precisions down to the tenth of a second (entered like 00:00:00.0).

The user should enter effective in this format to at least hour and minute precision:

`YYYY-MM-DD 00:00`

##Channel Code
The channel code is a three letter string that uses [SEED convention](https://github.com/usgs/LandslideInput/wiki/SEED-Channel-Naming). It represents information about sampling rate and sensor type. Currently, it is grayed out in the software and not editable. Later updates should allow the user to construct channel codes through a popup window that asks questions about the instrument. 

##Calculation
The calculation drop down shows entries from the [calculations panel](https://github.com/usgs/LandslideInput/wiki/Calculations-Panel). This selection determines how the following constants (c0-c3) will be used to calibrate and convert raw measurements into engineering units. 

##Scale
The scale is used to convert the calibrated or converted engineering units into an integer. The user must run a test calculation outside of LandslideInput using the same equation and constants entered into the instrument configuration. The result is then used to determine the power of 10 that will capture the desired precision. 

Entering in a power of 10 is not enforced, making it the user's responsibility.

##C0-C3 Coefficients
These values are used in the equation defined by the calculation selection to convert raw measurements to engineering units and to apply calibration when necessary. Reviewing the calculation panel entries will show which coefficients are used and where they appear in the equation. 

#Derived Option
There are cases where one or more raw measurement columns can be combined to create a synthetic data channel. If this is going to be done, additional fields need to be defined. The option to designate an instrument as derived indicates that it is used in a synthetic channel and hosts these extra attributes. By convention, there is a primary column associated with derived columns. The instrument linked to the primary column is where all derived coefficients are drawn from. If the derived option is selected and the fields are populated but the instrument is never linked to the primary column of a derived column during digitizer configuration, the derived values are never used.

##Derived Calculation
This calculation works the same way as a regular instrument, except that the user will want to select a calculation starting with "^" as these indicate a two variable input calculation. 

##Derived Channel Code
This works the same as a normal channel code. However there will likely need to be a special convention to indicate that it is a synthetic channel since the second and third letters of a channel code indicate sensor type and configuration. 

##Derived Scale
The derived scale operates the same as the normal scale. The user must know what the output of the conversion will look like so that they can select an appropriate power of 10 to scale it to an integer. Like the normal scale, inputting a power of 10 is not enforced.

##Derived Coefficients
These work the same as other coefficients. Check the calculation panel to see how they are used in equations. 

#Change To Fields
These let the user change the name, serial, and effective time for an instrument entry. However, the user should exercise caution when changing them because it can affect digitizer configurations as well. 
