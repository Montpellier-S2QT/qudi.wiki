This module is used to mostly control the GBF and can also measure the AC electric field evolution depends on the apply voltage\
[Notes for the developers](https://github.com/Montpellier-S2QT/qudi/wiki/GBF-control-module,--notes-for-developers)


# Graphical interface

![](http://image.noelshack.com/fichiers/2022/06/3/1644417818-gbf-user-guide-1.png)

Using the GBF GUI, we can precisely control the different parameters on the GBF and also calibrate the evolution of the probing AC electric field depending on the apply voltage. 

The GUI is separated in two blocks, the blue one and the purple one. The blue one is related to the control of the GBF parameters on the hardware and the purple one is related to the AC electric field measurement.

## GBF control area (Blue rectangle)

In the blue rectangle (1), we can easily understand the different GUI boxes but let me explain you everything because it is my current job!\
Box 1: Amplitude in Volt (V) to set in the hardware.\
Box 2: Frequency in Hertz (Hz) to set in the hardware.\
Box 3: Waveform to set in the hardware.\
Box 4: Mode to set in the hardware.\
Box 5: Trigger source to set in the hardware.\
Box 6: Toggle output to set in the hardware (it can be "ON" or "OFF").\
Box 7: Number of cycles to set in the hardware (used in the burst mode).\
Box 8: Channel to set in the hardware (there are two channels in the hardware be careful).\

When all your parameters are set, you have to press on the **"GO"** button (sorry I forgot one arrow and one number). This button will send the orders to change the amplitude, the frequency and the number of cycles (if you are in burst mode) on the hardware. If you do not press on this button, the hardware will keep its current value. Regarding the box 3 (Waveform), box 4 (Mode), box 5 (Trigger source), box 6 (Output) and box 8 (channel), the modification is instant.

Finally, the box 9 (get status) asks to the hardware its current parameters and you can show them in the box 10.

## AC electric field voltage ramp measurement area (Purple rectangle)

In this purple rectangle (2), you can set the different parameters to perform a spin echo E field measurement using the pulsemeasurement logic. In order to do that you need to set 8 parameters showed in the dashed rectangle 11. When everything is set, you can press on the box 12 "Ramp let's go !" and the ramp measurement will start.

The idea of this measure is :\
-Prepare the spin echo E field sequence using the "Pi pulse" duration and the "Evolution time" in the pulsemeasurement logic.\
-Prepare the CW "MW Power" and "MW frequency" of the microwave in the ODMR logic.\
-Determine and set on the gbf hardware the frequency (which depends on the "Pi pulse" duration and the "Evolution time").\
-Perform the spin echo E field measurement for all the value of the amplitude defined by "Max amplitude", "Min amplitude" and "Step amplitude" during the "Measurement time".

You can obviously stop the measurement in the middle with the box 13 "STOP" but careful you have to be patient and wait the end of the current point. 

The Electric field signal depends on the amplitude is showed in the box 14 and you can try to fit the signal with the box 16. The box 15 is here to show you the fitted value.

# Scripting this module

Using a Jupyter Notebook or the IPython console, one can avoid the graphical interface. 
The only useful functions here are _set_gbf_parameters(params_dict)_ and _do_the_ramp(params_dict)_. 

In the first function ( _set_gbf_parameters(params_dict)_) you need to have a dictionnary with the information of the 'amplitude' (V), 'frequency' (Hz) and ('number of cycles'). Number of cycles is needed if you are in burst mode. 

In the second one (_do_the_ramp(params_dict)_), you need to have a dictionnary with the information of the Pi pulse (s), Evolution time (s), cw MW power (dBm), cw MW frequency (Hz), Max amplitude (V), Min amplitude (V), Step amplitude (V) and Measurement time (s).

# Dummy config files

```
# -*- coding: utf-8 -*-

"""

Hardware file to control a keysight GBF 33522B device.

This file is adapted from the pi3diamond project distributed under GPL V3 licence.
Created by Helmut Fedder <helmut@fedder.net>. Adapted by someone else.

---

Qudi is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

Qudi is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with Qudi. If not, see <http://www.gnu.org/licenses/>.

Copyright (c) the Qudi Developers. See the COPYRIGHT.txt file at the
top-level directory of this distribution and at <https://github.com/Ulm-IQO/qudi/>
"""

import time
import visa

from core.module import Base
from core.configoption import ConfigOption
from interface.gbf_interface import GBFInterface, Waveform, Mode, Triggersource


class KeysightGBFDummy(Base, GBFInterface):
    
 
    _model = None
    _inst = None

    _amplitude_max_1 = ConfigOption('amplitude_max_1', 10)
    _frequency_max_1 = ConfigOption('frequency_max_1', 30e6)
    _amplitude_max_2 = ConfigOption('amplitude_max_2', 10)
    _frequency_max_2 = ConfigOption('frequency_max_2', 30e6)
    
    def on_activate(self):
        """ Start the module. """
             
        self.channel = '1'
        self.mode = 'Mode.burst'
        return 
        
    def on_deactivate(self):
        """ Cleanup performed during deactivation of the module. """
        
        return

        ########################################################################
        ########################################################################
        ########################################################################
        ########################################################################
        
        
        #   Definition of the general intrinsic functions to control the GBF 
                        
                                    
        ########################################################################
        ########################################################################
        ########################################################################
        ########################################################################

        ########################################################################
        #                        Intrinsic set functions                       #
        ########################################################################
        
    def _set_deactivatemode(self, mode, channel=None):
        """ Sets and deactivate the chosen mode.
        
        @param (Mode_type) mode: The mode to set on the hardware
        @param (int or str) channel: (Optional) The number of the channel
        """

        if channel is not None:
            self.set_channel(channel)
            
        if isinstance(mode, Mode):
            mode = self._get_mode_index(mode)
        return
    
    def _set_on(self, channel=None):
        """ Turns on the output from the chosen channel.
        @param (int or str) channel: (Optional) The number of the channel
        """
        
        if channel is not None:
            self.set_channel(channel)
        print('I am ON')

    def _set_all_on(self):
        """ Turns on the output of all channels. """
        
        self._set_on(1)
        self._set_on(2)  
        
    def _set_off(self, channel=None):
        """ Turns off the output from the chosen channel.
        @param (int or str) channel: (Optional) The number of the channel
        """
        
        if channel is not None:
            self.set_channel(channel)
        print('I am OFF')

    def _set_all_off(self):
        """ Turns off the output of all channels. """
        
        self._set_off(1)
        self._set_off(2)  
    
    def _beep(self):
        """ Gives an acoustical signal from the device. """
        
        return

    def _error_list(self):
        """ Get all errors from the error register. """
        
        return 
    
    def _reset(self):
        """ Reset the whole system. """
        
        return

        ########################################################################
        #         Intrinsic functions to set get and control the limits        #
        ########################################################################
        
    def _set_over_amplitude(self, maxi, channel=None):
        """ Sets the over amplitude protection for a selected channel.
        
        @param (int or str) channel: (Optional) The number of the channel
        """
        
        if channel is not None:
            self.set_channel(channel)
        return

    def _set_control_value(self, value, ctrparam, channel=None):
        """ Sets the control values.

            @param (float) value: control value
            @param (str) ctrparam: control parameter ('VOLTage' or 'FREQuency')
            @param (int or str) channel: channel to control
        """
        
        if channel is not None:
            self.set_channel(channel)
        if ctrparam == 'VOLTage':
            mini, maxi = self._get_control_limit(ctrparam, self.channel)
            if mini <= value <= maxi:
                self.log.error('GOOD JOB GUY')
            else:
                self.log.error('Control value {} out of range'.format(value))
        
        elif ctrparam == 'FREQuency':
            mini, maxi = self._get_control_limit(ctrparam, channel)
            if mini <= value <= maxi:
                self._inst.write("SOURce{}:{} {}".format(self.channel, ctrparam, value))
            else:
                self.log.error('GOOD JOB GUY')
        else:
             self.log.error('The asked controlled paramater is not taken into account')

    def _get_control_limit(self, ctrparam, channel=None):
        """ Get minimum and maximum of the amplitude/frequency control value.

            @param (str) ctrparam: control parameter ('VOLTage' or 'FREQuency')
            @return tuple(float, float): minimum and maximum of control value
        """
        
        if channel is not None:
            self.set_channel(channel)
        channel = self.channel
        maxi = 0
        if ctrparam == 'VOLTage':
            maxi = self._amplitude_max_1 if channel == '1' else maxi
            maxi = self._amplitude_max_2 if channel == '2' else maxi
        elif ctrparam == 'FREQuency':
            maxi = self._frequency_max_1 if channel == '1' else maxi
            maxi = self._frequency_max_2 if channel == '2' else maxi
        else:
            self.log.error('What are you talking about with {}, there is no limit here !'.format(ctrparam))
        return 0, maxi

        ########################################################################
        #   Intrinsic functions to convert the class_type to control the GBF   #
        ########################################################################
        
    def _get_waveform_index(self, waveform_type):
        """ Returns the waveform index as defined by the Keysight GBF. """
        
        conversion_dict = {Waveform.sine:'SINusoid', Waveform.square:'SQUare', Waveform.triangle:'TRIangle',
                           Waveform.ramp:'RAMP', Waveform.pulse:'PULSe', Waveform.noise:'NOISe', Waveform.arb:'ARB',
                           Waveform.dc:'DC'}
        return conversion_dict[waveform_type]
    
    def _get_waveform_index_reverse(self, waveform):
        """ Returns the waveform type corresponding to the waveform index as definied by the Keysight GBF. """
        
        conversion_dict = {'SINusoid': Waveform.sine, 'SQUare': Waveform.square, 'TRIangle': Waveform.triangle,
                           'RAMP':Waveform.ramp, 'PULSe': Waveform.pulse, 'NOISe':  Waveform.noise, 'ARB': Waveform.arb,
                           'DC': Waveform.dc}
        return conversion_dict[waveform]

    def _get_mode_index(self, mode_type):
        """ Returns the mode index as defined by the Keysight GBF. """
        
        conversion_dict = {Mode.burst:'BURSt', Mode.sweep:'SWEep', Mode.summ:'SUM',
                           Mode.pwm:'PWM', Mode.fskey:'FSKey', Mode.pm:'PM', Mode.bpsk:'BPSK',
                           Mode.fm:'FM', Mode.am:'AM'}
        return conversion_dict[mode_type]
    
    def _get_mode_index_reverse(self, mode):
       """ Returns the mode type corresponding to the mode index as definied by the Keysight GBF. """
        
       conversion_dict = {'BURSt': Mode.burst, 'SWEep': Mode.sweep, 'SUM': Mode.summ, 
                           'PWM': Mode.pwm, 'FSKey': Mode.fskey, 'PM': Mode.pm, 'BPSK': Mode.bpsk,
                           'FM': Mode.fm, 'AM': Mode.am}
       return conversion_dict[mode]

    def _get_triggersource_index(self, triggersource_type):
        """ Returns the trigger source index as defined by the Keysight GBF. """
        
        conversion_dict = {Triggersource.external:'EXTernal', Triggersource.immediate:'IMMediate',
                           Triggersource.timer:'TIMer', Triggersource.bus:'BUS'}
        return conversion_dict[triggersource_type]        

    def _get_triggersource_index_reverse(self, triggersource):
        """ Returns the trigger source index as defined by the Keysight GBF. """
        
        conversion_dict = {'EXTernal': Triggersource.external, 'IMMediate': Triggersource.immediate,
                          'TIMer': Triggersource.timer, 'BUS': Triggersource.bus}
        return conversion_dict[triggersource]    
    
#INTERFACE

        ########################################################################
        ########################################################################
        ########################################################################
        ########################################################################
        
        
        #   Definition of the functions to control the GBF (Interface functions)
                        
                                    
        ########################################################################
        ########################################################################
        ########################################################################
        ########################################################################

    def toggle_output(self, output, channel=None):
        """ Turn on or off the output of the channel.
        
        @param (str) value: ON or OFF
        @param (int) channel: (Optional) The channel number
        """
        
        if channel is not None:
            self.set_channel(channel)
        if output == 'ON':
             self._set_on(channel=None)
        elif output == 'OFF':
             self._set_off(channel=None)
        else:
            self.log.error('Weird value of the output I let the output {} OFF'.format(self.channel))

    def get_output(self, channel = None):
        """ Get the current status of the output (ON or OFF)

        @param (int or str) channel: (Optional) The number of the channel

        @return (str): The current status of the output
        """
        
        if channel is not None:
            self.set_channel(channel)
     
        output = 1
        return output
        ########################################################################
        #                             Set functions                            #
        ########################################################################

    def set_channel(self, channel):
        """Sets the output channel 1 or 2.
                
        @param (int or str) channel: The channel number
        
        @return (int): output self.channel 
        CAREFUL HERE WE RETURN THE self.channel VALUE FROM THE LAST SET so it 
        can be wrong if you changed it on the hardware manually !!
        """
        
        if channel==1 or channel=='1':
            self.channel='1'
        elif channel==2 or channel=='2':
            self.channel='2'
        else:
            self.log.error('Wrong channel number node head. Chose 1 or 2.')

    def set_amplitude(self, value, channel=None):
        """ Sets the amplitude to the desired value.
        
        @param (float) value: The amplitude value to set
        @param (int or str) channel: (Optional) The channel number
        """
        
        if channel is not None:
            self.set_channel(channel)
        mini, maxi = self._get_control_limit(ctrparam = 'VOLTage', channel=self.channel)
        if mini <= value <= maxi:
             print(value)
        else:
            self.log.error('Amplitude value {} out of range'.format(value))

    def set_frequency(self, value, channel=None):
        """ Sets the frequency to the desired value.
        
        @param (float) value: The frequency value to set
        @param (int or str) channel: (Optional) The channel number
        """
        
        if channel is not None:
            self.set_channel(channel)
        mini, maxi = self._get_control_limit(ctrparam = 'FREQuency', channel=self.channel)
        if mini <= value <= maxi:
            print(value)
        else:
            self.log.error('Frequency value {} out of range'.format(value))

    def set_numberofcycles(self, value, channel=None):
        """ Sets the number of cycles to the desired value in burst mode.
        
        @param (int) numberofcycles: The number of cycles value to set in burst mode
        @param (int or str) channel: (Optional) The channel number
        """
        
        if channel is not None:
            self.set_channel(channel)
        
        print(value)
            
    def set_waveform(self, Waveform_type = None, channel = None):
        """ Sets the waveform function on the hardware.
                
        @param (waveform_type) Waveforme_type: The waveform function to set 
        (can be Waveform.sine, Waveform.square, Waveform.triangle, Waveform.ramp, 
        Waveform.pulse, Waveform.noise, Waveform.arb or Waveform.dc)
        if Waveform_type is None --> Waveform_type = Waveform.sine
        @param (int or str) channel: (Optional) The channel number
        """
        
        if channel is not None:
            self.set_channel(channel)
            
        if Waveform_type is None:
            print(Waveform_type)
        
        elif isinstance(Waveform_type, Waveform):
            waveform = self._get_waveform_index(Waveform_type)
            print(waveform)
            
        else:
            self.log.error('The function {} is not available'.format(waveform))


    def set_mode(self, Mode_type, channel=None, numberofcycles = 1):
        """ Sets and activate the chosen mode on the hardware.
        
        @param (mode_type) mode: The mode to set (can be Mode.burst, Mode.sweep,
        Mode.summ, Mode.pwm, Mode.fskey, Mode.pm, Mode.bpsk, Mode.fm or Mode.am)
        @param (int or str) channel: (Optional) The channel number
        @param (int) numberofcycles: The number of cycles value to set in burst mode
        """
        
        if channel is not None:
            self.set_channel(channel)
        
        elif isinstance(Mode_type, Mode):
            mode = self._get_mode_index(Mode_type)
            print(mode)
            
            if mode=='BURSt':
                self.set_numberofcycles(numberofcycles, channel=self.channel)
                print(numberofcycles)
            self.mode = Mode_type
        else:
            self.log.error('The chosen mode {} out of list :('.format(Mode_type))

    def set_trigger(self, Triggersource_type=None, channel=None):
        """ Sets the trigger source on the hardware.
        
        @param (Triggersource_type) Triggersource_type: The trigger source to set 
        (can be Triggersource.immediate, Triggersource.external, Triggersource.timer
        or Triggersource.bus)
        if Triggersource_type = None --> Triggersource_type = Triggersource.external
        @param (int or str) channel: (Optional) The channel number
        """
        
        if channel is not None:
            self.set_channel(channel)  
        if Triggersource_type is None:
            print('external')
        
        elif isinstance(Triggersource_type, Triggersource):
            triggersource = self._get_triggersource_index(Triggersource_type)
            print(triggersource)
        else:
            self.log.error('The chosen trigger source {} out of list :('.format(Triggersource_type))
            
        ########################################################################
        #                             Get functions                            #
        ########################################################################

    def get_channel(self):
        """Get the current output channel.
        
        @return (int): output self.channel 
        CAREFUL HERE WE RETURN THE self.channel VALUE FROM THE LAST SET so it 
        can be wrong if you changed it on the hardware manually !!
        """
        return self.channel
    
    def get_amplitude(self, channel=None):
        """ Get the current value of the amplitude.

        @param (int or str) channel: (Optional) The number of the channel

        @return (float): The current control amplitude
        """
        
        if channel is not None:
            self.set_channel(channel)
        amplitude = 1
        return amplitude 

    def get_frequency(self, channel=None):
        """ Get the current value of the frequency.
        
        @param (int or str) channel: (Optional) The number of the channel

        @return (float): The current control frequency
        """
        
        if channel is not None:
            self.set_channel(channel)
        frequency = 1000
        return frequency
    
    def get_numberofcycles(self, channel=None):
        """ Get the current value of the number of cycles in burst mode.
        @param (int or str) channel: (Optional) The number of the channel

        @return (int): The current control number of cylces in burst mode
        """
        
        if channel is not None:
            self.set_channel(channel)
        numberofcycles = 1
        return numberofcycles
    
    def get_waveform(self, channel=None):
        """ Get the current waveform function of the hardware.

        @param (int or str) channel: (Optional) The number of the channel

        @return (Waveform_type): The current waveform function 
        (can be Waveform.sine, Waveform.square, Waveform.triangle, Waveform.ramp, 
        Waveform.pulse, Waveform.noise, Waveform.arb or Waveform.dc)
        """
        
        if channel is not None:
            self.set_channel(channel)
        waveform = 'SINusoid'
        Waveform_type = self._get_waveform_index_reverse(waveform)
        return Waveform_type

    def get_mode(self, channel = None):
        """ Get the current activated mode of the hardware.
        
        @param (int or str) channel: (Optional) The number of the channel

        @return (Mode_type): The current activated mode 
        (can be Mode.burst, Mode.sweep, Mode.summ, Mode.pwm, Mode.fskey, Mode.pm, 
         Mode.bpsk, Mode.fm, Mode.am)
        CAREFUL HERE WE RETURN THE self.output VALUE FROM THE LAST SET so it 
        can be wrong if you changed it on the hardware manually !!
        """
        
        if channel is not None:
            self.set_channel(channel)
        return self.mode
        
    def get_trigger(self, channel=None):
        """ Get the current trigger source of the hardware.
        
        @param (int or str) channel: (Optional) The number of the channel

        @return (Triggersource_type): The current trigger source
        (can be Triggersource.immediate, Triggersource.external, Triggersource.timer
        or Triggersource.bus)
        """
        
        if channel is not None:
            self.set_channel(channel)
        triggersource = 'EXTernal'
        Triggersource_type = self._get_triggersource_index_reverse(triggersource)
        return Triggersource_type

```