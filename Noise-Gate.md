# Design

The Noise Gate plugin attenuates audio by a fixed value while it is below a certain threshold, in an effort to lower the impact of a noise floor. When the audio exceeds the threshold, the effect enters the _attack_ phase, in which some time is taken to gradually reduce the attenuation until the signal is unaffected. This is used to avoid clicks and to make the effect sound more natural. While the signal is above the threshold it is unaffected by this plugin, but once the signal stays under the threshold for some _hold_ number of samples, the plugin enters the _release_ phase, in which some time is taken to gradually increase the attenuation. The _hold_ number of samples must be set greater than the period of the lowest expected frequency of audio from the instrument, so as to avoid the _release_ phase being entered when a note is actually still being played. The _hold_ value also stops the effect from entering the _release_ phase too soon after a note has decayed, or if there are multiple short notes in succession. The _release_ phase is used to avoid clicks and to make the effect sound more natural.

If the signal stays under the threshold for a _hold_ number of samples while the effect is still in the _attack_ phase, the plugin will enter the _release_ phase immediately, and the attenuation will be gradually increased from the value it had reached up to that point in the _attack_ phase. Similarly, if the signal exceeds the threshold while the plugin is in the _release_ state, it will enter the _attack_ state immediately, and the attenuation will be gradually reduced from the value it had reached up to that point in the _release_ state.

The **Threshold** parameter sets the absolute value of the threshold which the signal must exceed to enter the _attack_ phase - or, the value which the signal must stay under for a _hold_ number of samples to enter the _release_ phase - between 0. (all signals are above the threshold) and 1. (no signals are above the threshold). Default value is 0.1.

The **Attack** parameter adjusts the length in samples of the _attack_ phase of the effect, between 0 (the signal jumps immediately from attenuated to unaffected) and 4752 (the _attack_ phase lasts 99ms @ 48kHz). Default value is 28 samples (0.58ms @ 48kHz). 

The **Release** parameter adjusts the length in samples of the release phase of the effect, between 0 (the signal jumps immediately from unaffected to attenuated) and 239952 (the _release_ phase lasts 4.999s @ 48kHz). Default value is 3346 samples (70ms @ 48kHz). 

The **Amount** parameter adjusts the level of attenuation applied to the signal while it is under the threshold (after the _release_ phase), between 0. (no attenuation) and 1. (the signal is silenced). Default value is 0.75. 

The _hold_ value is fixed at 1440 samples (30ms @ 48kHz).

The plugin is available in the [gate.cpp](https://github.com/afms135/signl/blob/master/Software/effects/gate.cpp) file.

# Testing

Two audio files of a guitar note played with a high noise floor were produced for testing. The first has a staccato note, while in the second the note was left to decay naturally. The data is available [here](https://github.com/afms135/signl/tree/master/Media/Testing/Noise%20Gate), and the following graphs show the raw signals.

<p align="center">
  <img src="https://github.com/afms135/signl/blob/master/Media/Testing/Noise%20Gate/RAW.png">
</p>

## Default Parameters

Firstly, the signals were processed via the Noise Gate plugin's default parameters, giving the following graphs. Note that the latency caused by the testing setup has been manually compensated, however the alignment may not be perfect. The graphs however still show the general effect of the plugin.

<p align="center">
  <img src="https://github.com/afms135/signl/blob/master/Media/Testing/Noise%20Gate/DEF.png">
</p>

As shown, while the raw signal is below the threshold it is attenuated. While the signal is above the threshold it is unnaffected. The _attack_ time is too short to see on the graph, but the _release_ time is visible on the second graph as the slow ramp down once the signal has decayed. It can also be seen that the raw signal exceeded the threshold after some time in the _release_ state (at around 145000 samples), as the attenuation was removed again, before the plugin entered the _release_ state once more. Because the **Amount** parameter was not 1., the decay of the note is still somewhat visible after the _release_ phase is over.

## Custom Parameters A

The parameters were changed (Threshold = 0.1; Attack = 4752 samples; Release = 28493 samples; Amount = 1.), and the following graphs produced.

<p align="center">
  <img src="https://github.com/afms135/signl/blob/master/Media/Testing/Noise%20Gate/A.png">
</p>

The longer _attack_ time allows the gradual removal of the attenuation to be visible. The longer release time is also visible. Because the **Amount** parameter is 1., the natural decay of the note is not visible after the _release_ phase.

## Custom Parameters B

The parameters were changed again (Threshold = 0.25; Attack = 432 samples; Release = 3346 samples; Amount = 0.5), and the following graphs produced.

<p align="center">
  <img src="https://github.com/afms135/signl/blob/master/Media/Testing/Noise%20Gate/B.png">
</p>

With a higher **Threshold** parameter, the _release_ phase is entered much sooner than in the other examples. However because the **Amount** parameter is lower, the signal is not attenuated as drastically.