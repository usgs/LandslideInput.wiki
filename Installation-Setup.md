If you aren’t planning to work on development of LandslideInput, the best way to use the software is to download the most recent zip file from the top level of the distribution folder and follow these instructions for setup. Unzip the compressed directory and place it in any location. Copy the file ‘landslide.prop’ into your user directory. Double check that the landslide.prop file is properly formatted. If it is missing new line blank spaces, you will need to make a new prop file based on THIS GUIDE>. When your LSI folder is in its final resting place and you have a valid landslide.prop file in your user directory, you can test the software. 

Additionally a shortcut can be made to start the configuration GUI. 

For Windows:
Create a shortcut by making a batch file that contains the a permutation of the following two lines:

'cd {DRIVE:\the\full\path\to\LandslideInput\}'
'java -cp LandslideInput.jar gov.usgs.landslides.gui.LandslideConfig'

For Unix/Macs: