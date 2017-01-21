The columnparse field is what defines the instrumentation attached to a station's digitizer for a specific epoch. There must be a row in this field for each column that appears in the LoggerNet output file. The best approach to filling out this field is to be looking at the associated .dat file and have any inventory information for the station on hand. 

Each row contains the following information, separated by commas:
  * column number - and index starting at 1.
  * name - a colloquial name for the column.
  * instrument - the specific instrument thats configuration is associated with this column.
  * serial - the specific serial number of the instrument if applicable. If instrument is unserialized, the convention is to use an "*" to indicate there is no serial number for this instrument. 
  * channel code - five letter channel code using SEED convention and a two character location code if necessary.
  * scale - this is a power of 10 that must be multiple by to get an int. For example if the raw data column is entirely full of measurements with two points of precision (0.99), the scale will be 100 so that 99 is inserted into the Edge. 