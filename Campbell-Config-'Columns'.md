The columnparse field is what defines the instrumentation attached to a station's digitizer for a specific epoch. There must be a row in this field for each column that appears in the LoggerNet output file. The best approach to filling out this field is to be looking at the associated .dat file and have any inventory information for the station on hand. 


#Data Columns
Each row contains the following information, separated by commas:
  * column number - An index starting at 1. Must be incremented. 
  * name - A colloquial name for the column.
  * instrument - The specific instrument thats configuration is associated with this column.
  * serial - The specific serial number of the instrument if applicable. If instrument is unserialized, the convention is to use an "*" to indicate there is no serial number for this instrument. 
  * channel code - Three letter channel code using SEED convention and a two character location code if necessary.
  * scale - This is a power of 10 that must be multiple by to get an int. For example if the raw data column is entirely full of measurements with two points of precision (0.99), the scale will be 100 so that 99 is inserted into the Edge. 
  * notes - This will be stored for viewing in the campbell config column field, but will not appear anywhere else and does not impact parsing. 

#Synthetic/Derived Columns
Two columns can be combined to create a synthetic data channel. A "derived" column entry must appear after the two columns it is combining have been defined. Its definition uses a similar format described below.

Each row contains the following information, separated by commas:
  * column number
  * name - A colloquial name for the column. Must start with "+" to indicate that it is derived.
  * column 1 - The primary column already defined that points to an instrument with derived parameters defined. 
  * column 2 - The secondary column already defined.
  * channel code - A derived channel code may require special naming convention.
  * scale - Depreciated, but still needs to be present.
  * notes 