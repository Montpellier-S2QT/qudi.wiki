# Spectrometer Documentation

> A. Rousseau, 2022/03/15

## Introduction to the spectrometer toolchain

The spectrometer **qudi** toolchain is designed to control 
advanced scientific spectrometer. The toolchains consist of :

- A **grating spectrometer** interface module
- A **science camera** interface module
- A **spectrumlogic** logic module
- A **spectrometer** GUI module

Each module has been designed to be as general as possible and should be
applied on a broad range of setup. We currently using this toolchain
in our lab on different setup using spectrometer and camera from **Andor**.
We also developed **dummy** hardware modules to test our toolchain.
The hardware modules based on the interfaces can be found in the hardware 
directory :

- Dummy camera : 'dummies/science_camera_dummy'
- Dummy spectrometer : 'dummies/grating_spectrometer_dummy' 
- Andor camera : 'camera/andor_camera'
- Andor spectrometer : 'spectrometer/shamrock'

**NB : Development of other spectrometer/camera hardware modules base on the
spectrometer interfaces are welcome !**

The old qudi spectrometer toolchain was combining the control of the 
wavelength dispersion and the detector which doesn't allow advanced usage 
where in many setup spectrometer and detector are two different devices
(sometime for different providers). We decided to separate the spectrometer (device controlling
the dispersion of light) from the camera (device detecting the intensity of light
after the spectrometer). Then we developed two interfaces : the camera and the spectrometer interfaces.

## The grating spectrometer interface

The grating spectrometer interface has been designed to control advanced grating spectrometer.
We defined the list of parameters that a typical grating spectrometer could have :

- The spectrometer constraints : all the fixed parameters for a given spectrometer (gratings, ports etc..)
- The gratings : the grating installed on the spectrometer tourel.
- The wavelength : the central wavelength dispersed in the direction of the output port.
- The spectrometer dispersion : the wavelength dispersion range contains in the output port.
- The input port : the port where the light comes in the spectrometer.
- The output port : the port where the light comes out from the spectrometer.
- The input/output slit widths : the width of the ports slit if motorized.

We also defined 'Grating', 'PortType', 'Port' and 'Constraints' objects in the interface allowing cleaner 
and more readable hardware modules.

The 'Grating' object implement the basic attributes of a grating : 

- the ruling (in row per meter)
- the blaze (in meter)
- the wavelength max (in meter)

The 'PortType' object, an Enum object, define the 4 possible input and output port configurations like
a dictionnary. The port configurations are :

- input front : the input port used is on the front.
- input side : the input port used is on the side.
- output front : the output port used is on the front.
- output side : the output port used is on the side. 

The 'Port' object implement the basic attributes of a spectrometer port : 

- the port type : element of the PortType Enum object (working like a dictionary)
- if the port slit is motorized (True/False)
- the constraints on unit of the slit width : using ScalarConstraints (default=meter)

The 'Constraints' object implement the basic constraints of a grating spectrometer which
should be fixed parameters for a given device : 

- the focal length (in meter) : focal length of the lens/parabolic mirrors inside the spectrometer.
- the angular deviation (rad) : angular deviation the dispersed light from the normal axis of the output port.
- the focal tilt (rad) : tile of the wavefront of the dispersed light relatively to the output port/camera plane.
- the list of gratings : list of the gratings installed in the spectrometer. Should be 'Grating' objects.
- the list of ports : list of the available ports on the spectrometer. Should be 'Port' objects.

## The science camera interface

The science camera interface has been designed to control scientific camera used in spectroscopy.
We defined the list of parameters that a typical science camera could have :

- The camera constraints : all the fixed parameters for a given camera (width, height, pixels etc..)
- The read mode : defining the mode of how the camera should read the pixels (FVB, tracks...)
- The exposure time : exposure time of the camera pixels for an acquisition.
- The readout speed : speed of the pixel reading for an acquisition.
- The gain : gain of the camera.
- The trigger mode : defining the mode which the camera acquisition should be triggered.
- The tracks : defining height range, in the pixel matrix, where the pixels should be integrated to give a spectrum.
- The image advanced : defining a pixel area, in the pixel matrix, to obtain images of the restricted area where pixel binning could be applied.
- The shutter : control of the shutter status through the camera if available.
- The camera cooler : control of the camera cooling if available.

The shutter and the camera cooler has been implemented in the science camera interface
when most of the science camera have those features. These features could be also separated from the 
science camera by creating dedicated interface as some users pointed out. Nonetheless, because these features
are integral parts of the camera operation and could be not used elsewhere, we decided to implement them directly
in the science camera interface. For the cooler, the spectrometer GUI allows a control of the temperature setpoint
and the cooler status. Moreover, the camera constraints define if these features are necessary or not and a camera whitout
shutter and camera cooler can be interfaced anyway.

The advanced features, 'tracks' and 'image advanced', seem like complex features but are widely used in
spectroscopy for advanced usage. These features could be implemented at the logic level but would not offer
the hardware performances. Then we decided to implement them in the interface level for advanced usage allowing 
to acquire spectrum/image inside a track/image advanced to reduce the signal-noise ratio (SNR) or to select a given dispersion line at the hardware
level (smaller SNR and faster reading time).  The camera constraints define if these features are necessary or not and a camera whitout
shutter and camera cooler can be interfaced anyway.

With these parameters for the science camera, we also define the following methods for the acquisitions : 

- start/abort acquisition : start or abort an acquisition for a set of defined parameters.
- get ready state : retrieve the status of the device (busy or not).
- get acquired data : retrieve the data acquired by the device.

The acquired data return by the hardware module should respect the following convention depending on the read mode :

- FVB = 1D array
- Multiple tracks = list of 1D array
- Image = 2D array with shape (width, height)
- Image advanced = 2D array with shape the image advanced [(end horizontal - start horizontal)/horizontal binning, (end vertical - start vertical)/vertical binning]

We also defined 'ReadMode', 'ShutterState', 'ImageAdvancedParameters' and 'Constraints' objects in the interface allowing cleaner 
and more readable hardware modules.

The 'ReadMode' object is an Enum object listing all the possible read mode:

- FVB (full vertical binning) : the signal is integrated over the whole height of the camera.
- Multiple Tracks : the signal is integrated over the height range defined by the tracks on the camera matrix.
- Image : the signal of each pixel of the whole camera matrix is returned.
- Image advanced : the signal of each binned pixels inside the image advanced area on the camera matrix is returned.

The 'ShutterState' object is an Enum object listing all the shutter state available:

- Closed
- Open
- Auto (trigger by the acquisition)

The 'ImageAdvancedParameters' object define the attributes of the image advanced :

- horizontal/vertical binning (int) : horizontal and vertical pixel binning.
- horizontal/vertical start and end (int) : horizontal and vertical range of the area.

The 'Constraints' object implement the basic constraints of a science camera which
should be fixed parameters for a given device : 

- name (str): name of the camera
- width (int): width of the pixel matrix.
- height (int): height of the pixel matrix.
- pixel size width (float) : pixels width.
- pixel size height (float): pixels height.
- read modes : list of the available read modes. Should be a 'ReadMode' object.
- internal gains : list of the available internal gains.
- readout speeds : list of the available readout speeds.
- trigger modes : list of the available trigger modes.
- has shutter (True/False) : if the camera is equipped with a shutter
- has cooler (True/False) : if the camera is equipped with a cooler 
- the constraints on unit of the cooler temperature : using ScalarConstraints (default=K)

## The spectrum logic module

