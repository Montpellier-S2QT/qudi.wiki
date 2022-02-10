# Functions and signals of the logic

## Functions 

Regarding the module, we can discuss first of the two useful functions which allow you to change and know the hardware parameters. These two functions are `get_gbf_parameters` and `set_gbf_parameters`. Regarding the `set_gbf_parameters`, you have to give a dictionary with the information of the amplitude, the frequency and the number of cycles if you are set in the burst mode. The get_gbf_parameters function create a dictionary with all the current information and send a signal `sigCurrentParameters` with the dictionary to print them in the graphical user interface.

But in this module there is one main function (the AC electric field measurement depending on the amplitude) which use few signals. This function is "connected" to differents functions but I will just show you the three main to understand how the AC electric field measurement works. First you need to use a dictionary with the 8 importants parameters and you can start the function `do_the_ramp`. This function will prepare all the differents tools to measure the electric field for differents value of the amplitude. At the end, the pulsemeasurementlogic is started using the function `_launch_Efield_measure`. After that, a signal is received with the information of the current measurement on the pulsemeasurementlogic. When this time is larger than the measurement time set in the dictionary, the function `_finish_Efield_measure` is activated. The data are put in different arrays and two signals are emitted. First the signal to the GUI to update the draw figure, and the second signal is sent to the function `_verification_next_amplitude`. In this function, the current amplitude is updated with the step amplitude, and if the new amplitude value is smaller than the max amplitude set by the user in the dictionary, the order to start again the  function `_launch_Efield_measure` with the new amplitude value. You can have more details in the figure here.

![](http://image.noelshack.com/fichiers/2022/06/4/1644506254-gbf-note-for-developpers-1.png)

## Signals

`sigCurrentParameters` : used in the function `get_gbf_parameters` and send a signal with a dictionary with all the current parameters set on the hardware.

`sigTimerUpdated` : signal emit by the pulsemeasurementlogic module when the measurement is running. The signal is composed by three parameters but only the first one "elapsed_time" is important because it is the current time of measurement in this module. The signal activate the function\\ `_finish_Efield_measure` which verify if this "elapsed_time" is larger than the measurement time previously set. If this condition is not verify, nothing happens.\\
`sigUpdatedEfield` : used in the function `_finish_Efield_measure` with the data array to update in the graphical user interface.\\
`sigAmplitudeVerification` : used in the `_finish_Efield_measure` without nothing just to activate the verification of the next amplitude value measurement.