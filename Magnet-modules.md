[Notes for developpers](http://pranked.com)

This module can operate a3 axis magnet. 

# Graphical interface

![](http://image.noelshack.com/fichiers/2022/06/2/1644334883-magnet-gui.png)

Using the Vector Magnet GUI, one can a magnet field along a well-defined direction. 

## Simple control

User enters the amplitude and the spherical coordinates of the desired magnetic field. It converts to Cartesian coordinates by clicking the "Convert to x, y, z" button. The "Go to field" button applies the field. 

## Advanced features

### Offset field

This feature allows the user to apply an additional offset field, either by entering spherical or Cartesians coordinates. Initially used to compensate the Earth's magnetic field. 

### B_perp tool

This feature allows the user to apply an additional perpendicular field. User has to fill the NV's orientation first. Then, he has to indicate the direction in the perpendicular plane and finally the magnitude of the perpendicular magnetic field.

## Status

Displays the current from each axis' power supply and coil. It also indicate the sweeping status of power supplies, either standby or sweeping.

# Scripting this module

Using Jupyter Notebook, one can avoid the graphical interface. 

The only usefull functions here is _go_to_field(Bx, By, Bz)_. Bx, By and Bz has to be given in mT and it will apply the given magnetic field.