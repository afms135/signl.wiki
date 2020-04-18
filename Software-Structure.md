The diagram below shows the overall structure of the software:

<p align="center"><img src="https://raw.githubusercontent.com/afms135/signl/master/Media/software.png"></p>

The _signl_ software uses two external libraies `libdl` and `libJACK`.

`libdl` (Dynamic Loader) is used to load external effect plugins, loading them into the _signl_ processes' memory.

`libJACK` (JACK Audio Connection Kit) it used to provide a low latency audio input and output, it handles thread creation and real-time priority scheduling of those threads. Tt also locks the process memory ensuring it is not swapped out.

`libJACK` communicates with the JACK daemon  (`jackd`) which is run seperately in the background and it interfaces with the linux kernel using the ALSA interface.

The _signl_ software interfaces with the non-audio hardware using the Linux `gpiochip` (`/dev/gpiochipA`) and `spidev` 
(`/dev/spidevA.B`) device interfaces. The `gpiochip` interface was used over the `/sys/class/gpio` interface as the later is marked as deprecated and is being removed from Linux in the future [[1]](https://github.com/torvalds/linux/blob/d8924c0d76aaa52e4811b5c64115d9a7f36cc73a/Documentation/ABI/obsolete/sysfs-gpio#L29).

The Linux kernel abstracts the specific hardware details communicating with the ADC/DAC over I2S and providing GPIO and SPI interfaces to userspace. This ensures that this software could easily be ported to run on any Linux SBC.

---
---
---
---
---

---
More detailed infomation on the software can be found on the [Back-end Software](https://github.com/afms135/signl/wiki/Back-end-Software) page and in the [Doxygen documentation](https://afms135.github.io/signl/).

---


# System chain


---
---
---


<p align="center">
  <img src="https://raw.githubusercontent.com/afms135/signl/master/Media/effect_chain.png">
</p>

This page will describe the overall structure of the software.

Jack client deals with input output.
Effect manager stores list for current signal chain.
The installed effects are found on startup and indexed (?).
Main signl.cpp loop reads user data from joystick and knobs, uses this to alter the state of the effect manager, the effect parameters, and the gui.