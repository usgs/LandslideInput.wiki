This pages defines the fields in the Campbell Config panel of the LandslideConfig GUI

#Station
This is a colloquial station name. It must be unique among the entrys listed. Selecting a station from the dropdown will populate the effective dropdown with all the effective times for that station. Typing in a station name will search through the list for one of the same name. If one does not exist, creation of a new entry will be initiated. 

#Effective
Epoch start date. The Earliest effective time must be equal to or before the timestamp at the beginning of the data. This is also used to generate epochs for metadata.

#Filename
The name of the LoggerNet .dat file containing measurements for this station-epoch.

#Path
The path to the file described above. This is separate because normal operation will likely keep most live Loggernet files in the same directory and separation reduces the chance of problems arising from typos.

#Columns
Columns are a complicated topic and are described in detail on a separate page.

#Convert After
This is the actual starting time that will be used by the parser. Data from before this timestamp will not be read by the parser. This allows the user to introduce data gaps if there is a serious problem with the raw measurements that prevents parsing. It also allows the user to only parse a specific section of the data. The value can also be set to sometime in the future if the configuration is a work in progress or there is a new calculation that needs to be implemented before the parser operates on this configuration. 

#NNSSSSS
Network and station designation as per SEED nomenclature. These are the first two components of the NSCL name for a channel. Since every channel is defined in the columns section, the NNSSSSS name needs to be unique among all landslide, geomanetic, and seismic network and station designations. Likely, landslides will acquire its own network and this will change to only require user input of station designation. The software currently DOES NOT check that the NNSSSSS is unique among what it can access, so the burden of responsibility rests on the user.

#Frequency / Period
The rate at which measurements are recorded in the LoggerNet file. By convention a positive value indicates frequency in Hz and a negative value indicates period in seconds. For example, a value of -900 in this field means that the associated .dat file stores 15 minute data.

#Raw Input IP 
This is the IP for the machine where the Edge is set up. In most cases this will be the machine the software is running on and will read '127.0.0.1'.

#Raw Input Port
This is the port for where the Edge RawInputServer is listening for new connections. In most cases this will be 7981, which is the deafult value for a RawInputServer.

#Last Converted
This is the timestamp associated with the last row of data to be converted using this configuration. If the configuration currently beign viewed is not the most recent effective time and there are no data gaps, this should read a timestamp just before the next effective time. This value is reset with certain parser options which allows old data to be replaced in the edge if a configuration error was corrected. 

#Change Station/Effective To
These field allow a user to modify the station name or effective time of the current entry. These can have far reaching effects on the data parsing, so it is only recommended that this is done for new entries where a typo was made and discovered quickly. 