<p align="center">
  <img src="https://raw.githubusercontent.com/afms135/signl/master/Media/software.png">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/afms135/signl/master/Media/effect_chain.png">
</p>

This page will describe the overall structure of the software.

Jack client deals with input output.
Effect manager stores list for current signal chain.
The installed effects are found on startup and indexed (?).
Main signl.cpp loop reads user data from joystick and knobs, uses this to alter the state of the effect manager, the effect parameters, and the gui.