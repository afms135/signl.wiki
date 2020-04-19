<p align="center">
  <a href="https://youtu.be/sro5m3ehwaQ">
  <img src="https://github.com/afms135/signl/blob/master/Media/Video%20Thumbnails/tremolo.png" width=25%><br />Click for an example of this effect in action.
  </a>
</p>

# Design

The Tremolo plugin periodically modulates the volume of the incoming signal. The modulation is in the form of a square wave, with the period of the wave adjustable. When the square wave is 'high', the volume is unchanged, and when it is 'low' the volume is reduced. The amount that the volume is reduced is adjustable. The slew rate of the square wave is also adjustable.

The **Period** parameter adjusts the half-period of the square wave modulator from 2400 samples (0.05s @ 48kHz) to 26400 samples (0.55s @ 48kHz). Default value is 14400 samples.

The **Cut** parameter adjusts the volume reduction applied to the audio during the 'low' phase of the modulator, from 0. (no reduction) to 1. (silenced). Default value is 1.

The **Fade** parameter adjusts the slew rate of the modulator, from 0. (switch from 'high' phase to 'low' phase in a single sample) to 1. (switch from 'high' phase to 'low' phase in a **Period** number of samples. Defualt value is 0.1.

The **Level** parameter can be used to attenuate the output signal from this effect, from 0. (full attenuation) to 1. (no attenuation). Default value is 1.

The plugin is available in the [tremolo.cpp](https://github.com/afms135/signl/blob/master/Software/effects/tremolo.cpp) file.

# Testing

The following graphs, produced by the data available [here](https://github.com/afms135/signl/tree/master/Media/Testing/Tremolo), show the waveforms of a [saturated](https://github.com/afms135/signl/wiki/Saturation) guitar chord, as it has been passed through various combinations of parameters of the Tremolo plugin.

<p align="center">
  <img src="https://github.com/afms135/signl/blob/master/Media/Testing/Tremolo/Plots.png">
</p>

The graphs show that the plugin and its parameters are acting as expected, and that this plugin can produce quite different effects based on the chosen parameter settings.