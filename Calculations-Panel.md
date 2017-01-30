The calculation panel lets the user view all options for calibration and conversion equations. These equations come in two flavors. The first are generic calculations, available to all instruments. These utilize the c0-c3 constants defined in the instrument entry. The second type of calculation is a "derived" calculation. These are intended to be used for derived columns where the raw values of one or more column are being combined to create a synthetic data channel. The convention for labeling a calculation as derived is to begin its name with a "^".

Each calculation includes a description that shows which constants are used and how they are arranged. The y represents the returned value and the x represents the raw measurement. For normal equations, the constants c0-c3 will be used. In the case when not all four are used, the values associated with other will not matter during configuration. However it is good practice to make unused constants equal to zero.

The basic user of LSI should not add calculation entries. The actual computation that a calculation references must be hardwired into the software and requires redistribution of the LandslideInput.jar file. If a user creates a new entry, a popup window will remind them that it is not functional until hardwired. 

![calculation panel](images/calc_screen.png)

#Hardwired Calculations

The following is a list of equations currently hardwired into the program. They should all be added during initial setup if not already present. For all calculations, the raw value is used so that scaling to integer occurs after computation. In all cases of a derived calculation, the 'd' constants are extracted from the configuration of the instrument corresponding to the x1 variable.

##Static
`y = x`

This calculation indicates that there is no conversion or calibration associated with an instrument. The parser will read and return the raw value for scaling. 

##Linear
`y = c0 + c1*x`

This is simply a linear conversion. 

##Quadratic
`y = c0 + c1*x + c2*x*x`

This is simply conversion using a second degree polynomial.

##&TemperatureIntegrated
`y = d0 + d1*x1 + d2*x2 * d3*x1*x1 + d4*x1*x2 + d5*x2*x2`

This equation combines the raw measurments to two columns (x1 and x2). It is designed specifically for a VW piezometer that combines frequency and temperature measurements to determine pressure.