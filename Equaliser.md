<p align="center">
  <a href="https://youtu.be/klTTlYW0cqM">
  <img src="https://github.com/afms135/signl/blob/master/Media/Video%20Thumbnails/eq.png" width=25%><br />Click for an example of this effect in action.
  </a>
</p>

# Design

The Equaliser (or Equalizer, or EQ) plugin is a parametric EQ effect implemented via four IIR filters. The incoming signal is routed through each filter in parallel, and the results are summed. The filters are each implemetned via a biquadratic equation. Therefore, each filter has six coefficients, stored in floats, and four z<sup>-1</sup> values, also stored in floats. The output of each filter as calculated via the following formula:

<p align="center">
  <img src="https://github.com/afms135/signl/blob/master/Media/eqequation.gif">
</p>

Where y[n] is the output of the filter, and x[n] is the input sample.

The filters are:
* LOW: A 2nd order low pass filter with cutoff frequency = 150Hz
* LOW-MID: A 1st order band pass filter with cutoff frequencies = 150Hz, 300Hz
* HIGH-MID: A 1st order band pass filter with cutoff frequencies = 300Hz, 3kHz
* LOW: A 2nd order high pass filter with cutoff frequency = 3kHz

The plugin is available in the [eq.cpp](https://github.com/afms135/signl/blob/master/Software/effects/eq.cpp) file, and the IIR coefficients were calculated using the [eq.py](https://github.com/afms135/signl/blob/master/Software/effects/eq.py) file.

The gain of the signal from each filter is controlled by the parameters, which have a range from -inf dB to +12 dB.

As with most analog EQ effect pedals, the signal is coloured even when the parameters are set equal. The following graph shows the four filters, and the default colouring.

<p align="center">
  <img src="https://github.com/afms135/signl/blob/master/Media/eqgraph.png">
</p>

# Testing

30 seconds of noise was generated in a Digital Audio Workstation. The noise was passed through the signl unit with the EQ plugin loaded into the chain. The effect on the signal phase has not been considered in the testing performed.

## Individual Filters

The raw noise was passed through the effect four times. Each time, all parameters of the EQ plugin were set to zero, except for one which was set high. The resulting audio was passed through an [FFT](https://github.com/afms135/signl/blob/master/Media/Testing/EQ/fft.py). The results was compared to the FFT of the raw noise audio to generate the following graph. Because of attenuation in the testing setup which was not properly accounted for, -5dB represents unity with the original audio.

<p align="center">
  <img src="https://github.com/afms135/signl/blob/master/Media/Testing/EQ/Bands.svg">
</p>

Note that the FFTs were smoothed for greater clarity in the graph, but all raw data is available [here](https://github.com/afms135/signl/tree/master/Media/Testing/EQ).

This graph shows that each filter is applying a gain to only the relevant ranges of the frequency spectrum. It also shows that the intended +12 dB for each filter is being applied.

## Full range (All Filters)

The above method was applied again, this time with all parameters set to their default/flat positions, then again with all parameters set to full. The following graph was produced, again compared to the FFT of the raw noise.

<p align="center">
  <img src="https://github.com/afms135/signl/blob/master/Media/Testing/EQ/Flat.svg">
</p>

This shows the default colouring of the audio passed through the EQ effect. 