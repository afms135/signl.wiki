An overview of the classes is shown in the diagram below (dotted lines = class members, solid lines = inheritance):

<p align="center"><img src="https://raw.githubusercontent.com/afms135/signl/master/Media/class_diag.png"></p>

A summary of the operation of each class is detailed below, documentation on the members/methods of each class can be found in the [Doxygen documentation](https://afms135.github.io/signl)

Classes which own resources (such as file descriptors) are marked as non-copyable and can only be moved (using `std::move()`).

## Main classes

These classes comprise the core of the main application.

### `signl`

This class contains the main application and is created and started by `main()`. It runs the main application, reading input from the joystick and parameter knobs, modifing the effect chain and processing audio samples in a seperate thread when required. Inherits the `jack_client` class.

### `jack_client`

This class abstracts the code for interfacing with the JACK daemon and represents a mono JACK client that connects to the
default capture and playback devices.
It is an abstract class designed to be inherited by a class that provides a callback function.

### `effect_manager`

This class loads any effect plugins contained within a specified path when it is instantated. It then can create instances of these loaded effects for use in the rest of the application.

### `effect_list`

This is a utility class used to manage the list of effects used in each position of the effect chain.

### `gui`

See [GUI](https://github.com/afms135/signl/wiki/GUI).

## Hardware drivers

These classes use the generic low-level drivers to implement interfaces for specific peripherals.

### `debounce`

This class inherits `gpioin` and debounces this input ensuring it is held for a specified length of time. It is used by the `signl` class to retrieve input from the four way joystick.

### `lcd`

This class is not used directly, it is inherited by `gui`. This class implements a driver for a DOGM-128 LCD display and provides methods for setting and getting pixels on a internal framebuffer and transfers this framebuffer to the LCD. Uses the `spidev` and `gpioout` classes.

### `adc`

This class implements a driver for a MCP3004 four channel analogue-to-digital converter. It is used by the `signl` class
to read the four parameter knobs. Uses the `spidev` class.

## Low-level hardware drivers

These classes are used to abstract away the low level Linux kernel device interfaces.

### `gpioout`

This class represents a general purpose logic output. Uses the Linux `gpiochip` interface.

### `gpioin`

This class represents a general purpose logic input. Uses the Linux `gpiochip` interface.

### `spidev`

This class represents a SPI bus allowing full and half duplex transfers. Uses the Linux `spidev` interface.
