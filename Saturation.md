[Click here for an example of this effect in action.](https://youtu.be/YdkAurKg0TQ)

The Saturation plugin is a nonlinear waveshaping effect designed to emulate the sound of a tape saturation. The incoming signal is processed through the following formula:

<p align="center">
  <img src="https://github.com/afms135/signl/blob/master/Media/Saturationequation.gif">
</p>

Where x is the input sample, α is the Drive parameter, and β is the Level parameter

The plugin is available in the [saturation.cpp](https://github.com/afms135/signl/blob/master/Software/effects/saturation.cpp) file.

The Drive parameter in the above equation is affected by both the Drive and Gain parameters of the UI.