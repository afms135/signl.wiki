[Click here for an example of this effect in action.](https://youtu.be/4tspnqTaZAI)

# Design

The tremolo plugin periodically modulates the volume of the incoming signal. The modulation is in the form of a square wave, with the period of the wave adjustable. When the square wave is 'high', the volume is unchanged, and when it is 'low' the volume is reduced. The amount that the volume is reduced is adjustable. The slew rate of the square wave is also adjustable.

The 'Period' parameter adjusts the half-period of the square wave modulator from 2400 (0.05s @ 48kHz) to 26400 (0.55s @ 48kHz).

The 'Cut' parameter adjusts the volume reduction applied to the audio during the 'low' phase of the modulator, from 0. (no reduction) to 1. (silenced).

The 'Fade' parameter adjusts the slew rate of the modulator, from 0. (switch from 'high' phase to 'low' phase in a single sample) to 1. (switch from 'high' phase to 'low' phase in a Period number of samples.

The 'Level' parameter can be used to attenuate the output signal from this effect.

The plugin is available in the [tremolo.cpp](https://github.com/afms135/signl/blob/master/Software/effects/tremolo.cpp) file.