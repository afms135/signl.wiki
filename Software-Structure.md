The diagram below shows the overall structure of the software:

<p align="center"><img src="https://raw.githubusercontent.com/afms135/signl/master/Media/software.png"></p>

The _signl_ software uses two external libraies `libdl` and `libJACK`.

`libdl` (Dynamic Loader) is used to load external effect plugins, loading them into the _signl_ processes' memory.

`libJACK` (JACK Audio Connection Kit) it used to provide a low latency audio input and output, it handles thread creation and real-time priority scheduling of those threads. It also locks the process memory ensuring it is not swapped out.

`libJACK` communicates with the JACK daemon  (`jackd`) which is run seperately in the background and it interfaces with the linux kernel using the ALSA interface.

The _signl_ software interfaces with the non-audio hardware using the Linux `gpiochip` (`/dev/gpiochipA`) and `spidev` 
(`/dev/spidevA.B`) device interfaces. The `gpiochip` interface was used over the `/sys/class/gpio` interface as the later is marked as deprecated and is being removed from Linux in the future [[1]](https://github.com/torvalds/linux/blob/d8924c0d76aaa52e4811b5c64115d9a7f36cc73a/Documentation/ABI/obsolete/sysfs-gpio#L29).

The Linux kernel abstracts the specific hardware details; communicating with the ADC/DAC over I2S and providing GPIO and SPI interfaces to userspace. This ensures that this software could easily be ported to run on any Linux SBC.

## Effect Chain

The core of the software revolves around the "effect chain", a diagram of the effect chain can be seen below: 

<p align="center"><img src="https://raw.githubusercontent.com/afms135/signl/master/Media/effect_chain.png"></p>

This effect chain contains a list of selectable effects used by the JACK callback to process audio samples.

Each position in the effect chain (column in the above diagram) contains a list of effects, managed by the `effect_list` class which swaps out effects as nessesary. These effects are loaded and instantiated at startup by the `effect_manager` class. This in effect creates a "slot machine" like operation of the effect chain.

The main application reads the joystick input and parameter knobs and uses this data to mutate the state of the effect_chain, swapping effects out and changing their parameters.

Finally, there is a configurable input and output gain at the begining and end of the signal chain.

---

More detailed infomation on the software can be found on the [Back-end Software](https://github.com/afms135/signl/wiki/Back-end-Software) page and in the [Doxygen documentation](https://afms135.github.io/signl/).
