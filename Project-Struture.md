# Project Structure

## Basic structure:

Software:
* [PlatformIO project](sofware/pio_project/README.md):ss
* [Bluetooth app](software/bluetooth_app/README.md):ss
* [Open CV](/software/OpenCV//README.md): ss
* 3d printer stuff  TODO

Hardware:
* [Circuit](hardware/circuit/README.md)
* TODO 

## Branches

* Documentation
* ```motion```

## Firmmware (PlatformIO Project):
Nemo's software is designed is a three layer pyramid structure, so that it maintains consistency over different microcontrollers and functioning modes.
* First layer (bottom): l1_io_libs -> Controls communication between the microcontroller and the hardware. This layer may change with different microcontrollers. 
* Second layer: l2_function_libs -> Parses and formats IO information. Basic robot actions are defined in this layer, such as walking forward.
* Third layer: l3_modes_libs -> Different modes use the Nemo Libs differently do to different things. One mode might be an RC car, another mode might be an autonomous mode that doesn't use Bluetooth. Here is the main function.

Futhemore, the software pinout is in the `hardware/circuit` folder in the root directory of the project.