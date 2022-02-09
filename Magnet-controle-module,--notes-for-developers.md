# Introduction

The idea is to use the same GUI and logic to control all the vectorial magnets we have. It means that all the specific stuffs have to be done in the hardware. 

_TODO: for now the sc_magnet_logic and coil_magnet_logic are slightly different, it has to be merged at some point._

# Functions and signals of the logic

## Functions 

`_set_field_coil(B, coil)`: Taking a field in mT and the coil, it checks that the field is in range, converts it to current and send the order to the hardware to apply the field. It returns the corrected (if needed) field value in G.

`get_currents(coil)`: Read the current values for both the power supply and the magnet for a given coil and send a signal for the GUI to update. It returns an array with both currents in A.

`get_sweep_status(coil)`: Check if the coil is in standby or is sweeping. It returns a string displaying the coil's status.

`go_to_field(Bx, By, Bz)`: Taking the magnetic field components in each axis, apply the magnetic field in each axis through the __set_field_coil_ function.

## Signals

`sigFieldSet`: emitted at the end of the sweep. Is connected to the _enable_gui_ function in the GUI. \
`sigCurrentsValuesUpdated`: emitted in the _get_currents_ function and sending the actual current in the power supply and coil. Is connected to the _update_currents_display_ function in the GUI. \
`sigNewFieldValues`: emitted at the end of the sweep. It gives the corrected (if needed) field value in mT. Is connected to the _update_field_values_ in the GUI.

# Attocube SC magnet hardware

For the details about Attocube's APS100, see the documentation. 

The only functions that may be changed are:
`sweep_coil(Amps, coil)`: to test