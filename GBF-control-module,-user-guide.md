This module is used to control a simple function generator (GBF) and in particular to apply AC electric fields synchronized with spin echo measurements. \
[Notes for the developers](https://github.com/Montpellier-S2QT/qudi/wiki/GBF-control-module,--notes-for-developers)

# Graphical interface

![](http://image.noelshack.com/fichiers/2022/06/3/1644417818-gbf-user-guide-1.png)

Using the GBF GUI, we can control the different parameters on the GBF and also apply AC electric fields for spin echo measurement calibration. 

The GUI is separated in two blocks, in blue and in purple in the screenshot above. The blue one is related to the control of the function generator parameters on the hardware and the purple one is related to the AC electric field measurement.

## Function generator control area (Blue rectangle)

In the blue rectangle (1), we can easily understand the different GUI boxes but let me explain you everything because it is my current job!
* Box 1: Amplitude in Volt (V) to set in the hardware.
* Box 2: Frequency in Hertz (Hz) to set in the hardware.
* Box 3: Waveform to set in the hardware.
* Box 4: Mode to set in the hardware.
* Box 5: Trigger source to set in the hardware.
* Box 6: Toggle output to set in the hardware (it can be "ON" or "OFF").
* Box 7: Number of cycles to set in the hardware (used in the burst mode).
* Box 8: Channel to set in the hardware (there are two channels in the hardware be careful).

When all your parameters are set, you have to press on the **"GO"** button (sorry I forgot one arrow and one number). This button will send the orders to change the amplitude, the frequency and the number of cycles (if you are in burst mode) on the hardware. If you do not press this button, the hardware will keep its current value. Regarding the box 3 (Waveform), box 4 (Mode), box 5 (Trigger source), box 6 (Output) and box 8 (channel), the modification is done directly.

Finally, the box 9 (get status) asks to the hardware its current parameters and you can show them in the box 10.

## Calibration of spin echo AC electric field measurements (Purple rectangle)

In this purple rectangle (2), you can set the different parameters to perform a spin echo E field measurement using the pulsemeasurement logic. In order to do that you need to set 8 parameters showed in the dashed rectangle 11. When everything is set, you can press the box 12 "Ramp let's go !" and the ramp measurement will start.

The idea of this measure is :
* Prepare the spin echo E field sequence using the "Pi pulse" duration and the "Evolution time" in the pulsemeasurement logic. Remark: you need the spin echo predefined sequence to be loaded in the pulsed measurement module!
* Prepare the CW "MW Power" and "MW frequency" of the microwave in the ODMR logic.
* Determine and set on the function generator hardware the frequency (which depends on the "Pi pulse" duration and the "Evolution time").
* Perform the spin echo E field measurement for all the values of the amplitude defined by "Max amplitude", "Min amplitude" and "Step amplitude" during the "Measurement time".

You can stop the measurement in the middle with the box 13 "STOP" but careful you have to be patient and wait for the end of the current point. 

The phase signal variation with the applied E field amplitude is showed in the box 14 and you can fit the signal with the box 16. The box 15 is here to show you the fitted value.

# Scripting this module

Using a Jupyter Notebook or the IPython console, one can avoid the graphical interface. 
The only useful functions here are `set_gbf_parameters(params_dict)` and `do_the_ramp(params_dict)`. 

In the function `set_gbf_parameters(params_dict)`, you need to have a dictionnary with the information of the 'amplitude' (V), 'frequency' (Hz) and ('number of cycles'). Number of cycles is needed if you are in burst mode. 

In the function `do_the_ramp(params_dict)`, you need to have a dictionnary with the information of the Pi pulse (s), Evolution time (s), cw MW power (dBm), cw MW frequency (Hz), Max amplitude (V), Min amplitude (V), Step amplitude (V) and Measurement time (s).

# Config files

```
hardware:
    mydummygbf:
        module.Class: 'gbf_dummy.KeysightGBFDummy'
        address: 'dummy'
        gpib_timeout: 20
        amplitude_max_1: 10
        amplitude_max_2: 10
        frequency_max_1: 10e6
        frequency_max_2: 10e6
logic:
    gbflogic:
        module.Class: 'gbf_logic.GBFlogic'
        connect:
            pulsedmeasurementlogic: 'pulsedmeasurementlogic'
            pulsedmasterlogic: 'pulsedmasterlogic'
            savelogic: 'savelogic'
            odmrlogic: 'odmrlogic'
            powersupply: 'mydummygbf'
gui:
    tray:
        module.Class: 'trayicon.TrayIcon'

    man:
        module.Class: 'manager.managergui.ManagerGui'

    gbf_gui:
        module.Class: 'gbf_controlgui.GBFcontrolGui'
        connect:
            gbflogic: 'gbflogic'

```